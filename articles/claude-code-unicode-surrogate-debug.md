---
title: "Claude CodeのAPI Error 400を追え — Playwright MCPが運んできた壊れた💙の正体"
emoji: "💙"
type: "tech"
topics: ["claudecode", "playwright", "unicode", "debugging"]
published: false
---

## TL;DR

- Claude Codeで突然 `API Error: 400 invalid high surrogate in string` が発生
- 原因は **Playwright MCPが自動キャプチャしたブラウザコンソールログ**に含まれる、i18nextライブラリが出力した💙（青いハート）絵文字の壊れたUnicodeサロゲート
- 会話ファイル（JSONL）から壊れた文字を除去して応急処置
- Playwright MCPの `--console-level error` オプションで根本解決

## 突然の死

Claude Codeでブラウザ自動化の作業をしていたら、突然こんなエラーが出た。

```
API Error: 400
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "The request body is not valid JSON: invalid high surrogate in string: line 1 column 1432971 (char 1432970)"
  }
}
```

JSONの143万文字目に「不正なhigh surrogate」があるらしい。`/compact` も `/clear` も効かない。会話の中身は使いたいので、なんとか修復したい。

## 捜査開始：会話ファイルを直接調べる

Claude Codeの会話データはローカルに保存されている。

```
~/.claude/projects/{project-hash}/{session-id}.jsonl
```

各会話はJSONL形式（1行1メッセージ）で保存されており、直接読める。

### Step 1: ファイルの特定

```bash
ls -lt ~/.claude/projects/-Users-natsuki-maehara-obsidian-MyRemoteBrain/*.jsonl | head -5
```

最近更新された大きめのJSONLファイルが怪しい。今回は `ad93649c-...jsonl`（1.8MB）が該当。

### Step 2: エンコーディングチェック — 空振り

最初にファイルのUTF-8エンコーディングをチェックしたが、**異常なし**。

```python
with open(f, 'rb') as fh:
    data = fh.read()
text = data.decode('utf-8', errors='replace')
# サロゲート文字を探す → 見つからない
```

Base64画像データも全て正常。ここで少し詰まった。

### Step 3: JSONエスケープされたサロゲートを探す

発想を変えた。ファイル自体のバイト列は正しいUTF-8でも、**JSON文字列内に `\uDC99` のようなエスケープシーケンスとして**壊れたサロゲートが埋め込まれている可能性がある。

```python
import re
pattern = re.compile(r'\\u[dD][89a-fA-F][0-9a-fA-F]{2}')
matches = list(pattern.finditer(raw))
```

**ビンゴ。** 2箇所ヒットした。

```
Position 1703951: \udc99
Context: 'i18next is maintained with support from ...\udc99 @ https://p.assured.jp/assets/index-DfMlft-5.js:323'
```

## 犯人は💙だった

ブラウザのコンソールを見ると、こんなログが出ていた：

```
ℹ i18next is maintained with support from locize.com
  — consider powering your project with managed localization
  (AI, CDN, integrations): https://locize.com 💙
```

i18nextライブラリが起動時に出す広告メッセージ。末尾に💙（Blue Heart, U+1F499）がある。

この絵文字はUTF-16では **サロゲートペア**（`\uD83D\uDC99`）で表現される。どこかの過程でhigh surrogate（`\uD83D`）が欠落し、**lone low surrogate `\uDC99`** だけが残ってしまった。

これがJSON文字列として `\\udc99` と埋め込まれ、APIサーバー側でJSONパース時に「不正なサロゲート」として弾かれていた。

## なぜPlaywright MCPが関係するのか

Playwright MCPは、`browser_navigate` や `browser_snapshot` などの操作時に**ブラウザのコンソールログを自動キャプチャ**して、ツール結果に含める。明示的に `browser_console_messages` を呼ばなくても、バックグラウンドで収集している。

つまり：

```
assured.jpにアクセス
  → i18nextが💙入りログをコンソールに出力
  → Playwright MCPが自動キャプチャ
  → 壊れたサロゲートが会話コンテキストに混入
  → APIリクエストのJSON全体が不正に
  → 400エラー
```

ページ遷移するたびにこのログが出るので、修復しても操作を続けるとまた壊れる。

## 修復方法

### 応急処置：会話ファイルから壊れたサロゲートを除去

```python
import re

conv_file = '~/.claude/projects/{project}/{session}.jsonl'

with open(conv_file, 'r') as f:
    content = f.read()

# バックアップ
with open(conv_file + '.bak', 'w') as f:
    f.write(content)

# エスケープされたサロゲートを除去
pattern = re.compile(r'\\u[dD][89a-fA-F][0-9a-fA-F]{2}')
fixed = pattern.sub('', content)

with open(conv_file, 'w') as f:
    f.write(fixed)

print(f'Removed {len(content) - len(fixed)} chars')
```

これで会話は復活する。ただし、同じサイトで操作を続けると再発する。

### 根本対策：コンソールログレベルの変更

Playwright MCP は `--console-level` オプションでキャプチャするログレベルを制御できる。

```bash
# 既存の設定を削除
claude mcp remove playwright -s local

# console-level を error に変更して再追加
claude mcp add playwright -s local -- npx -y @playwright/mcp@latest --console-level error
```

これで `info` レベルのコンソールログ（i18nextの広告メッセージ含む）はキャプチャされなくなる。

## 教訓

### 1. Claude Codeの会話データは普通のJSONLファイル

`~/.claude/projects/` にプレーンテキストで保存されているので、壊れても直接修復できる。覚えておくと便利。

### 2. Playwright MCPのコンソール自動キャプチャは諸刃の剣

デバッグには便利だが、サードパーティライブラリが出す予期しない文字列が混入するリスクがある。特に絵文字を含むログは危険。本番運用では `--console-level error` を推奨。

### 3. Unicodeサロゲートの罠

UTF-16のサロゲートペアは、データが複数レイヤーを通過する過程で片方が欠落することがある。JSON仕様ではlone surrogateは不正だが、JavaScriptの内部表現では許容される場合があり、気づかないまま伝搬する。

### 4. エラーの「位置」は直接的な手がかりにならないことがある

APIが報告する「column 1432971」はAPIリクエスト全体でのオフセットであり、会話ファイル内の位置とは異なる。会話ファイル + システムプロンプト + CLAUDE.md等が組み合わさった結果の位置なので、ファイル単体を見ても一致しない。正規表現で全体をスキャンするのが確実。

## 実は既知の問題だった — だが誰も原因を突き止めていなかった

調べてみると、`anthropics/claude-code` リポジトリには同じエラーの報告が **少なくとも10件以上** 存在していた。

| Issue | 報告日 | 状態 |
|-------|--------|------|
| [#1709](https://github.com/anthropics/claude-code/issues/1709) | 2025-06 | Closed (auto) |
| [#1762](https://github.com/anthropics/claude-code/issues/1762) | 2025-06 | Closed (auto) |
| [#1832](https://github.com/anthropics/claude-code/issues/1832) | 2025-06 | Closed (auto) |
| [#3276](https://github.com/anthropics/claude-code/issues/3276) | 2025-07 | Closed (auto) |
| [#4599](https://github.com/anthropics/claude-code/issues/4599) | 2025-08 | Closed (auto) |
| [#5507](https://github.com/anthropics/claude-code/issues/5507) | 2025-08 | Closed (auto) |
| [#5761](https://github.com/anthropics/claude-code/issues/5761) | 2025-08 | Closed (auto) |
| [#6203](https://github.com/anthropics/claude-code/issues/6203) | 2025-09 | Closed (auto) |
| [#6297](https://github.com/anthropics/claude-code/issues/6297) | 2025-09 | Closed (auto) |
| [#9586](https://github.com/anthropics/claude-code/issues/9586) | 2025-11 | Closed (duplicate) |

ほぼ全てが **duplicate → auto-close** の流れで、Anthropicからの公式な修正コメントは見当たらない。2026年2月時点でもまだ発生している。

### みんなはどう解決していたのか

issueのコメントを読むと、ユーザーの対処法は大きく3パターンに分かれていた。

#### パターン1: 諦めて新しいセッションを立ち上げる（最多）

> "Have you tried running `/clear` or opening a new terminal?" — [@ldmtwo](https://github.com/anthropics/claude-code/issues/1709#issuecomment-2545890148)

最も多かった対処法。`/clear` するか、Claude Codeを再起動して新しいセッションで作業を続ける。**ただし、会話のコンテキストは全て失われる。** 作業の途中だった場合はかなりの痛手になる。

> "Clearing the session is not really an acceptable fix if you're in the middle of something, all of the previous context disappears which is very problematic in the middle of claude applying iterative fixes" — [@awilson9](https://github.com/anthropics/claude-code/issues/1709#issuecomment-2722291564)

多くのユーザーが「セッションを捨てるしかないのは辛い」と感じていた。

#### パターン2: バージョンをダウングレードする

> "i downgraded to `1.0.9` and claude was able to do multiple edits to the same file" — [@dayowe](https://github.com/anthropics/claude-code/issues/1709#issuecomment-2543180282)

特定のバージョンで発生しやすいと感じたユーザーは、古いバージョンに戻して回避していた。ただし根本解決ではない。

#### パターン3: 入力経路を変える

> "I tried running the script in another terminal and then copy-pasting it into CC. It works like a charm now" — [@heo001997](https://github.com/anthropics/claude-code/issues/1762#issuecomment-2605193025)

ULTRATHINKモードで外部出力を取り込む際にエラーが出ていたユーザーは、別ターミナルで実行した結果をコピペすることで回避していた。

#### パターン4（稀）: Escキーで前のクエリに戻る

> "It helped me to press Esc twice and select one of the previous queries." — [@pozitronik](https://github.com/anthropics/claude-code/issues/1709#issuecomment-2666744662)

壊れたメッセージをスキップして、過去の正常なクエリに戻ることで復活させるテクニック。全員に使えるわけではないが、面白いアプローチ。

### 共通する気づき

いくつかのコメントは、今回の調査結果と整合する重要なヒントを含んでいた：

> "I was using playwright and it started happening." — [@ldmtwo](https://github.com/anthropics/claude-code/issues/1709#issuecomment-2545890148)

> "Seems to happen after calling playwright or serena mcp for me. After which my session is hosed and I can't send any more messages." — [@pinkwerks](https://github.com/anthropics/claude-code/issues/1709#issuecomment-2751277822)

> "I encountered this while using Claude Code with a custom MCP server. The failing request was a task.update call where the description contained Unicode characters (✅, ⚠, →)" — [@steveterryp](https://github.com/anthropics/claude-code/issues/1709#issuecomment-2794009230)

**Playwright MCPとの関連を指摘しているユーザーが複数いた**が、具体的にコンソールログの自動キャプチャが原因だと特定した報告はなかった。

### 誰も辿り着いていなかったこと

今回の調査で分かった以下の内容は、既存のissueでは報告されていなかった：

1. **会話ファイル（JSONL）を直接編集して修復する方法** — 全員が「セッションを捨てるしかない」と思っていた
2. **壊れたサロゲートの具体的な発生源**（i18nextの💙絵文字） — 「Unicodeが原因っぽい」止まりだった
3. **`--console-level error` による根本対策** — Playwright MCPの設定で防げることに言及した人はいなかった
4. **Playwright MCPのコンソール自動キャプチャが感染経路** — 「Playwright使うと壊れる」とは言っていたが、なぜかは不明のままだった

## 補足：影響を受けるサイトの例

i18nextを使っているWebアプリは多い。コンソールにこのメッセージを出すかどうかはi18nextの設定次第だが、`saveMissing` オプション等が有効だと表示される。特にSaaS系のWebアプリで遭遇しやすい。

また、i18next以外にも絵文字を含むコンソールログを出すライブラリは多数存在する（Intercom、Firebase、各種Analytics SDK等）。Playwright MCPを使う場合は `--console-level error` をデフォルト設定にしておくのが安全だろう。

## 環境情報

- Claude Code v2.1.38
- Playwright MCP (`@playwright/mcp@latest`)
- macOS Darwin 24.3.0
- Node.js 18+
