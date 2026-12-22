# presentation-slides

発表スライドを作る・直す・構成を考えるためのClaudeのスキルです。見た目より先に「誰に、何を1つ持ち帰ってもらうか」を決め、枚数と時間の配分を計算し、1枚1メッセージのアウトラインを確かめてからスライドに落とします。

学会発表、卒論・修論の審査、ゼミ、LT、社内発表、提案資料に使います。出力の形式（Googleスライド、pptx、Markdownなど）は決めず、中身の設計と確認を受け持ちます。

## 何をするか

- 聴衆、発表の種類、発表時間、会場、コアメッセージを決める。足りない項目は、設計が大きく変わるものだけを1回で質問する
- 材料を全部書き出してから、枚数と配分を計算し、構成の型を選んでアウトラインを作る
- アウトラインを確かめてから、各スライドを作り、聴衆の立場で見直す
- 各スライドに、話す内容の要点と想定時間のノートを付ける
- 既存のスライドの見直しと、練習や本番の助言にも使える

## 使い方

### Claude Code

```text
/plugin marketplace add knk1313/skills
/plugin install presentation-slides@knk1313-skills
```

このリポジトリだけを登録して入れることもできます。

```text
/plugin marketplace add knk1313/presentation-slides
/plugin install presentation-slides@presentation-slides
```

### Claudeアプリ

1. [Releases](https://github.com/knk1313/presentation-slides/releases)から`presentation-slides-vX.Y.Z.zip`を取る
2. Claudeアプリの設定の、スキルの画面から、zipをアップロードする

新しい版を使うときは、新しい版のzipをアップロードし直します。zipは、版を上げた変更が`main`に入ったときにGitHub Actionsが作ります。

## 構成

| パス | 内容 |
| --- | --- |
| `skills/presentation-slides/SKILL.md` | スキルの手順 |
| `skills/presentation-slides/references/` | 各スライドの作り方と、発表の準備の助言 |
| `.claude-plugin/` | Claude Codeのプラグインとマーケットプレイスの設定 |
| `.github/workflows/release.yml` | 版を上げた変更が`main`に入ったときに、タグとReleaseを作り、Claudeアプリ用のzipを添付する |

## 版の管理

版は`.claude-plugin/plugin.json`の`version`で管理し、[Semantic Versioning 2.0.0](https://semver.org/lang/ja/)に従います。スキルを変えるPRで一緒に上げます。`main`に入ると、GitHub Actionsが同じ版のタグとReleaseを作ります。変更点は[Releases](https://github.com/knk1313/presentation-slides/releases)にあります。
