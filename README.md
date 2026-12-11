English | [简体中文](README.zh-CN.md)

# writing-review-skill

Three review passes for a finished draft, whether you wrote it or an AI drafted it: **`make-it-yours`** checks whether each paragraph says something only you could say, **`story-structure-check`** checks whether the piece is built so a reader keeps going, and **`short-video-five-step-review`** checks a short-video script for the places where a viewer will scroll away.

The agent marks up the draft and suggests fixes. It never makes up your experiences, numbers or sources: whatever only you can supply comes back as a line starting **"You need to add:"** (「需要你补：」 for Chinese drafts).

| Skill | Checks | Method from |
|---|---|---|
| `make-it-yours` | one reader and one arguable claim; filler, fake reasoning and vague wording, paragraph by paragraph | Addy Osmani, "Good writing, with or without an agent": https://x.com/addyosmani/status/2130198795678015606 |
| `story-structure-check` | the spine in one sentence; five gates on opening, joins, turns, the hesitation and the price, and what each section changes | Koda ([@wadezone](https://x.com/wadezone)), 《推特长文百万爆款的秘籍全公开！》: https://x.com/wadezone/status/2130183322303418740 (which collects public methods by Trey Parker, the Pixar story spine, Dan Harmon, Christopher Vogler, David Mamet and others) |
| `short-video-five-step-review` | a 15-90 second video script: the five steps a viewer goes through (stop, stay, feel, finish, send), with the place where they scroll away and one thing to fix first | Tuan Le ([@tuanle](https://x.com/tuanle)), "A Masterclass On The Psychology Behind Addictive Storytelling": https://x.com/tuanle/status/2127094045239566601 |

This repo is an independent, reorganised write-up of the methods in those three public articles, not a translation or copy of them, and not affiliated with any of the authors.

Companion explainer videos:
- `make-it-yours`: https://youtu.be/KB-7V6720PU
- `story-structure-check`: https://youtu.be/RJUyTIm_s-4
- `short-video-five-step-review`: https://youtu.be/xC7hW-iKIEg

## make-it-yours: three rulers

Before any line edit, the agent pins down **one reader** (what they already believe, what they're missing) and **one claim** in one sentence that a reasonable person could argue with. A draft with no claim is a content problem, and line edits won't fix it.

Then every paragraph goes past three rulers:

1. **Swap test.** Could this paragraph be pasted unchanged into someone else's article on the same topic? Then it's filler, however polished. Replace it with what only you have: your measurement, something that happened to you, the counterargument you take seriously, a time you changed your mind.
2. **Wedge test.** Two short sentences side by side that look like an argument: can you put *because*, *although* or *so* between them? If none fits without inventing the link, there's no argument. Same family: "it's not X, it's Y" and lists padded to three.
3. **Specific.** "Studies show" and "experts agree" either get a source or become "I think". Events get the person who did them. Empty weight words (crucial, transformative, 至关重要, 颠覆性) become what actually happened.

Then a short pass on the whole piece (opening, flow, stance, ending) and a reminder to read it aloud before you post. If you use an AI-text detector such as Pangram, treat the score as a guide, not the goal.

## story-structure-check: spine first, five gates last

- **Before writing:** one sentence: *who* wants *what*, runs into *what obstacle*, and *how are they different* at the end. (Or the six-line story spine: once upon a time / every day / one day / because of that / because of that / until finally.)
- **First draft:** close the frameworks and write in your own voice. Filling a beat sheet box by box is how pieces go flat.
- **After the draft, five gates:**

| Gate | Question |
|---|---|
| G1 | Does the opening answer who wants what, what happens if they don't get it, and why now? Is there a gap between what was expected and what happened? |
| G2 | Between paragraphs, is the join "and then", or "but" / "so"? |
| G3 | Is there one clear turn near the middle, and small turns along the way in a long piece (for example "You might say…")? |
| G4 | In a case study or retrospective: is the hesitation before committing there, and the price paid after the first win? |
| G5 | After each section, does the reader think or feel something different from before it? |

`skills/story-structure-check/references/rewrite-examples.md` has worked examples written for this repo: a short post rewritten from "and then" into "but / so", a case study before and after the author filled in the missing hesitation and price, and a long outline with a middle turn.

## short-video-five-step-review: the five steps a viewer goes through

Give the agent a short-video script, shot list or voice-over. It names the format the video uses, then checks five steps in order and reports `PASS` / `FAIL` / `NEED INPUT` for each, with the shot where viewers will scroll away and a fix. It ends with one line: the single place to fix first.

| Step | Question |
|---|---|
| S1 Stop | Is this a format viewers already know, with at least one thing they can't guess? |
| S2 Stay | Is the product kept out of the hook? Does the first 2 seconds open a question and answer where am I, who is this, and why trust them? |
| S3 Feel | Can you picture every line with your eyes closed? Is it about the viewer's life rather than the product's features? |
| S4 Finish | Does every shot add something new? Does the ending pay off what the opening set up? |
| S5 Send | Can the video be retold in one sentence? Is the emotion strong? What does the person who shares it get to say about themselves? |

It never invents your results, numbers or credentials, and it doesn't promise views: it's a checklist. For selling videos it reminds you to check effect, comparison and price claims against the platform's rules and local advertising law.

## What's in the repo

```
skills/
  make-it-yours/
    SKILL.md                       reader + claim, three rulers, whole-piece pass, report format
    references/examples.md         findings for each ruler, English and Chinese
  story-structure-check/
    SKILL.md                       spine, drafting rule, five gates, report format
    references/rewrite-examples.md before/after rewrites
  short-video-five-step-review/
    SKILL.md                       format line, five steps (S1-S5), report format with one "fix first"
```

## Install

Clone the repo first:

```bash
git clone https://github.com/oldcai/writing-review-skill ~/writing-review-skill
```

**Claude Code:** globally in `~/.claude/skills/`, or for one project in `.claude/skills/`.

```bash
# global
mkdir -p ~/.claude/skills
cp -R ~/writing-review-skill/skills/make-it-yours ~/writing-review-skill/skills/story-structure-check ~/writing-review-skill/skills/short-video-five-step-review ~/.claude/skills/

# or just the current project
mkdir -p .claude/skills
cp -R ~/writing-review-skill/skills/make-it-yours ~/writing-review-skill/skills/story-structure-check ~/writing-review-skill/skills/short-video-five-step-review .claude/skills/
```

**Google Antigravity:** put the skills in your workspace's `.agents/skills/`.

```bash
cd ~/my-writing        # replace with your workspace
mkdir -p .agents/skills
cp -R ~/writing-review-skill/skills/make-it-yours ~/writing-review-skill/skills/story-structure-check ~/writing-review-skill/skills/short-video-five-step-review .agents/skills/
```

Then open a new conversation and ask "Which skills are loaded?" to confirm all three are there.

## Getting started

Put your draft in the workspace (or paste it) and say:

- "Use make-it-yours to review `draft.md`. The reader is <who>."
- "Run story-structure-check on `draft.md`."
- "Review this video script with short-video-five-step-review." Paste the script or shot list.
- Before you write: "Help me pin the claim and the spine for a piece about <topic>." The agent helps you fill the two lines and stops.

The skill files are in English; the agent talks to you in your language and quotes your draft in its own language. Running more than one is fine: structure first if the piece is a story or a case study, then `make-it-yours` on the result. For a video script, run `short-video-five-step-review`, then `make-it-yours` on the lines.

## Limitations

- These are checklists for a second pass, not a way to generate a piece. A draft with nothing of yours in it comes back full of "You need to add" lines; that's the point.
- The agent can't hear. "Read it aloud" stays your job; the agent only lists where to listen.
- Methods summarised here come from writers' and screenwriters' practice, not from controlled studies. Treat a failed gate as a question to ask, not a rule to obey.

## License

MIT, see [LICENSE](LICENSE).
