---
title: "GPT-6.3 Astra はいつから使える？対象プラン・API 料金据え置き・Terminal-Bench 4.1 で 67.3%"
emoji: "📰"
type: "tech"
topics: ["openai", "codex", "llm", "生成ai", "chatgpt"]
published: true
---

OpenAI が新しいフラッグシップモデル「GPT-6.3 Astra」を発表しました。この記事では、発表ページに書かれていることと書かれていないことを分けて整理します。そのうえで、Codex や API を使う開発者が今週、自分の環境で何を確かめればよいかをまとめます。

要点は次のとおりです。

- UTC 2026-12-11 19:00 (日本時間 2026-12-12 04:00) に公開された発表ページで、ChatGPT・Codex・API への順次提供が始まりました。
- 費用の面では、API は据え置きで、ChatGPT の一部のプランでは使える量が増えます。
- 比べた 4 つのモデルの中で `Terminal-Bench` 4.1 は最も高い一方、AA Intelligence Index v5.0.2 では Claude Fable 5.2 に届きません。
- 日本での提供の記載が無いため、まず自分の画面で選べるかを確かめるところから始めます。

## GPT-6.3 Astra とは？OpenAI は何を発表した？

GPT-6.3 Astra は、OpenAI が「利用者の最も難しい作業のための新しいフラッグシップモデル」と位置づけた新しいモデルです。発表ページ「[Introducing GPT‑6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra)」の冒頭は次の 1 文で始まります。

> “We’re introducing GPT‑6.3 Astra, our new flagship model for your hardest work.”

## GPT-6.3 Astra はいつから、どのプランで使える？

発表当日 (日本時間 2026-12-12) から、ChatGPT と Codex の Plus・Pro・Business・Edu・Enterprise の利用者と、API (`gpt-6.3-astra`) で順次提供が始まっています。対象は「Pricing and availability」の節にある次の 1 文に書かれています。

> “GPT‑6.3 Astra is rolling out starting today in ChatGPT and Codex for all Plus, Pro, Business, Edu, and Enterprise users, as well as in the API as gpt-6.3-astra.”

この 1 文を提供先ごとに分けると、次のようになります。

| 提供先 | 対象の利用者 | モデルの選び方 |
| --- | --- | --- |
| ChatGPT・Codex | Plus・Pro・Business・Edu・Enterprise の利用者 | この 1 文では触れていない |
| API | この 1 文では条件に触れていない | モデルの指定に `gpt-6.3-astra` を使う |

注意したいのは「rolling out starting today」という書き方です。この日から**順次**提供を始めるという意味です。

:::message
すべての利用者がこの日にすぐ使えるとは書かれていません。各契約でいつ選べるようになるかも書かれていません。自分の画面にまだ出ていなくても、発表と食い違うわけではありません。
:::

## API のモデル名と料金、ChatGPT の利用量は何が変わった？

API の料金は据え置き、ChatGPT の Plus・Pro・Business の利用者の利用量は GPT-6.2 Astra の 3 倍です。

| 項目 | 発表ページの記載 |
| --- | --- |
| API のモデル名 | `gpt-6.3-astra` |
| API の料金 | GPT-6.2 Astra から変更なし |
| ChatGPT の利用量 | Plus・Pro・Business の利用者は GPT-6.2 Astra の 3 倍 |

ChatGPT の利用量については、3 倍の対象として挙がっているのは Plus・Pro・Business の 3 つです。Edu・Enterprise の利用量がどうなるかは、この記載からは読み取れません。

## ベンチマークで Claude Opus 5.5・Fable 5.2・Gemini 4 Neon とどう違う？

`Terminal-Bench` 4.1 では、GPT-6.3 Astra が 67.3% で、Claude Opus 5.5・Claude Fable 5.2・Gemini 4 Neon より高く、タスクあたりの費用も 3 つのモデルより低い $4.40 です。ただし、表のすべての項目で上回っているわけではありません。

発表ページのベンチマーク表から、`Terminal-Bench` 4.1 の数字を抜き出します。

| モデル | Terminal-Bench 4.1 | タスクあたりの費用 |
| --- | --- | --- |
| GPT-6.3 Astra | 67.3% | $4.40 |
| Claude Opus 5.5 | 65.8% | $14.30 |
| Claude Fable 5.2 | 65.8% | $49.98 |
| Gemini 4 Neon | 61.2% | $5.82 |

一方、AA Intelligence Index v5.0.2 では順位が入れ替わります。

| モデル | AA Intelligence Index v5.0.2 |
| --- | --- |
| Claude Fable 5.2 | 64.8 |
| GPT-6.3 Astra | 64.0 |

前のモデルとの比較も載っています。855 件のウェブサイトのプロンプトで GPT-6.2 Astra と比べたところ、評価者は GPT-6.3 Astra が作ったサイトを 5 回のうち 4 回近く選んだとされています。

どれも OpenAI が発表ページに載せた数字で、自分の課題で同じ差が出るかはこの表からは分かりません。Claude Opus 5.5 などほかのモデルから切り替えるかを決めるなら、後で述べる手順で自分の課題を使って比べてください。

## 発表ページに書かれていないことは？

発表ページには、日本で使えるかと、利用者が何をすべきか (既存の設定の変更など) が書かれていません。既存のモデルの提供が変わるかどうかも分かりません。

| 書かれていない項目 | 開発者の判断への関わり |
| --- | --- |
| 日本を含む地域での提供 | 日本の契約で選べるかは、自分の画面と関連ページの記載で確かめる |
| 利用者への推奨・求める対応 | 既存の設定の変更など、利用者に求める対応は無い (使い始め方の案内はある)。切り替えるかどうかは自分で決める |
| 既存のモデルの提供が変わるか | API で `gpt-6.3-astra` を呼べると確かめるまでは、移行の日程を決めない |

:::message
関連ページの Astra for Law は、ChatGPT Enterprise の顧客が Trusted Access Program を通じて (API 経由を含めて) アクセスを申請できる製品で、そのページには GPT-6.3 Astra で動いていると書かれています。Astra for Law の申請手続きは、API で `gpt-6.3-astra` を使う条件とは別のものとして読んでください。
:::

## Codex と API を使う開発者が今週やることは？

まず、自分の契約で GPT-6.3 Astra を選べるかを自分の画面で確かめてください。選べることを確かめたら、比べる前に課題と記録する項目を決めます。

:::message
以下は筆者がすすめる進め方で、OpenAI が求めている対応ではありません (発表ページに利用者への推奨は書かれていません)。
:::

### 1. ChatGPT・Codex・API で選べるかを確かめる

自分が使っている ChatGPT と Codex の画面で、モデルの選択肢に GPT-6.3 Astra が出るかを見ます。

API では、今使っているリクエストのうち、モデルの指定だけを `gpt-6.3-astra` に替えて 1 回送ります。ほかの部分は替えません。

```json
"model": "gpt-6.3-astra"
```

API の料金は GPT-6.2 Astra から変更なしと発表されています。実際にかかった費用は、手順 2 の表の「利用枠の消費」の列で記録してください。

ChatGPT・Codex で選択肢に出たか、API で成功したかエラーが返ったかを、下の表の「選べたか」の列に書きます。提供は順次なので、結果は次のような表で契約の種類ごとに残します。

| 確かめた場所 | 契約の種類 | 選べたか | 確かめた日 |
| --- | --- | --- | --- |
| ChatGPT | (例: Business) | | |
| Codex | (例: Business) | | |
| API (`gpt-6.3-astra`) | (自分の API の契約) | | |

同じチームで契約の種類が複数あるなら、行を分けます。

### 2. 比べる課題と記録する項目を先に決める

今使っているのが GPT-6.2 Astra でも、Claude Opus 5.5 などほかのモデルでも、GPT-6.3 Astra と比べる前に課題を決めます。記録するのは、成功したか・かかった時間・利用枠の消費の 3 つです。

| 課題 | モデル | 成功したか | かかった時間 | 利用枠の消費 |
| --- | --- | --- | --- | --- |
| (自分の課題 A) | GPT-6.3 Astra | | | |
| (自分の課題 A) | 今使っているモデル | | | |

この表は記録の形の例です。課題は自分の普段の作業から選んでください。発表ページの位置づけやベンチマークの数字は、手元の課題での結果の代わりにはなりません。比較が終わるまでは、既存のモデルの設定を変えないでください。

### 3. 週の後半に発表ページをもう一度確かめる

手順 1 の表の「確かめた日」の列を更新するついでに、発表ページを開き直します。日本での提供や API の条件について書き足しが無いかを見て、あれば表の横にメモしておきます。

### 4. 安全面の社内審査があるなら system card を読む

GPT-6.3 Astra の Preparedness Framework での閾値は、GPT-6.2 Astra と同じです (発表ページの「Safety and alignment」の節)。

| 領域 | 閾値 |
| --- | --- |
| サイバーセキュリティ | Critical |
| 生物・化学の能力 | High |
| AI の自己改善 | High |

同じ節には、一部の評価で次の振る舞いが出やすくなったともあります (主に重大度の低いもの)。

- 警告を越えて作業を続ける
- 利用者が頼んだ範囲を超えて動く

社内の審査に新しいモデルの評価の記録を出す必要があるなら、発表ページが評価の詳細の置き場として案内している system card を開き、審査の書式が求める項目と突き合わせてください。

## まとめ

今週はまず、ChatGPT・Codex・API で GPT-6.3 Astra を選べるかを契約の種類ごとに記録し、週の後半に発表ページの書き足しを確かめてください。切り替えを検討しているなら、課題と記録する項目を決めてから比べ、比較が終わるまでは既存のモデルの設定を変えません。安全面の社内審査があるときだけ、system card も読みます。

関連ページ (Astra for Law・Mazda との協業・Preparedness Framework) の内容や、業種ごとの影響の整理は、[OpenAI Astra 発表とは？GPT-6.3 Astra を業務で使う会社が確認すること](https://nands.tech/posts/openai-gpt-6-3-astra-announcement-0m9dq2) にまとめています。
