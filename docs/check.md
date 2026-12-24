# 決まりを破る手順の見つけ方（Bt.Check）

元のコード：`src/check.emel` の `check`、`levels`、`move`、`values_of`、`Report`

`Bt.Check` は、「止まれの間は走らない」のような決まりを破る進み方が、ツリーに残っていないかを調べる。

アクションや条件の関数は 1 度も呼ばない。代わりに次のようにみなして、ありうる進み方を全部たどる。

- 条件は、ティックごとに真にも偽にもなる。
- 動いているアクションは、ティックごとに「続く」「成功」「失敗」のどれにもなる（例外は[1 ティックの分かれ方](#1-ティックの分かれ方)に書く）。

答えは 3 つのどれか。破る進み方があれば、いちばん少ないティックで破る手順（`Broken`）。無ければ `Holds`。状態が多すぎて調べきれなければ `GaveUp`。

## 使い方

元のコード：`src/check.emel` の `check`、`never`、`written`、`Rule`、`Report`、`UnknownAction`、`describe`、`word`、`levels`、`visit`、`move`、`looks`、`broken`、`reach`、`plans_of`、`replay`、`Replay`、`follow`、`fact`、`follow_moves`、`src/lib.emel` の `touching`、`telling`、`action`、`condition`、`guard`、`sequence`、`force`、`run`、`render`、`Node`、`Step`、`Ticker`、`src/xml.emel` の `made`、`Notes`、`touched`

`Check.check(tree, rules, limit)` に、ツリー、決まりの並び、調べる状態の数の上限を渡す。決まりは 2 種類ある。

| 決まり | 意味 |
|---|---|
| `Check.never("走る", "進んでよい", False)` | 条件「進んでよい」が `False` のティックに、アクション「走る」が動かない |
| `Check.written(["map"])` | 値がまだ無いブラックボードのキーを読まない。`map` には始めから値がある |

`written` を使うには、アクション、条件、Guard が読むキーと、アクションが書くキーを、`Bt.touching(node, 読むキー, 書くキー)` で教える。XML から読んだツリーでは、ポートのキーは教えなくてよい。

btemel を[入れたプロジェクト](../README.md)の `src/main.emel` に置けば、そのまま動く。

```emela
import Bt.{Node, Step, Ticker}
import Bt.Check
import Bt.Check.{Rule, UnknownAction}
import Std.Console.{Console, SystemConsole}

fn may_move() -> Bool {
  True
}

fn one_step() -> () uses { Ticker } {
  ticker <- Ticker
  ticker.next()
}

fn show(title: String, tree: Node[Step[{ Ticker }]], rule: Rule) -> () uses { Console } {
  console <- Console
  text = Check.describe(Check.check(tree, [rule], 10000)) escape {
    UnknownAction(name:) -> "アクション「#{name}」は、ツリーに無い"
  }
  console.print_line("# #{title}\n#{text}")
}

fn main() {
  with SystemConsole {
    find = Bt.touching(Bt.action("探す", one_step), [], ["goal"])
    drive = Bt.touching(Bt.action("走る", one_step), ["goal"], [])
    stop = Check.never("走る", "進んでよい", False)
    show(
      "始める前に 1 回だけ見る",
      Bt.sequence("root", [Bt.condition("進んでよい", may_move), drive]),
      stop,
    )
    show("走る間ずっと見る", Bt.guard("進んでよい", may_move, drive), stop)
    show(
      "探せなくても走る",
      Bt.sequence("root", [Bt.force("探せなくてもよい", True, find), drive]),
      Check.written([]),
    )
  }
}
```

```text
# 始める前に 1 回だけ見る
broken: 走る moves while 進んでよい is False
  tick 0: 進んでよい = True | 走る goes on
  tick 1: 進んでよい = False | 走る goes on
# 走る間ずっと見る
holds (looked at every state: 1)
# 探せなくても走る
broken: 走る reads {goal}, which may have no value yet
  tick 0:  | 探す fails, 走る goes on
```

1 つ目は、走り始めたあとに「進んでよい」が偽になっても走り続ける。2 つ目は `guard` が止めるので、破れない。3 つ目は、「探す」が失敗して `goal` に値が無いまま「走る」が読む。

`Broken` の `trace` を `Check.replay(tree, trace)` に渡すと、その手順どおりに `Bt.run` を動かし、ティックごとの `snapshots` を返す。`Bt.render` で描ける。このときも、葉の関数は呼ばれない。ただし `(or is halted first)` と付いた動きは、出てこないことがある（[間違えやすいところ](#間違えやすいところ)）。

どの進み方でも届かないノードがあると、`Holds` の表示に `never reached: 0/1` のような行が付く。`0/1` は、根の 2 番目の子。

## 探す順番

元のコード：`src/check.emel` の `check`、`levels`、`visit`、`broken`、`values_of`、`tick`、`Spot`、`Search`、`Way`、`Job`

```mermaid
flowchart TD
  prep(["まだ始めていない<br>ツリーから<br>調べ始める"]) --> found{"破る進み方が<br>見つかった？"}
  found -- はい --> broken(["Broken"])
  found -- いいえ --> over{"見た状態が<br>limit より<br>多い？"}
  over -- はい --> gave(["GaveUp"])
  over -- いいえ --> left{"次に調べる<br>状態がある？"}
  left -- いいえ --> holds(["Holds"])
  left -- はい --> step["その状態を全部、<br>条件の真偽の<br>組み合わせごとに<br>1 ティック進める"]
  step --> judge["出てきた進み方<br>1 つずつで<br>決まりを確かめる"]
  judge --> fresh["初めて見る状態を<br>次に調べる分に<br>入れる"]
  fresh --> found
```

1 周で 1 ティック分を全部調べてから次へ進むので、見つかった手順より少ないティックで破る手順は無い。

一度見た状態は、もう調べない。そこから先の進み方は同じになるから。ツリーが終わった進み方も、決まりを確かめるだけで、その先は無い。

## 例のツリーで起きること

元のコード：`src/check.emel` の `tick`、`begin`、`next`、`on`、`act`、`act_at`、`watch`、`watch_at`、`move`、`broken`、`visit`、`levels`、`describe`、`Live`

使い方の 1 つ目と 2 つ目のツリーを並べた。○ は「進んでよい」が真のティック、× は偽のティック。

```mermaid
flowchart LR
  subgraph always["走る間ずっと見る"]
    b0(["始める前"]) -- "○ 続く" --> b1["走っている<br>途中"]
    b0 -- "○ 成功・失敗<br>× 走らない" --> b2(["終わり"])
    b1 -- "○ 続く" --> b1
    b1 -- "○ 成功・失敗<br>× 止める" --> b2
  end
  subgraph once["始める前に 1 回だけ見る"]
    a0(["始める前"]) -- "○ 続く" --> a1["走っている<br>途中"]
    a0 -- "○ 成功・失敗<br>× 走らない" --> a2(["終わり"])
    a1 -- "○ 続く" --> a1
    a1 -- "○ 成功・失敗" --> a2
    a1 -- "× 走る" --> a3["決まりを<br>破った"]
  end
  classDef bad fill:#ffe0dc,stroke:#c0392b,color:#222
  class a3 bad
```

違うのは、走っている途中で × になったときだけ。

ティックの終わりに残る状態は「走っている途中」の 1 つだけ。表示の `looked at every state: 1` は、この数。始める前と終わりは数えない。

## 1 ティックの分かれ方

元のコード：`src/check.emel` の `tick`、`watch`、`watch_at`、`act`、`act_at`、`begin`、`next`、`on`、`move`、`join`、`each_of`、`unsure`、`word`、`Move`、`src/lib.emel` の `About`、`unknown`、`action`、`drive`、`exec`、`keep`、`expire`、`again`、`src/xml.emel` の `assign`、`script`、`set_blackboard`

1 ティックは、`Bt.run` と同じ 2 段に分けて計算する。

1. **見張りの段（`watch`）**：Guard の条件と Timeout の残りを確かめ、続けられない枝を終わらせる。順番が次の子に移っても、まだ始めない。条件の真偽が決まっていれば、結果は 1 つ。
2. **動きの段（`act`）**：途中のアクションを 1 歩動かし、順番が来た枝を始める。アクションが動くたびに、続く、成功、失敗の 3 通りに分かれる。

例外は、XML の `Script` と `SetBlackboard`。始めたティックで終わるので「続く」が無く（`instant`）、キーを読まなければ「失敗」も無い（`certain`）。

Parallel は、子の結果の組み合わせを全部作る。1 つでも失敗があれば Parallel も失敗で、ほかの子は動く前に止められたかもしれない。そういう動きには「確かでない」の印を付け（`sure: False`）、表示では `(or is halted first)` を添える。失敗した子が 2 つ以上なら、その子たちの動きも確かでない。

## 状態として覚えておくもの

元のコード：`src/check.emel` の `Spot`、`Live`、`begin`、`on`、`watch`、`watch_at`、`act`、`attempt`、`join`、`visit`、`check`

状態（`Spot`）は、ティックの終わりにツリーのどこが途中か（`Live`）と、値があるキーの並び（`written`）の組。

`Live` に入れるのは、Sequence と Fallback の何番目の子か、Parallel の子それぞれの様子、Timeout の残りのティック、Retry の残りの回数と、次の回を待っているところか。

始めてから何ティックたったかは入れない。だから状態の数には限りがあり、いつまでも続くアクションがあっても調べ終わる。`written` は、`Check.written` の決まりがあるときだけ使う。

## 決まりの確かめ方

元のコード：`src/check.emel` の `broken`、`better`、`looks`、`plus`、`beside`、`after`、`on`、`join`、`unsure`、`move`、`begin`、`watch`、`visit`、`Need`、`Info`、`Found`

- **`never`**：条件が指定した値のティックに、その名前のアクションが動いたら破れ。続く、成功、失敗のどれでも、動いたと数える。同じ名前のアクションが 2 つあれば、どちらも対象になる。
- **`written`**：値がまだ無いキーを読んだら破れ。アクションは動くたびに読むとみなす。条件は確かめたとき、Guard は始めるときと、そのあとの毎ティックに読む。

キーに値があるとみなすのは、書くアクションが成功したあと。同じティックの中でも、先に成功した子が書いたキーは、Sequence の次の子が読める。Parallel のほかの子は、次のティックまで読めない。どちらが先か決まっていないから。確かでない動きで書いたキーは、数えない。一度値があるとみなしたキーは、枝が止められても残る。

同じティック数の手順がいくつもあれば、`never` では、確かな動きで破るものを選ぶ。`written` では、動きが確かかどうかを区別しない。

## 間違えやすいところ

元のコード：`src/check.emel` の `check`、`levels`、`holds`、`values_of`、`names`、`broken`、`looks`、`move`、`join`、`each_of`、`unsure`、`word`、`describe`、`unused_line`、`UnknownAction`、`src/lib.emel` の `unknown`、`action`、`keep`、`body`、`drive`、`GateTicker`、`render`、`describe`、`src/xml.emel` の `asked`、`subtree`、`resolve`、`find`

- **`(or is halted first)` が付いた動きは、実際には起きないことがある。** 同じティックに Parallel の別の子が失敗し、先に止められるかもしれない。この動きだけが決まりを破っていても、`Broken` になる。もっと後のティックに確かな手順があっても、ティックの少ないこちらが出る。
- **条件の変わり方に制限は無い。** 現実には起きない変わり方の手順が出ることもある。
- **条件は名前で見分ける。** 同じ名前の条件は、1 ティックの間どこでも同じ値とみなす。実際の `Bt.run` は使う所ごとに関数を呼ぶので、値がティックの途中で変わると、`Holds` の範囲から外れる。
- **`ticker.next()` 以外で待つアクションは、範囲の外。** 時計や通信を待つアクションは、ティックと関係なく動く。
- **条件の名前を間違えても、エラーにならない。** `Holds` か `Broken` の表示に、`the tree never looks at: 名前` の行が付く。アクションの名前の間違いは `UnknownAction` で失敗する。
- **XML の条件の名前には、ポートも入る。** `name` を付けなければ、決まりには `MayMove(min=20)` のように書く。SubTree の中だけのキーを使う条件では、`name` を付けてもポートが入る。`Bt.render` で描くと、`?` の前までが名前。
- **キーの教え忘れは、答えを変える。** 読むキーを教え忘れると、早すぎる読み出しを見逃す。書くキーを教え忘れると、正しいツリーでも `Broken` になる。
- **`limit` は時間の上限ではない。** 1 ティックに調べる組み合わせは、違う名前の条件が 1 つ増えるごとに 2 倍、Parallel で同時に動くアクションが 1 つ増えるごとに最大 3 倍になる。状態の数を見るのも 1 ティック分を調べ終わるごとなので、`limit` より多く見てから `GaveUp` になる。

## ノードの種類を増やすとき

元のコード：`src/check.emel` の `Plan`、`plan_of`、`names`、`Live`、`begin`、`watch`、`act`、`follow`、`sample`、`replay`、`test/check_test.emel` の `random_tree`、`differs`、`search`、`random_runs_of_the_model_match_the_real_tree`、`with_keys`、`abouts`、`reads_too_early`、`compare_keys`、`random_trees_agree_on_keys_with_the_real_tree`

ここに書くのは、`Check` とそのテストで直す所だけ。

`Plan` に種類を足し、`plan_of`、`names`、`begin`、`watch`、`act`、`follow` に場合を足す。途中の様子が今の `Live` で表せなければ、それも足す。

`watch` と `act` は、当てはまらない組を最後の `_` で受けて「何も起きない」とする。書き忘れても、コンパイラは教えてくれない。

`test/check_test.emel` は、でたらめに作った 3,000 本のツリーで、`Check.sample` が選んだ進み方を `Check.replay` で動かし、動いたアクションと終わり方を比べる。新しい種類は、`random_tree` と、キーの検査に使う `with_keys`、`abouts` にも足す。あとの 2 つも、書き忘れてもコンパイルは通る。`with_keys` を忘れると、その種類の下にはキーが付かず、調べないままテストが通る。
