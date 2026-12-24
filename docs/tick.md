# 1 ティックの中で起きること

元のコード：`src/lib.emel` の `run`、`drive`、`Ticker`、`GateTicker`、`keep`、`expire`、`exec`、`watched`、`part`、`Spanning`、`Waiting`、`Gates`、`slot`、`is_settled`、`body`、`again`

`Bt.run` は、ツリーを「ティック」という刻みで進める。アクションは `ticker.next()` を呼ぶたびに、次のティックまで待つ。

1 ティックは 2 段に分かれている。

1. **見張りの段**：Guard の条件と Timeout の残りを確かめ、続けられない枝を止める。この間、新しいノードは始まらない。
2. **動きの段**：止める枝が止まり終わってから、待っていたアクションが先へ進み、代わりの枝が始まる。

この順番と、待つ列を偶数用と奇数用に分けていること（[誰がどこで待つか](#誰がどこで待つか)）のおかげで、次の 2 つが成り立つ。

- `ticker.next()` で待っているアクションは、Guard に止められたティックに 1 歩も動かない。時計や通信など、ほかのものを待っているアクションは、止められるまで動く。
- ティックの途中で始まった枝が、同じティックに 2 歩動くことはない。

## 1 ティックの流れ

元のコード：`src/lib.emel` の `run`、`drive`、`keep`、`expire`、`exec`、`body`、`watched`、`part`、`Spanning`、`Waiting`、`Pulse`、`Gates`、`slot`、`is_settled`、`GateTicker`

```mermaid
flowchart TD
  start(["ツリーを始める<br>（ティック 0）"]) --> sleep["<b>動きの段</b><br>ノードが動く間、<br>period だけ眠る"]
  sleep --> tell["on_tick に<br>今の状態を渡す"]
  tell --> ended{"渡す前に<br>終わっていた？"}
  ended -- はい --> done(["結果を返す"])
  ended -- いいえ --> next["ティックの番号を<br>1 増やす"]
  next --> wake["<b>見張りの段</b><br>見張りを起こす"]
  wake --> settle["<b>見張りの段</b><br>見張りが<br>確かめ終わり、<br>止める枝が<br>止まり終わるまで<br>待つ"]
  settle --> go["<b>動きの段</b><br>待っていた<br>アクションに<br>合図を送る"]
  go --> fresh["<b>動きの段</b><br>順番が来ていた<br>ノードに<br>合図を送る"]
  fresh --> sleep

  classDef watch fill:#fff0d6,stroke:#c77700,color:#222
  classDef act fill:#dcefff,stroke:#1f6fb2,color:#222
  class wake,settle watch
  class go,fresh,sleep act
```

最初のティック（番号 0）だけは見張りの段が無く、`run` を呼ぶとすぐにツリーが始まる。

Guard は、順番が来て始まるときに条件を 1 回確かめ、そのあとは毎ティックの見張りの段で確かめ直す。

`on_tick` は、次のティックに進む直前に呼ばれる。ツリーが終わったあとにも、最後に 1 回呼ばれる。受け取る状態は、その番号のティックが終わったときのもの。

## Guard の条件が外れたとき

元のコード：`src/lib.emel` の `drive`、`keep`、`checking`、`watched`、`part`、`Spanning`、`Waiting`、`NodeScope`、`exec`、`body`、`first_of`、`Gates`、`slot`、`is_settled`

Fallback の下に、Guard 付きの「巡回」と、代わりの「充電」がある場合。

```mermaid
sequenceDiagram
  participant D as drive
  participant G as Guard（電池 > 20）
  participant P as 巡回
  participant C as 充電

  rect rgba(255, 170, 0, 0.12)
    Note over D,C: 見張りの段
    D->>G: 起こす
    G->>G: 条件を確かめる → 外れた
    G->>P: 割り込んで止める
    P-->>G: 止まり終わった（Halted）
    G-->>D: 片付いた
    G->>C: Guard は失敗。Fallback が次の枝へ進む
    Note over C: 始まらずに待つ
  end

  rect rgba(0, 140, 255, 0.12)
    Note over D,C: 動きの段
    D->>C: 始める
  end
```

「充電」がすぐに始まらないのは、外側や隣の枝の見張りも、同じティックで失敗するかもしれないから。

## 誰がどこで待つか

元のコード：`src/lib.emel` の `run`、`drive`、`Role`、`Pulse`、`slot`、`Gates`、`GateTicker`、`keep`、`expire`、`exec`、`again`、`body`、`Waiting`

| 待っているもの | 待つ列 | 起こされるとき |
|---|---|---|
| `ticker.next()` を呼んだアクション | `act_even`、`act_odd` | 次のティックの、動きの段 |
| 失敗して、次の回を待つ Retry | 同じ 2 本 | 次のティックの、動きの段 |
| Guard と Timeout の見張り | `watch_even`、`watch_odd` | 次のティックの、見張りの段 |
| 見張りの段で順番が来たノード | `fresh` | 同じティックの、動きの段 |

偶数用（`_even`）と奇数用（`_odd`）があるのは、いま起こす列と、起きたものがまた並ぶ列を分けるため。ティック 4 で起こすのは、ティック 3 で並んだ奇数用の列だけ。ティック 4 の中で並び直したものは偶数用の列に入り、ティック 5 まで起こされない。

## 使い方

元のコード：`Pome.toml`、`src/lib.emel` の `run`、`drive`、`guard`、`fallback`、`action`、`Ticker`、`Outcome`、`Snapshot`、`exec`、`body`、`checking`、`keep`、`watched`、`first_of`、`GateTicker`、`Waiting`、`Gates`

```sh
emela pome add github.com/Nyanziba/btemel@v0.1.0
```

`Bt.run(tree, period, on_tick)` に、ツリー、ティックの間に眠る長さ（ミリ秒）、ティックごとに呼ぶ関数を渡す。

```emela
import Bt.{Ticker}
import Std.Clock.{SystemClock}
import Std.Console.{Console, SystemConsole}
import Std.State.{State}

type Battery(level: Int)

# 1 ティックに 1 歩ずつ、n 歩進む。1 歩ごとに電池が 10 減る。
fn patrol(n: Int) -> () uses { Console, State[Battery], Ticker } {
  if n == 0 {
    ()
  } else {
    console <- Console
    battery <- State[Battery]
    ticker <- Ticker
    battery.update(|b| Battery(level: b.level - 10))
    console.print_line("  巡回: 1 歩（電池 #{battery.get().level}）")
    ticker.next()
    patrol(n - 1)
  }
}

fn charge() -> () uses { Console, Ticker } {
  console <- Console
  ticker <- Ticker
  console.print_line("  充電: 始めた")
  ticker.next()
  console.print_line("  充電: 終わった")
}

fn enough() -> Bool uses { Console, State[Battery] } {
  console <- Console
  battery <- State[Battery]
  ok = battery.get().level > 20
  console.print_line("  条件: 電池 #{battery.get().level} → #{ok}")
  ok
}

fn main() {
  with SystemConsole, SystemClock {
    console <- Console
    tree = Bt.fallback(
      "root",
      [
        Bt.guard("電池 > 20", enough, Bt.action("巡回", || patrol(9))),
        Bt.action("充電", charge),
      ],
    )
    (outcome, _) = State.run(Battery(level: 50), || {
      Bt.run(tree, 100, |s| console.print_line("ここまでがティック #{s.tick}"))
    })
    console.print_line("#{outcome}")
  }
}
```

電池 50 から始めて、「巡回」が 1 歩ごとに 10 使う。「条件」の行は、Guard が条件を確かめたとき。動かすと、こう表示される。

```text
  条件: 電池 50 → True
  巡回: 1 歩（電池 40）
ここまでがティック 0
  条件: 電池 40 → True
  巡回: 1 歩（電池 30）
ここまでがティック 1
  条件: 電池 30 → True
  巡回: 1 歩（電池 20）
ここまでがティック 2
  条件: 電池 20 → False
  充電: 始めた
ここまでがティック 3
  充電: 終わった
ここまでがティック 4
Succeeded
```

ティック 3 で条件が外れ、「巡回」は動かずに止まり、同じティックで「充電」が始まっている。

`Bt.run` が返すのは、成功なら `Succeeded`、失敗なら `Stopped(reason:)`。

## 間違えやすいところ

元のコード：`src/lib.emel` の `condition`、`guard`、`body`、`in_order`、`checking`、`keep`、`drive`、`part`、`Spanning`、`Gates`、`is_settled`、`again`、`watched`、`slot`、`Waiting`

- **`condition` は、順番が来たときに 1 回だけ確かめる。** Sequence の先頭に置いても、後ろのアクションが動いている間は見ていない。見張り続けたいときは `guard` を使う。
- **`period` は、ティックの間に眠る長さ。** 見張りの段での確かめ直しや `on_tick` に時間がかかると、その分だけティックの間隔が延びる。
- **Parallel の子が動きの段で失敗したときは、ほかの子がそのティックに 1 歩動くことがある。** 動くかどうかは、起こされた順番や木の深さで変わるので、当てにしない。
- **Retry の次の回は、失敗した次のティックに始まる。** 失敗したティックの中では、やり直さない。

## 部品の役割

元のコード：`src/lib.emel` の `run`、`drive`、`Pulse`、`Gates`、`slot`、`exec`、`body`、`watched`、`part`、`Spanning`、`Waiting`、`is_settled`、`keep`、`expire`、`NodeScope`、`again`

| 名前 | 役割 |
|---|---|
| `run` | 列や状態を用意し、ツリーと `drive` を並べて動かす |
| `drive` | ティックを進める |
| `Pulse` | ティックの番号、いまが見張りの段か、待っている数、見張りの数、成功した子の数、止めている途中のノード |
| `Gates`、`is_settled` | 列を選んで待たせる。起こす。片付くまで待つ |
| `Waiting`、`slot` | 待っている数を、列ごとに数える |
| `exec`、`body` | ノードを 1 つ動かす。種類ごとの動きは `body` |
| `watched` | Guard と Timeout で、見張りと子を並べて動かす。先に終わったほうで決まる |
| `part`、`Spanning` | 見張りと、成功した子を数える。Guard、Timeout、Parallel の子が止まり終わるまで、「止めている途中」の印を付ける |
| `keep`、`expire` | Guard の見張りと、Timeout の見張り |
| `NodeScope` | ノードの状態を記録する。割り込まれたら `Halted` にする |
| `again` | Retry の次の回 |
