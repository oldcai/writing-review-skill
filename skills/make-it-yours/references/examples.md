# Examples for the three rulers

All examples below were written for this repo. The drafts and the "author" answers are invented; they show the shape of a finding, not real facts.

## Ruler 1: the swap test

**English draft paragraph**

> Remote work has changed how teams collaborate. With tools like chat and video calls, people can work from anywhere, but communication challenges remain. That's why it's important for teams to be intentional about how they work together.

Finding:

```
P1 [Swap] "Remote work has changed how teams collaborate…": would fit any article on remote work; nothing here is yours.
Fix: replace with one thing that happened on your team. You need to add: a specific moment remote work went wrong or right for you (what, when, what it cost).
```

After the author supplied material (their words, not the editor's):

> In March our standup moved to chat, and for six weeks nobody noticed that two people were building the same import tool.

**Chinese draft paragraph**

> 在当今这个信息爆炸的时代，时间管理变得越来越重要。很多人每天忙忙碌碌，却总觉得事情做不完。因此，掌握科学的时间管理方法至关重要。

Finding:

```
P1 [Swap] 「在当今这个信息爆炸的时代……」：换到任何一篇讲时间管理的文章里都成立，没有你自己的东西。
改法：删掉，或换成你自己的一次经历。需要你补：哪一周、你记下的时间花在了哪里、哪个数字让你意外。
P1 [Specific] 「至关重要」：只说了重要，没说会发生什么。改法：写出不掌握会怎样，比如「[你漏掉的那件事] 晚了 [几天]」。
```

## Ruler 2: the wedge test

**Fits, write it in**

> The test suite passes. Customers still report the bug.

Try: *because* (no), *so* (no), *although* (yes): "The test suite passes, although customers still report the bug." Now it claims something checkable: the tests don't cover the path customers use. The editor can suggest that reading and ask the author to confirm.

**Nothing fits, ask**

> 我们换了新的看板工具。团队氛围好多了。

试塞：「因为」换了工具所以氛围好了？「虽然」？「所以」？都要编一层关系才说得通。

```
P3 [Wedge] 「我们换了新的看板工具。」/「团队氛围好多了。」：塞不进「因为 / 虽然 / 所以」，除非替你编一个因果。
需要你补：氛围变好和换工具有什么关系（比如换工具后少了什么会、少了什么争执），没有关系就删掉其中一句。
```

**"Not X but Y"**

> This isn't a tooling problem. It's a people problem.

Did anyone in the piece say it was a tooling problem? If not, drop the first sentence and say what the people problem is: who did what.

**Padded triplet**

> 这个方法简单、高效、可复制。

三个词里只有一个后面跟了证据（作者给了「两个下午学会」）。保留「简单」并写出那个证据，另外两个要么补证据要么删。

## Ruler 3: specific

| Draft | Problem | Suggested direction |
|---|---|---|
| "Studies show most users never change defaults." | anonymous authority | `You need to add: which study, or say "in our own logs…" if it's yours`, or "I suspect most users never change defaults." |
| 「项目最后还是延期了。」 | 没有人 | 「我把上线推迟了 [几天]，因为我低估了 [哪一步]。」需要你补：推迟几天、哪一步 |
| "This was a pivotal moment for the company." | empty weight word | say what happened next: "After that call we [what changed]." |
| 「打通数据闭环，形成增长抓手。」 | 装饰性比喻 | 说成大白话：哪份数据接到了哪里，谁因此能做什么 |

## Whole piece: an ending that recaps

> In summary, remember to be intentional, communicate clearly, and always keep learning. The future of work is bright!

```
[Whole] Ending recaps a list and reaches for optimism. Fix: stop after the last concrete point (the duplicated import tool), or return to it in one sentence.
```
