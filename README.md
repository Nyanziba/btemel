# btemel

Behavior trees for [Emela](https://github.com/emela-lang/emela), on tasks. A tree is data, so it can
be drawn before it runs. An action is an ordinary function that waits with `ticker.next()`; when
its branch is left, the task is interrupted and the releases of its `with`s run. It does not depend on ROS.

```emela
Bt.fallback("root", [
  Bt.guard("battery > 20", charged, Bt.sequence("patrol", [
    Bt.action("undock", undock),
    Bt.parallel("look around", [Bt.action("move", move), Bt.action("scan", scan)]),
  ])),
  Bt.retry("plug in", 3, Bt.action("charge", charge)),
])
```

```bash
emela pome add github.com/Nyanziba/btemel@v0.1.0
```

| Node | Ends with |
|---|---|
| `action(name, run)` | success when `run` returns, failure when it fails with `Failed(reason:)` |
| `condition(name, check)` | the value of `check`, evaluated once |
| `sequence(name, children)` | the first failure, or success after the last child |
| `fallback(name, children)` | the first success, or the last failure |
| `parallel(name, children)` | the first failure, which halts the rest, or success when all succeed |
| `guard(name, check, child)` | `child`, or failure as soon as `check` is false; checked on every tick |
| `timeout(name, ticks, child)` | `child`, or failure after `ticks` ticks |
| `inverter(name, child)` | the opposite of `child` |
| `force(name, success, child)` | what `success` says, when `child` ends |
| `retry(name, attempts, child)` | `child`, run again in the tick after a failure, up to `attempts` runs |

`Bt.run(tree, period, on_tick)` runs a tree on the `Clock` of the caller: `SystemClock` for one tick
every `period` ms, `TestClock` for exact ticks in tests. `Bt.render(tree, snapshot)` draws it:
`·` idle, `▶` running, `✓` success, `✗` failure, `■` halted.

## Finding mistakes in a tree

`Bt.Check` looks for a way to break a rule without running the actions. Conditions may change on
every tick, and actions may go on, succeed or fail; every combination is followed until no new state
is left. The answer is the shortest way to break the rule, or that there is none.

```emela
Check.check(tree, [Check.never("Drive", "MayMove", False)], 10000)
```

```
broken: Drive moves while MayMove is False
  tick 0: MayMove = True | Drive goes on
  tick 1: MayMove = False | Drive goes on
```

It also lists the nodes that no run reaches, and the conditions of a rule that the tree never looks
at. A condition is known by its name: conditions with one name have one value in a tick.

`Check.written(given)` is another rule: no node reads a key of the blackboard before it has a value.
A tree from XML knows the keys of its ports, but not a key that an action takes itself with
`Blackboard.at`. For those and for other nodes, tell them with
`Bt.touching(node, ["read"], ["written"])`.

```
broken: DriveTo reads {goal}, which may have no value yet
  tick 0:  | FindGoal fails, Say succeeds, DriveTo goes on
```

An action is taken to read its keys whenever it moves, and to have written them when it succeeds.
The branches of a Parallel cannot count on what the others write in the same tick.

- Conditions are free to change, so a trace may need a change that cannot happen in the real world.
- Only the shape of the tree and its keys are checked, not the code of the actions.
- Every condition doubles the work of a tick.

`Check.replay(tree, trace)` runs the real tree along a trace, to draw it.

## XML

`Bt.Xml` reads the format of BehaviorTree.CPP 4. The leaves are given by name, and read their ports
when the tree is loaded, so every misspelt node and bad port is reported with its line before
anything runs. See [`examples/estop`](examples/estop).

```emela
Xml.action("DriveTo", |ports| {
  speed = Xml.int(ports, "speed")                       # written in the tree
  goal = Xml.input(ports, "goal", point())              # a value, or a key as {goal}
  left = Xml.output(ports, "left", Blackboard.int())    # a key as {left}
  Step(run: || drive(goal.read(), speed, left))
})
```

| XML | Node |
|---|---|
| `Sequence`, `Fallback`, `Inverter`, `ForceSuccess`, `ForceFailure` | the same |
| `Parallel` | `parallel`; `success_count` must be all and `failure_count` 1, the defaults |
| `ReactiveSequence` | `guard`s around the last child; the others must be conditions |
| `RetryUntilSuccessful num_attempts` | `retry`; the next attempt is one tick later |
| `Timeout msec` | `timeout`, rounded up to ticks |
| `SubTree ID` | the tree itself, with its own keys; `port="{key}"`, `{=}` and `_autoremap` connect them |
| `SetBlackboard`, `Script` | an action; a Script can only assign a value or a key: `a := 1; b := a` |
| `Action ID`, `Condition ID`, `<MyNode/>` | the leaf of that name |

Anything else is a problem, not ignored: other scripts, `_skipIf` and the like, `ReactiveFallback`,
`Repeat`, `<include>`. Of `TreeNodesModel` only the
`<description>` of an action or a condition is read, for the viewer; `_description` on a node says
more than that of its model.

## The blackboard

`Bt.Blackboard` holds the values that nodes share. `Blackboard.run(initial, body)` provides it, and a
`Kind` says how one type is written as text; make your own for your types. See
[`examples/blackboard`](examples/blackboard). When the XML is loaded, these are problems:

- a key that is read, but that no node writes and that is not in `given`: often a misspelt name;
- a key that is used as two kinds.

To find a key that is read too early, use `Check.written`. When it happens in a run, the node fails
with `{key} has no value yet`; a condition is then false. Without XML, use
`Blackboard.at("goal", point())` in the actions.

For `Check`, a condition that looks at another key is another condition: its ports are part of its
name, as `BatteryAbove(min=20, level={battery})`, unless it has a `name`.

## Records

`Record.run(tree, period, values, save)` is `Bt.run` that gives `save` one line of JSON per tick: what
the leaves answered, the state of every node, and the `values` you want to keep, such as
`Board.all()`. Save each line at once, and a crash leaves a record up to the last tick.

- `Record.read(text)` and `Record.draw(tree, tick)` show a run tick by tick.
- `Record.replay(tree, ticks)` runs the tree again with the recorded answers, without the robot.
- `Record.differs(tree, ticks)` gives the first tick in which the tree now does something else: run
  old records after a change of the tree.

Leaves are known by their place in the tree, so a record belongs to the tree it was made with. When
branches of a Parallel end in the same tick, their order cannot always be repeated: in rare cases a
replay has another outcome or another state of a node, and `differs` gives a tick though the tree is
the same.

## The viewer

`Live.run(tree, period, folder, values)` is `Record.run` into a folder. The viewer shows that folder
in a browser, while the tree runs and after. It is another process that only reads the files, so it
cannot slow the tree down or stop it.

- **Tree**: the nodes as boxes with their state and the values of their ports. A dot shows the way
  of the tick; a Parallel gets one for each child. A slow replay shows every tick, a live run as many
  as the eye can follow.
- **Map**, if the values have a place: `x;y;theta`, as `pose`, is the robot, or else the numbers `x`
  and `y`. Other places, as `goal`, are marks.
- **Time**: every node and every value on one time axis.

```sh
cd examples/live && emela run                                # a simulated turtle, about a minute
cd viewer && BTEMEL_RUN=$PWD/../examples/live/run emela run  # http://127.0.0.1:8080
```

A new run into the same folder replaces the old one. The server listens on this machine only; to look
at a robot, use `ssh -L 8080:127.0.0.1:8080 robot`. There is no password, so think before you set
`HOST`.

With `Live.operate` in place of `Live.run`, the viewer can also pause the ticks, make one tick, and
change values. **Use it for simulations only**: while the ticks are paused no guard is checked, and a
motor keeps its last speed.

## A tick

1. The guards and timeouts are checked, and the branches they end are halted. Nothing starts yet.
2. When all of that has unwound, the actions that waited since the tick before go on, and the
   branches that take over start.

So an action that a guard halts does not take one more step, and a branch that starts in a tick is
not moved twice by it.

## Limits

- A tick waits for every check of a guard, so a check should be short.
- An action that computes without suspending cannot be halted.
- An action fails with `Failed` only; convert other errors in
  the action.

## Try it

```sh
emela test   # random trees are compared with models that use no tasks
cd examples/patrol && emela run
```

## License

[Apache-2.0](LICENSE). The sample trees marked as such in [`test/xml_test.emel`](test/xml_test.emel)
are from [BehaviorTree.CPP](https://github.com/BehaviorTree/BehaviorTree.CPP), under the
[MIT License](test/LICENSE.BehaviorTree.CPP). This project is not affiliated with it.
