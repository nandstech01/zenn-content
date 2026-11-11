---
title: "Fable 5.2 への移行手順｜Fable 5.1 から切り替える effort とモデル ID の設定"
emoji: "🔀"
type: "tech"
topics: ["claude", "claudecode", "anthropic", "llm"]
published: true
---

Fable 5.1 から Fable 5.2 に乗り換えるときに変えるのは、主に次の 3 か所です。

- **モデル ID**: `claude-fable-5-1` を `claude-fable-5-2` に変えます。Amazon Bedrock では `anthropic.claude-fable-5-2` です。
- **effort**: 指定しないと、Claude Code では medium、API では high から始まります。Claude Code で high から始めるには、段階を自分で指定します。
- **API のパラメータ**: `tool_choice` の型 `any`・`tool` でツールの使用を強制すると 400 のエラーになるので、強制をやめます。`temperature`・`top_p`・`top_k` は省きます。

この記事では、この 3 か所を手元で試せる手順にして説明します。乗り換えるかどうかを決める材料として、当社が両モデルを同じ課題で比べた実測の数字も短く紹介します。

## Fable 5.1 から Fable 5.2 に移るべき？公式の扱いと実測で分かったことは？

公式の文書は、Fable 5.2 への移行を検討するよう案内しています。当社が小さな課題で測ったところ、成功数は変わらず、費用は下がり、時間は延びました。

| モデル | 状態 | 公開・提供の終了 |
| --- | --- | --- |
| Fable 5.2 | `Active (latest)` | 公開は November 9, 2026。提供の終了は November 9, 2027 より前にはならない |
| Fable 5.1 | `Active (legacy)` | 提供の終了は September 1, 2027 より前にはならない |

Fable 5.1 は今も使えますが、モデルのページでは移行の検討を勧めています。Choosing a model のページは、Fable 5.2 を「すべての顧客が使えるモデルの中で最も能力が高いモデル」と位置づけています。

:::message alert
Fable 5.2 は 30 日間のデータの保持が前提です。データを保持しない契約 (zero data retention) では、Anthropic が明示的に認めない限り使えません。移行の前に契約の条件を確かめてください。
:::

当社では、小さな Node.js の 6 課題を両モデルに各 3 回解かせました。effort はどちらも high に固定し、Claude Code 2.1.296 の非対話モードで、2026年11月10日 (日本時間) に実行しました。値は 1 回あたりの中央値です。

| モデル (effort) | 成功 | 時間 | 出力トークン | 費用 (API 換算) | Fable 5.1 との比 (時間 / 費用) |
| --- | --- | --- | --- | --- | --- |
| Fable 5.2 (high) | 18/18 | 43 秒 | 5,223 | $0.27 | 1.24 倍 / 0.74 倍 |
| Fable 5.1 (high) | 18/18 | 35 秒 | 3,265 | $0.36 | 基準 |

費用は Claude Code が記録した API の定価換算の値で、実際の請求額ではありません (実行は Max プランで行いました)。出力トークンには思考のトークンを含みます。

課題ごとに見ても、向きは同じです。費用の中央値はどの課題でも Fable 5.2 が下回りましたが、課題 1・4 は回ごとの差の範囲に収まっています。CLI の起動から終了までの時間の中央値はどの課題でも Fable 5.2 が上回り、課題 3・4 は回ごとの差の範囲でした。

この結果を用途に当てはめると、選ぶモデルは次のとおりです。

| 用途 | 選ぶモデル | 理由 (当社の実測) |
| --- | --- | --- |
| 同じ種類の作業を繰り返し自動で回し、費用が積み上がる | Fable 5.2 | 費用の中央値が小さい |
| 対話で結果を待つ時間を短くしたい | Fable 5.1 | 時間の中央値が短い |

この表は小さな 6 課題での結果に基づきます。難しい課題、長時間のエージェント作業、大きなリポジトリ、high 以外の effort は確かめていません。

## Fable 5.2 の料金は Fable 5.1 とどう違う？

Fable 5.2 の単価は、どの項目でも Fable 5.1 より低く設定されています。1 MTok あたりの単価は次のとおりです。

| 項目 | Fable 5.2 | Fable 5.1 |
| --- | --- | --- |
| 入力 | $8 | $10 |
| 出力 | $40 | $50 |
| 5 分のキャッシュ書き込み | $10 | $12.50 |
| 1 時間のキャッシュ書き込み | $16 | $20 |
| キャッシュの読み出し | $0.20 | $0.25 |

どちらも、Batch API では入力と出力が 50% 引きです。実測の費用も、この単価と同じ向きでした。出力トークンの中央値は Fable 5.2 のほうが多かったのに、18 回の合計 (API 定価換算) は Fable 5.2 が $5.63、Fable 5.1 が $7.16 でした。

## Claude Code で Fable 5.2 に切り替えるには？（/model・--model・設定ファイル）

`/model`・`--model`・設定ファイルの `model` のどれかで切り替えます。どの方法を使うかで、選んだモデルが保存されるかどうかが変わります。

`/model` は選んだモデルをユーザー設定の `model` に書き込みます。方法ごとの効く範囲は次のとおりです。

| 方法 | 効く範囲 |
| --- | --- |
| `/model` の選択の画面で Enter | 切り替えて、新しいセッションの既定として保存する |
| 選択の画面で `s` | このセッションだけ切り替える |
| `/model <name>` と直接打つ | Enter と同じ (既定として保存される) |
| `-p` の中で `/model` | そのセッションだけ。保存されない (Claude Code v2.1.205 以降) |
| `claude --model <name>` で起動・環境変数 `ANTHROPIC_MODEL` | それで起動したセッションだけ |
| 設定ファイルの `model` | 設定で固定する |
| 環境変数 `ANTHROPIC_DEFAULT_MODEL` | 新しいセッションの既定 |

いまのセッションを切り替えて、そのまま既定にもするなら次のように打ちます。

```text
/model claude-fable-5-2
```

既定は変えずに 1 つのセッションだけ Fable 5.2 で試すなら、起動するときに指定します。

```bash
claude --model claude-fable-5-2
```

複数の端末で別々のモデルを同時に使うときは、`/model` で切り替えずに、端末ごとに `--model` を付けて起動します。

## Fable 5.2 の effort はどの段階から始める？Claude Code と API で既定はどう違う？

公式の案内では、high から始めます。ただし既定の effort は、Claude Code の文書と API の文書で書かれ方が違います。

| 文書 | Fable 5.2 の既定の effort |
| --- | --- |
| Claude Code の Model configuration のページ | medium (Opus 5.5・Sonnet 5.5・Haiku 5.5 と同じ) |
| Effort のページと Models overview (API) | high (Fable 5.1 も high) |

文書どおりに読むと、Claude Code で何も指定しなければ medium から、API で effort を省けば high から始まります。当社の実測は high に固定したもので、Claude Code の既定 (medium) のままでの結果は測っていません。

### 段階の決め方

Fable 5.1 で使っていた段階を、そのまま持ち越すのは避けてください。Effort のページは、移行のときに自分の評価で段階を振り直すよう勧めています。

まず high から始めます。能力の伸びの大半は high で得られており、それより上では伸びが不ぞろいで課題によります。最も難しい長時間のコーディングやエージェント作業では、評価で伸びを測れた場合に xhigh に上げます。反対に、評価で品質が保てると分かった用途は medium や low に下げます。max は、モデルの上限を測るときや、時間とトークンを気にしないまれな課題のために取っておきます。

### Claude Code での指定

high にして既定として保存するには、次のように打ちます (このセッションだけにするなら、選択の画面で `s` を押します)。

```text
/effort high
```

`/effort` の効く範囲は、使い方によって次のように変わります。

| 使い方 | 効く範囲 |
| --- | --- |
| 選択の画面で Enter を押す、または段階の名前を打つ | 既定として保存され、以後のセッションにも効く |
| 選択の画面で `s` | このセッションだけ (Claude Code v2.1.257 以降) |
| `-p` の実行の中で `/effort` | そのセッションだけ。保存されない |
| `/effort auto` | いまのモデルに保存した段階を消す |

起動するときに、モデルと一緒に渡すこともできます。`--effort` はそのセッションだけに効きます。

```bash
claude --model claude-fable-5-2 --effort high
```

設定ファイルで決めるときは、プロジェクト・ローカル・管理者の設定か、`--settings` で渡す設定の最上位に `effortLevel` を書きます。ここに書いた `effortLevel` は、すべてのモデルに効きます。

```json
{
  "model": "claude-fable-5-2",
  "effortLevel": "high"
}
```

設定ファイルを編集せずに試すなら、起動するときに `--settings` で同じキーを JSON で渡します。

```bash
claude --model claude-fable-5-2 --settings '{"effortLevel":"high"}'
```

モデルごとに段階を変えたいときは、`modelSettings` で決めます。`effortLevel` に書ける値は `low`・`medium`・`high`・`xhigh` で、`modelSettings` で段階を決めていないモデルの既定になります。`max` はどちらのキーにも書けません。環境変数 `CLAUDE_CODE_EFFORT_LEVEL` でも決められます。

:::message
ユーザー設定の最上位の `effortLevel` が効くのは、Opus 5・Fable 5.1 とそれ以前のモデルです。Opus 5.5 とその後に出たモデルは、`/effort` か `/model` の選択の画面で段階を選ぶまで、それぞれの既定から始まります。Fable 5.2 で段階を決めるには、選択の画面で選ぶか、上のようにプロジェクトなどの設定や `--settings` に書きます。
:::

## API で claude-fable-5-2 を呼ぶとき、Fable 5.1 の設定から何を変える？

モデル ID を変え、Fable 5.2 の制約に合わせてリクエストのパラメータを見直します。ID は提供元によって違います。

| 提供元 | Fable 5.2 | Fable 5.1 |
| --- | --- | --- |
| Claude API・Microsoft Foundry・Claude Platform on AWS・Claude Models on Google Cloud | `claude-fable-5-2` | `claude-fable-5-1` |
| Amazon Bedrock | `anthropic.claude-fable-5-2` | `anthropic.claude-fable-5-1` |

Fable 5.2 のページと Effort のページが挙げる API での注意を、見直す項目として表にまとめます。

| 項目 | Fable 5.2 での扱い |
| --- | --- |
| 思考 | 常に有効で止められない。深さは effort で調整する |
| `tool_choice` | 型 `any` と `tool` でツールの使用を強制すると、400 のエラーが返る。強制をやめる |
| `temperature`・`top_p`・`top_k` | 省く |
| effort | 省くと high。評価で振り直す |
| `max_tokens` | high 以上では大きく取る |

`max_tokens` の行は Effort のページの案内です。`max_tokens` は思考と応答の文を合わせた出力の上限なので、high 以上では大きく取る必要があります。参考までに、当社の実測 (Claude Code・6 課題・各 3 回・effort high) では、思考のトークンの中央値が Fable 5.2 で 929、Fable 5.1 で 103 でした。最も大きな課題では 6,040 と 1,308 です。これは Claude Code での実測で、API の `max_tokens` を測ったものではありません。

## 自動で許可する操作を絞って使うときに気をつけることは？

拒否されるコマンドが増える可能性を見込んでおきます。当社の実行では、自動で許可されない操作は拒否する設定 (`--permission-mode dontAsk`) にしていました。拒否されたコマンドは実行されないまま作業が進み、合否は採点の結果だけで決めました。

| モデル | 拒否された回数 | 主な内訳 |
| --- | --- | --- |
| Fable 5.2 | 20 回 (18 回の試行のうち 17 回で) | 自動では許可されない形 9 回、ヒアドキュメントと `${...}` 6 回、ヒアドキュメント 4 回、ヒアドキュメント・ファイル操作・`$変数` を混ぜた形 1 回 |
| Fable 5.1 | 9 回 (18 回の試行のうち 9 回で) | 自動では許可されない形 8 回、ヒアドキュメント 1 回 |

拒否が時間や費用にどれだけ影響したかは切り分けていません。許可の範囲を絞った環境で Fable 5.2 に移すときは、拒否されたコマンドの数も確かめてください。

## まとめ

- モデル ID を `claude-fable-5-2` (Bedrock では `anthropic.claude-fable-5-2`) に変えます。Claude Code では `/model` (既定として保存) か `--model` (そのセッションだけ) を使います。
- effort の既定は Claude Code で medium、API で high です。high から始めるなら、Claude Code では `/effort high` か `--effort high` で指定します。
- API では `tool_choice` の `any`・`tool` による強制をやめ、`temperature`・`top_p`・`top_k` を省き、high 以上では `max_tokens` を大きく取ります。
- 当社の 6 課題 (effort high・各 3 回) では、成功数は同じで、費用 (API 定価換算) の中央値は 0.74 倍、時間の中央値は 1.24 倍でした。

課題ごとの時間と費用、思考のトークンとターン数の内訳、比較の限界、測定の再現の手順は、[Fable 5.2 と Fable 5.1 の違いを比較｜料金と速さを同じ課題で実測](https://nands.tech/posts/fable-5-2-vs-fable-5-1-benchmark-byyif0) にまとめています。
