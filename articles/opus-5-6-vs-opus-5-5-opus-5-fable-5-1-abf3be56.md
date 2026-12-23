---
title: "Claude Opus 5.6 への移行手順｜Claude Code のモデル切り替えと effort を既定の medium にする設定"
emoji: "🔁"
type: "tech"
topics: ["claudecode", "claude", "anthropic", "llm", "aiエージェント"]
published: true
---

Opus 5 や Opus 5.5 から Opus 5.6 に移るときは、使うモデルと effort の設定を見直します。要点は 2 つです。

- API のモデル ID は `claude-opus-5-6` で、既定の effort は `medium` です。
- Opus 5 のために `effortLevel` を `high` にしていると、`modelSettings` で Opus 5.6 に個別のレベルを決めていない限り、その値は Opus 5.6 にもそのまま効きます。

判断の目安として、当社の実測を 1 つだけ示します。依存のない小さな Node.js の 6 課題を各 3 回解かせたところ、Opus 5.6 (high) は 18/18 成功し、Opus 5 (high) と比べた中央値で時間 0.46 倍・費用 0.65 倍でした (費用は API の定価換算で、請求額ではありません。比べたほかの組も 18/18)。

## Opus 5.6 と Fable 5.2 はどの場面で選ぶ？Opus 5.5・Fable 5.1 はどうなる？

ほとんどの用途では Opus 5.6 から始めます。Fable 5.2 を使うのは次のような場面です。Anthropic の Models overview がこう案内しています。

- 高い推論力が要る作業
- 長時間のエージェント作業
- 高い effort の Opus 5.6 でも評価が足りないとき

Opus 5.5 と Fable 5.1 の文書のページには `Legacy` の表示があります。それぞれ Opus 5.6、Fable 5.2 への移行を検討するよう書かれています。今 Opus 5.5 や Fable 5.1 を使っているなら、移る先は次の表のとおりです。料金は最後の節にまとめます。

| モデル | API のモデル ID | 既定の effort | 文書の表示と移行先 |
| --- | --- | --- | --- |
| Opus 5.6 | `claude-opus-5-6` | `medium` | 迷ったらここから始める |
| Opus 5.5 | `claude-opus-5-5` | `medium` | `Legacy`。Opus 5.6 への移行を検討 |
| Fable 5.1 | `claude-fable-5-1` | `high` | `Legacy`。Fable 5.2 への移行を検討 |

Opus 5.6 は、数時間の自律的なコーディングや大規模なリファクタリングのような長い作業を想定したモデルです。当社の実測はこうした長い作業を含まないので、モデル選びは上の公式の案内を土台にしてください。

## Claude Code で Opus 5.6 に切り替えるには？

目的に合わせて、`/model`・`--model`・設定ファイルの `model` を使い分けます。

**作業中のセッションで切り替える (既定としても保存される)**: `/model` にモデルの ID を渡します。引数を付けずに打つと選択画面が開きます。`/model` で選んだモデルはユーザー設定の `model` に書き込まれ、新しいセッションの既定になります。そのセッションだけなら選択画面で `s` を押します。

```text
/model claude-opus-5-6
```

**起動するときに決める**: `--model` に ID を渡します。当社の測定でも、`--model` にはモデルの ID を渡しました。effort もあわせて明示するなら次の形です。

```bash
claude --model claude-opus-5-6 --effort medium
```

**ずっと Opus 5.6 を使う**: 設定ファイルの `model` に書きます。

```json
{
  "model": "claude-opus-5-6"
}
```

新しいセッションの既定は `ANTHROPIC_DEFAULT_MODEL` でも決められます。

## 選んだモデルはどこに保存され、いつまで効く？

保存されるかどうかと効く範囲は、選び方によって違います。次の表のとおりです。「その場だけ試したつもりが、次のセッションも Opus 5.6 だった」ということを避けるため、選ぶ前に確かめておきます。

| 方法 | 効く範囲 | 既定が変わるか |
| --- | --- | --- |
| `/model` で選ぶ (選択画面では Enter) | そのセッションと、以後の新しいセッション | 変わる (ユーザー設定の `model` に書き込む) |
| `/model` の選択画面で `s` | そのセッションだけ | 変わらない |
| `/model` を非対話モード (`-p`) で使う | そのセッションだけ (Claude Code v2.1.205 以降) | 変わらない |
| `claude --model <alias\|name>` | それで起動したセッションだけ | 変わらない |
| 環境変数 `ANTHROPIC_MODEL` | それで起動したセッションだけ | 変わらない |
| 設定ファイルの `model` | 恒久的 | それ自体が既定 |
| `ANTHROPIC_DEFAULT_MODEL` | 新しいセッション | 新しいセッションの既定を決める |

その場で試すだけなら、`--model` や選択画面の `s` を使うと既定は変わりません。恒久的に使うなら、設定ファイルの `model` に書きます。

## Opus 5.6 の effort はどこで設定する？

effort には 3 つの設定方法があります。`/effort`、`--effort`、設定ファイルです。

セッション中の `/effort` は、引数で動きが変わります。

| 打ち方 | 動き |
| --- | --- |
| `/effort` (引数なし) | スライダーでレベルを調整する |
| `/effort` の後にレベル名 | そのレベルを指定する |
| `/effort auto` | 使っているモデルに保存したレベルを消す |

起動時の `--effort` にレベル名を渡すと、そのセッションだけに効きます。設定ファイルのキーは 2 つです。`modelSettings` はモデルごとのレベルを決めます。`effortLevel` は、個別の設定がないモデルの既定を決めます。`effortLevel` に書けるのは `low`・`medium`・`high`・`xhigh` のどれかです。

セッション中に Opus 5.6 の既定のレベルにするなら、レベル名を付けて実行します。

```text
/effort medium
```

始めるレベルは `medium` です。Anthropic の Effort のページの案内に沿うと、手順は次のようになります。

1. Opus 5.6 の既定の `medium` を明示して設定する
2. 自分の課題でほかのレベルを試す
3. 品質が落ちない作業は `low` に、品質が上がって費用に見合う作業は高いレベルにする

使い分けの例として、Anthropic の記事「Spending your effort」は、通常のソフトウェア開発では、`low` で実装し、内容を確かめたうえで `high` で検証とテストをする進め方を紹介しています。

なお、当社の実測は Opus 5.6 の `high` だけで、`medium` や `low` の結果はありません。

## Opus 5 から移ると effort が high のままになるのはなぜ？直すには？

原因は `effortLevel` の効き方です。`effortLevel` に書いたレベルは、個別の設定がないすべてのモデルの既定になります。Opus 5 の既定は `high` です (当社の比較の記録による)。Opus 5 のために `effortLevel` を `high` にしたまま Opus 5.6 に切り替えると、`modelSettings` で Opus 5.6 に個別のレベルを決めていない限り、`high` がそのまま効きます。

Opus 5.6 の既定は `medium` です。前の節の案内どおり `medium` から始めるには、次のどちらかの方法で直します。目的に合わせて選びます。

1. **Opus 5.6 だけレベルを決める**: `modelSettings` で Opus 5.6 に個別のレベル (例: `medium`) を決めます。`effortLevel` の `high` はほかのモデルの既定として残り、Opus 5.6 には個別の設定のほうが効きます。`effortLevel` の `high` をほかのモデルに残したいなら、こちらを選びます。`modelSettings` の詳しい書き方は、Claude Code の Model configuration のページで確認してください。
2. **既定そのものを変える**: `effortLevel` を `medium` に書き換えます。個別の設定がないモデルは、すべて `medium` になります。すべて `medium` でよいなら、こちらを選びます。

2 の方法の例です。直す前 (Opus 5 のために書いた設定):

```json
{
  "effortLevel": "high"
}
```

直した後:

```json
{
  "effortLevel": "medium"
}
```

:::message alert
`max` は `modelSettings` と `effortLevel` のどちらのキーでも受け付けません。
:::

これとは別に、Opus 5.6 を使っているときに保存したレベルを消すには `/effort auto` を使います。

```text
/effort auto
```

1 回だけ別のレベルで試すなら、`--effort` で起動します。`--effort` はそのセッションだけに効くので、保存した設定を汚しません。

## API で Opus 5.6 を呼ぶときのモデル ID と注意点は？

Claude API のモデル ID は `claude-opus-5-6` です。Amazon Bedrock では ID が違います。

| 提供先 | モデル ID |
| --- | --- |
| Claude API | `claude-opus-5-6` |
| Amazon Bedrock | `global.anthropic.claude-opus-5-6` |

effort を指定しなければ既定の `medium` で動きます。前の節のとおり Opus 5 の既定は `high` なので、Opus 5 で指定を省いていた場合は低いレベルになります。Opus 5.5 から移る場合、既定はどちらも `medium` で変わりません。

注意点がもう 1 つあります。Opus 5.6 には 30 日間のデータ保持が必要です。ゼロデータ保持の対象でない組織が、この要件を満たさない要求を送ると、Claude API は 400 エラーを返します。移行の前に、自分の組織のデータ保持の設定を確かめておいてください。

## 料金は Opus 5.5 から変わる？

変わりません。Opus 5.6 の API の料金は、100 万トークンあたり入力 $4・出力 $20 で、Opus 5.5 と同じです。

Fable 5.1 の単価は入力 $10・出力 $50 で、Opus 5.6 より高い点を見込んでおきます。

価格表のページによると、Fast mode は割増料金で、出力トークンの速さが最大 2.5 倍になります。価格表のページは費用の比べ方も案内しています。Opus 5.6 から始め、低い effort や安いモデルを試し、完了した課題 1 件あたりの費用で比べます。

## まとめ

- モデル選びは、ほとんどの用途で Opus 5.6 から始めます。高い推論力や長時間のエージェント作業が要るとき、または高い effort の Opus 5.6 でも評価が足りないときは Fable 5.2 にします。Opus 5.5 と Fable 5.1 は `Legacy` です。
- Claude Code で `/model` を使うと既定として保存されます。そのセッションだけなら、選択画面で `s` を押すか `--model` を使います。
- Opus 5 用に `effortLevel` を `high` にしていたら、`modelSettings` で Opus 5.6 に個別のレベルを決めるか、`effortLevel` を `medium` に書き換えます。
- API の ID は `claude-opus-5-6` (Bedrock は `global.anthropic.claude-opus-5-6`) です。30 日間のデータ保持の要件を確かめておきます。料金は Opus 5.5 と同じです。

当社が Opus 5.6・Opus 5.5・Opus 5・Fable 5.1 を同じ 6 課題で比べた課題ごとの時間と費用、再現に使ったコマンドの形は、[Opus 5.6 の性能と料金を比較｜Opus 5.5・Opus 5・Fable 5.1 と同じ課題で実測](https://nands.tech/posts/opus-5-6-vs-opus-5-5-opus-5-fable-5-1-xjgzu9) にまとめています。
