---
title: "Codex と GitHub Copilot で GPT-6.2 Astra・Sol を使い始める手順｜対象プランと設定"
emoji: "🧭"
type: "tech"
topics: ["codex", "githubcopilot", "openai", "aiエージェント", "llm"]
published: true
---

GPT-6.2 Astra と GPT-6.2 Sol は、2026-11-17 に ChatGPT Work・Codex と GitHub Copilot での提供が発表された、OpenAI のエージェントコーディング向けモデルです。この記事では、2026-11-17 の Codex と GitHub Copilot の changelog をもとに、使い始めるときに次の 3 つを順に決められるようにまとめます。

- Codex と GitHub Copilot のどちらで使うか
- そのためにどのプランが必要か
- どの設定や画面を確認すればよいか

先に要点です。両社の公式情報は優劣を示していないので、どちらで使うかは今の契約と課金の仕組みで決めます。GitHub Copilot ではモデルピッカーから選びます。Business と Enterprise では、管理者の設定によっては自動で有効になりません (後述)。Codex では、Ultrafast モードで使えるモデルがプランで分かれます。

## Codex と GitHub Copilot、GPT-6.2 Astra・Sol はどちらで使い始める？

今の契約と課金の仕組みで、次のように分かれます。

- Copilot Pro+、Max、Business、Enterprise のどれかを契約していて、IDE や CLI で使用量ベース (プロバイダーの定価) の課金で使ってよい → GitHub Copilot
- Pro $200 か Pro $500 を契約していて、Ultrafast モードを使いたい → Codex (Ultrafast モードは Codex の changelog にだけ記載があります)

GitHub Copilot では対象プランが示されています (次の節) が、Codex の changelog には両モデルを使える対象プランの一覧はありません。

Codex の changelog では、両モデルを ChatGPT Work と Codex で提供すると書かれています。GitHub Copilot では、IDE や CLI などのモデルピッカーから選びます。

使い始めに確認することを、製品ごとに並べます。

| 確認すること | Codex | GitHub Copilot |
| --- | --- | --- |
| 対象プラン | changelog に一覧なし | Copilot Pro+、Max、Business、Enterprise |
| モデルを選ぶ場所 | changelog に記載なし (モデル選びは Models ページを参照と案内) | 各環境のモデルピッカー |
| 管理者の設定 | changelog に記載なし | Business と Enterprise は管理者がモデルポリシーで管理 |
| Ultrafast モード | プランによって使えるモデルが分かれる (条件は Speed ページで確認) | changelog に記載なし |

Copilot を使う人は次の節へ、Codex を使う人は Ultrafast モードの節へ進んでください。

:::message
どちらの changelog にも、GPT-6.2 Astra と GPT-6.2 Sol の金額は載っていません。GitHub Copilot の料金は、GitHub Copilot の changelog から、GitHub Copilot のドキュメント「Models and pricing for GitHub Copilot」を見るよう案内されています。
:::

## GitHub Copilot で GPT-6.2 モデルを使えるプランと環境は？

GitHub Copilot の changelog によると、GPT-6.2 Astra と GPT-6.2 Sol は GitHub Copilot で一般提供されており、対象プランは Copilot Pro+、Max、Business、Enterprise です。課金は使用量ベースで、プロバイダーの定価で請求されます。

両モデルをモデルピッカーで選べる環境を、作業の場所ごとに分けると次のようになります。

| 作業の場所 | モデルピッカーで選べる環境 |
| --- | --- |
| エディター・IDE | Visual Studio Code、Visual Studio、JetBrains IDEs、Xcode、Eclipse |
| CLI・coding agent | Copilot CLI、GitHub Copilot coding agent |
| GitHub のアプリ・Web・モバイル | GitHub Copilot app、github.com、GitHub Mobile (iOS と Android) |

Copilot CLI や GitHub Copilot coding agent でエージェントコーディングをするときも、モデルピッカーから選びます。

使い始めの手順は次のとおりです。

1. 契約しているプランが上の対象プランのどれかであることを確かめます。
2. 上の一覧から、ふだん使う環境 (例: Visual Studio Code や Copilot CLI) を決めます。
3. その環境のモデルピッカーを開き、GPT-6.2 Astra か GPT-6.2 Sol を選びます。

どちらのモデルを選ぶかの基準は、後の「Astra と Sol のどちらを選ぶか迷ったら、どこを見る？」の節にまとめています。

## モデルピッカーに GPT-6.2 Astra・Sol が表示されないときは？

両モデルは段階的に展開されるため、対象プランでもまだ表示されないことがあります。次の順で確認してください。

1. **プラン**: 対象プラン (前の節) を契約しているか確かめます。
2. **段階的な展開**: 対象プランなら、changelog の案内どおり少し時間をおいてから確認し直します。
3. **組織の設定 (Business・Enterprise の場合)**: 管理者のモデルポリシー (次の節の表を参照) で、自動では有効にならない設定になっていないかを管理者に確認してもらいます。

## 組織で導入する前に、管理者はモデルポリシーの何を確認する？

グローバルの既定のオン・オフと、GPT-6.2 モデルが個別に無効にされていないかの 2 点を確認します。Copilot Enterprise と Copilot Business の管理者は、Copilot の設定にあるモデルポリシーで GPT-6.2 モデルへのアクセスを管理できます。

新しいモデルは既定で自動的に有効になります。自動で有効にならないのは、管理者がグローバルの既定をオフにしている場合と、管理者が GPT-6.2 モデルを明示的に無効にしている場合の 2 つだけです。2 つの設定の組み合わせと結果は次のとおりです。

| グローバルの既定 | GPT-6.2 モデルの個別設定 | 結果 |
| --- | --- | --- |
| オン | 明示的に無効にしていない | 自動で有効になる |
| オン | 明示的に無効にしている | 自動では有効にならない |
| オフ | — | 自動では有効にならない |

確認の手順は次のとおりです。

1. Copilot の設定でモデルポリシーを開きます。
2. グローバルの既定 (表の 1 列目) と GPT-6.2 モデルの個別設定 (表の 2 列目) を見ます。
3. 表で、自分の組織がどの行に当たるかを確かめます。

:::message alert
全員に配る前に評価したい場合は、評価が終わるまでモデルポリシーで GPT-6.2 モデルを明示的に無効にしておくと、自動では有効になりません。グローバルの既定がオンのままだと、何もしなければ自動で有効になる点に注意してください。
:::

Codex の changelog には、管理者によるモデルのアクセス制御についての記載はありません。

## Codex で Ultrafast モードを使えるプランとモデルは？

Pro $200 なら GPT-6.2 Sol、Pro $500 なら GPT-6.2 Sol と GPT-6.2 Astra の両方を Ultrafast モードで使えます。Codex の changelog では、Ultrafast モードで使えるモデルが契約しているプランで分かれています。

| プラン | Ultrafast モードで使えるモデル |
| --- | --- |
| Pro $200 | GPT-6.2 Sol |
| Pro $500 | GPT-6.2 Sol、GPT-6.2 Astra |

:::message
Ultrafast モードに必要なプランとワークスペースの条件は、この changelog には載っていません。Codex の Speed ページにある GPT-6.2 speed options の項を見るよう案内されています。
:::

Codex の changelog にはモデル別の料金は無く、有料プランとの関係で説明されています。changelog は GPT-6.2 Sol について、同じ有料プランで GPT-6.1 Sol より多くのタスクを完了できるとしています。

## Astra と Sol のどちらを選ぶか迷ったら、どこを見る？

Codex で使うなら Codex のドキュメントの Models ページにある推奨モデルの項を、GitHub Copilot で使うなら GitHub Copilot の changelog の説明を見てください。Models ページは、Codex の changelog がモデル選びの参考として案内しているページです。

使う製品ごとに、次のように判断します。

- **Codex で使う**: GPT-6.2 Astra は最も難しいプロジェクト向けです。コードベース全体にまたがる変更を実装してテストする作業や、レポートをテンプレートどおりのスライドにまとめる作業が例に挙がっています。GPT-6.2 Sol は日常のコーディング、文章作成、複数ステップのワークフロー向けです。
- **GitHub Copilot で使う**: GitHub Copilot の changelog は、GPT-6.2 Astra をエージェントコーディングとターミナル作業向け、GPT-6.2 Sol を複雑なエージェントコーディングと詳細なコードレビュー向けとしています。

2 つの changelog は、複雑な作業に挙げるモデルが違います (Codex は Astra、GitHub Copilot は Sol)。Codex の説明を Copilot に、Copilot の説明を Codex に当てはめないようにします。

Ultrafast モードも使うなら、前の節の表で自分のプランで使えるモデルを確かめ、あわせて決めます。

## まとめ

使い始めるときに確認する順番です。

1. 今の契約と課金の仕組みから、Codex と GitHub Copilot のどちらで使うかを決める。
2. (Copilot) 対象プランであることを確かめ、ふだん使う環境のモデルピッカーを開く。
3. (Copilot) 表示されなければ、時間をおいて確認し直し、管理者にモデルポリシーのグローバルの既定と GPT-6.2 モデルの個別設定を見てもらう。
4. (Codex) Ultrafast モードを使うなら、自分のプラン (Pro $200 か Pro $500) で使えるモデルと、Speed ページの GPT-6.2 speed options の項を確かめる。
5. モデルは、Codex なら Models ページ、Copilot なら GitHub Copilot の changelog の説明を基準に選ぶ。

従来の GPT-6 系モデルとのコードレビューでの比較や、2 つの製品を並べた比較表は、[Codex と GitHub Copilot の違いと料金：GPT-6.2 Astra・Sol](https://nands.tech/posts/codex-copilot-gpt-6-2-astra-sol-1h2edv) にまとめています。
