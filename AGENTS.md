# AGENTS.md

このファイルは、このリポジトリで動くAIコーディングエージェント（Claude Code、OpenAI Codexなど）が共通で参照する**禁止事項と最低限のチェック**を集めた索引である。

- **Claude Code**：ルートの`CLAUDE.md`が`@AGENTS.md`で取り込む
- **OpenAI Codex**：ルートの`AGENTS.md`を直接読み込む

## プロジェクト概要

`README.md`を参照。スキルの本体は`skills/presentation-slides/SKILL.md`の1ファイルである。

## コマンド

リポジトリのルートで実行する。依存パッケージ・テスト・ビルドはない。

| 用途 | コマンド |
| --- | --- |
| 設定のJSONが読めるかの確認 | `jq empty .claude-plugin/plugin.json .claude-plugin/marketplace.json` |
| プラグインの設定の検証 | `claude plugin validate .` |

## リリース

1. スキルを変えるPRの中で、`.claude-plugin/plugin.json`の`version`を上げる。上げ忘れは、CIの`version`のジョブが止める
2. PRを`main`にマージする。`release.yml`が、同じ版のタグとReleaseを作り、Claudeアプリ用のzipを添付する。タグは手で打たない

## git操作

**gitを操作しない**。次の操作は、すべて人間が行う。人間が明示的に依頼したときだけ実行する。

- ブランチの作成・切り替え
- `add`、`commit`、`push`、`merge`、`rebase`、`reset`、`stash`
- PRの作成

状態を確認する読み取り専用のコマンド（`git status`、`git log`、`git diff`など）は実行してよい。

## 規約

- **コミットメッセージ**：日本語。1行目に`feat:`などの種別prefixを付ける（`feat`、`fix`、`refactor`、`perf`、`chore`、`docs`、`test`、`ci`）。
- **Issue**：タイトルに種別prefixを付ける。本文は`.github/ISSUE_TEMPLATE/`のテンプレートの見出し構成のまま全項目を埋める。
- **PR**：`.github/pull_request_template.md`の見出し構成のまま全項目を埋める。
