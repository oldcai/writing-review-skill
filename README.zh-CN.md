[English](README.md) | 简体中文

# writing-review-skill

写完初稿后（不管是你自己写的还是 AI 起草的）的三道审稿：**`make-it-yours`** 查每一段是不是只有你写得出来，**`story-structure-check`** 查整篇的结构能不能让读者一路读下去，**`short-video-five-step-review`** 查短视频脚本里观众会在哪里划走。

agent 只批注、给改法，不替你编经历、数字或出处：只有你能补的东西，会以 **「需要你补：」** 开头单列出来（英文稿是 "You need to add:"）。

| skill | 管什么 | 方法出处 |
|---|---|---|
| `make-it-yours` | 一个读者、一句能被反驳的主张；逐段查注水、假推理、空话 | Addy Osmani《Good writing, with or without an agent》：https://x.com/addyosmani/status/2130198795678015606 |
| `story-structure-check` | 一句话定主线；写完过五关：开头、段间衔接、转折、拒绝召唤和付出代价、每节给读者带来的变化 | Koda（[@wadezone](https://x.com/wadezone)）《推特长文百万爆款的秘籍全公开！》：https://x.com/wadezone/status/2130183322303418740 （原文整理的是特雷·帕克、皮克斯故事脊梁、丹·哈蒙、沃格勒、马梅特等人的公开方法） |
| `short-video-five-step-review` | 15-90 秒的视频脚本：观众依次经过的五步（停下、留下、入戏、看完、转发），指出在哪里划走，并给出最先改的一处 | Tuan Le（[@tuanle](https://x.com/tuanle)）《A Masterclass On The Psychology Behind Addictive Storytelling》：https://x.com/tuanle/status/2127094045239566601 |

本仓库是对这三篇公开文章方法的独立整理和重写，不是原文的翻译或转载，和几位原作者都没有关联。

配套讲解视频：
- `make-it-yours`：https://youtu.be/KB-7V6720PU
- `story-structure-check`：https://youtu.be/RJUyTIm_s-4
- `short-video-five-step-review`：https://youtu.be/xC7hW-iKIEg

## make-it-yours：三把尺子

动手改句子之前，agent 先帮你定下 **一个读者**（他已经知道什么、缺什么）和 **一句主张**：一句话说完，而且讲道理的人可能会反对。一篇稿子没有主张，是内容问题，改句子救不回来。

然后每一段过三把尺子：

1. **能不能换走。** 这一段能不能原样贴进别人写同一题目的文章里？能，就是注水，写得再顺也一样。换成只有你有的东西：你的测量、你的经历、你认真对待过的反驳、你改过主意的那一次。
2. **塞不塞得进。** 两句短句并排、看起来像在论证：中间能不能塞进「因为」「虽然」「所以」？不编一层关系就塞不进，就是假推理。同一类的还有「不是 X 而是 Y」和凑满三条的排比。
3. **够不够具体。** 「研究表明」「专家都同意」要么给出处，要么改成「我认为」；事件要写出是谁做的；「至关重要」「颠覆性」这类空词换成到底发生了什么。

最后对整篇看一遍（开头、衔接、立场、结尾），并提醒你发之前读出声。如果你在用 Pangram 之类的 AI 文本检测工具，分数当向导，不当目标。

## story-structure-check：写前定主线，写完过五关

- **写之前**：一句话：**谁**想要**什么**，遇到**什么障碍**，最后**怎么变了**。（或者用六句故事脊梁：很久以前 / 每天 / 有一天 / 因为这样 / 因为这样 / 直到最后。）
- **写初稿**：把框架全合上，用你自己的语气写。照着节拍表一格一格填，写出来就是平的。
- **写完过五关**：

| 关 | 问什么 |
|---|---|
| G1 | 开头答不答得出：谁想要什么、拿不到会怎样、为什么偏偏是现在？有没有写出预期和结果之间的落差？ |
| G2 | 段和段之间接的是「然后」，还是「但是」「所以」？ |
| G3 | 中段有没有一次明显的转向？长文里每隔一段有没有一个小转折（比如「你可能会说……」）？ |
| G4 | 写案例或复盘时，有没有写下手之前的犹豫（拒绝召唤），和第一次见效之后付出的代价？ |
| G5 | 每一节读完，读者的想法或情绪和读之前比有没有变化？ |

`skills/story-structure-check/references/rewrite-examples.md` 里有为本仓库新写的改稿示例：一条短帖从「然后」改成「但是 / 所以」，一个案例在作者补上犹豫和代价前后的对比，一份长文提纲怎么加中段转折。

## short-video-five-step-review：观众依次经过的五步

把短视频的脚本、分镜或口播稿交给 agent。它先指出这条视频套的是哪种格式，再按顺序查五步，每步给出 `过` / `不过` / `需要你补`，写明观众会在哪一镜划走、怎么改，最后只留一行：最先改哪一处。

| 步 | 问什么 |
|---|---|
| S1 Stop | 是不是观众见过的格式？有没有至少一处猜不到的东西？ |
| S2 Stay | 开头有没有避开产品？前 2 秒有没有开一个问题，并交代这是哪、谁在说、为什么可信？ |
| S3 Feel | 闭上眼，每句台词都想得出画面吗？讲的是观众的生活，还是产品的功能？ |
| S4 Finish | 每一镜都给了新信息吗？结尾兑现了开头摆出来的东西吗？ |
| S5 Send | 能用一句话转述吗？情绪够强吗？转发的人能借这条说自己什么？ |

它不替你编结果、数字或资历，也不保证播放量：只是一张检查表。带货视频里的功效、对比、价格说法，它会提醒你按平台规则和当地广告法核实。

## 仓库里有什么

```
skills/
  make-it-yours/
    SKILL.md                       读者 + 主张、三把尺子、整篇检查、报告格式
    references/examples.md         每把尺子的批注示例，中英文都有
  story-structure-check/
    SKILL.md                       主线、初稿规矩、五关、报告格式
    references/rewrite-examples.md 改稿前后对照
  short-video-five-step-review/
    SKILL.md                       格式一行、五步（S1-S5）、报告格式和「最先改哪一处」
```

## 安装

先把仓库克隆到本机：

```bash
git clone https://github.com/oldcai/writing-review-skill ~/writing-review-skill
```

**Claude Code**：全局放 `~/.claude/skills/`，或只给某个项目放 `.claude/skills/`。

```bash
# 全局
mkdir -p ~/.claude/skills
cp -R ~/writing-review-skill/skills/make-it-yours ~/writing-review-skill/skills/story-structure-check ~/writing-review-skill/skills/short-video-five-step-review ~/.claude/skills/

# 或只给当前项目
mkdir -p .claude/skills
cp -R ~/writing-review-skill/skills/make-it-yours ~/writing-review-skill/skills/story-structure-check ~/writing-review-skill/skills/short-video-five-step-review .claude/skills/
```

**Google Antigravity**：放进工作目录的 `.agents/skills/`。

```bash
cd ~/my-writing        # 换成你的工作目录
mkdir -p .agents/skills
cp -R ~/writing-review-skill/skills/make-it-yours ~/writing-review-skill/skills/story-structure-check ~/writing-review-skill/skills/short-video-five-step-review .agents/skills/
```

装好后新开一个对话，问一句「当前加载了哪些 skills？」，确认三个都在。

## 怎么用

把稿子放进工作目录（或者直接贴进对话），然后说：

- 「用 make-it-yours 审一下 `draft.md`，读者是 <谁>。」
- 「用 story-structure-check 查一下 `draft.md` 的结构。」
- 「用 short-video-five-step-review 查一下这条视频脚本。」把脚本或分镜贴进来。
- 还没动笔时：「帮我给一篇讲 <题目> 的文章定主张和主线。」agent 帮你填好这两行就停。

skill 文件用英文写，agent 会用你的语言和你说话，引用稿子时保留原文的语言。可以组合着用：故事或案例类的稿子先查结构，再用 `make-it-yours` 过一遍；视频脚本先用 `short-video-five-step-review`，再用 `make-it-yours` 过一遍台词。

## 局限

- 这是第二遍用的检查表，不是生成文章的办法。一篇里没有你自己东西的稿子，审完会满是「需要你补」，这正是它要告诉你的。
- agent 听不见。「读出声」还是你的事，agent 只能告诉你哪几处值得仔细听。
- 这里整理的方法来自写作者和编剧的实践经验，不是对照实验的结论。某一关没过，当成一个该问自己的问题，而不是必须服从的规定。

## License

MIT，见 [LICENSE](LICENSE)。
