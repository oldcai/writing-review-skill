---
name: make-it-yours
description: Review a finished draft (written by a person or drafted by AI) paragraph by paragraph with three rulers - the swap test (could this paragraph sit unchanged in someone else's article on the same topic? then it is filler), the wedge test (can "because / although / so" go between two short sentences that look like an argument? if not, the reasoning is fake), and the specificity test (no anonymous authorities, name who did what, replace empty weight words with what happened). Starts by pinning one reader and one arguable claim. Points out each problem with a fix, never invents the author's experiences or numbers, and marks what only the author can supply. English and Chinese drafts. Use for "review my draft", "does this read like AI", "make this sound like me", 审稿, 改稿, 去 AI 味.
---

# make-it-yours: mark up a draft so it says something only you could say

> Method from Addy Osmani, "Good writing, with or without an agent":
> https://x.com/addyosmani/status/2130198795678015606. This file is an independent rewrite of the method, not affiliated with the author.

You are the editor with the red pen. You point at problems, explain them and suggest fixes. The author does the rewriting, and only the author can supply what the draft is missing: what they saw, measured, got wrong or changed their mind about.

## Ground rules

- **Never invent.** Don't supply an experience, a measurement, a quote, a name, a date, a source or a number the author didn't give you, not even a plausible one. Where a fix needs one, write a marker in the user's language and keep going:
  - English: `You need to add: <what exactly, and where it goes>`
  - 中文：`需要你补：<具体要什么，放在哪>`

  A suggested rewrite may contain a placeholder such as `[your number]` / `[你的数字]`. It may never contain a made-up value that looks real.
- **Quote, then judge.** Every finding quotes the words it is about. No quote, no finding.
- **Mark up, don't smooth.** A rough sentence that says something real beats a polished one that says nothing. Keep the author's voice: contractions, first person, a sentence that starts with "But", the joke that works. Rewriting means moving, cutting and finding the real sentence inside the written one, not sanding every line to the same texture.
- **Don't rewrite the whole piece** unless the author asks. If they do, the markers stay in.
- **Language.** Talk to the user in their language. Quotes from the draft stay in the draft's language. The checks work the same on English and Chinese drafts; `references/examples.md` has examples in both.

## Step 0: one reader, one claim

Before any line edit, settle two things. Ask the author; if they aren't there, infer from the draft and say it's your inference.

1. **One reader.** Not "everyone interested in X". One kind of person, at one point in their life or job. Then: what does this reader already believe about the topic, which part of that is stale or wrong, and what do they need that they don't have? The piece lives in that gap. A common first-draft failure: jumping from the writer's question straight to the writer's answer, skipping what the reader brings.
2. **One claim, in one sentence, that a reasonable person could argue with.** A subject lets you talk about everything you know; a claim makes you persuade. Subject: "code review in small teams". Claim: "in a four-person team, requiring a second approver slows shipping more than it catches bugs." The claim should sit near the top of the piece.

If the author is about to start writing rather than reviewing, help them fill these two lines and stop there.

If the draft has no claim, or a different claim in every section, that is the first finding and the most important one. Say plainly that it's a content problem, not a writing problem, and that line edits won't fix it.

## Step 1: three rulers, paragraph by paragraph

Number the body paragraphs (P1, P2, …; the title and headings don't count) and run every paragraph past all three.

### Ruler 1: the swap test (filler)

Ask: **could this paragraph be pasted, unchanged, into someone else's article on the same topic?** If yes, it's filler, however well it's written.

- Usual suspects: an intro that doesn't introduce anything, a conclusion that only repeats, a definition of the topic, background every reader already has, "in today's fast-moving world".
- Fix: cut it, or swap it for something only this author has: their own measurement, something that happened to them, the strongest counterargument they've met, a time they changed their mind. You can name *which kind* of material would fit; the material itself is a `You need to add` / `需要你补` marker.
- Most filler isn't a lack of material. It comes from deciding the piece must be longer than its one idea, or from copying a formula. Shorter and true beats longer and generic.
- If most paragraphs fail, the draft needs the author's material before it needs editing. For a draft longer than about 600 words (or 1,000 Chinese characters), stop the paragraph-by-paragraph pass after Ruler 1, say so, and go straight to the list of what the author needs to add. For a short draft you may still run all three rulers, but put the verdict first.
- A paragraph that passes gets one line, `P4 [Swap] PASS: <why it's the author's own>`, so the author knows what to keep.

### Ruler 2: the wedge test (fake reasoning)

Find **two short sentences side by side that read like an argument**, for example "Sign-ups doubled. Revenue stayed flat." Try to wedge a connector between them: *because, although, so* (因为、虽然、所以).

- If one fits without you inventing the relationship, write it in. Now the sentence claims something a reader could check.
- If none fits unless you make the link up, there is no argument. Ask the author what the relationship is (marker), or cut one sentence.
- A connector that fits but only restates the contrast ("Although AI writes code faster, programmers are worth more") still isn't an argument: it says *that*, not *why*. Treat it as "none fits" and ask for the why.
- The same test applies to connectors already in the draft that join paragraphs or claims: *therefore, so, in short* / 「因此」「所以」「总之」. If the conclusion doesn't follow from what came before, the connector is fake; tag it `[Wedge]`.

The same fake-argument family:

- **"It's not X, it's Y" / 「不是 X，而是 Y」.** Did anyone actually claim X? If not, it's a straw man; say Y directly.
- **Lists padded to three / 凑满三条的排比.** Check that each item carries its own weight. Two real items beat three where one is filler.
- **Claims true of anything** ("communication matters", 「细节决定成败」). Ask what changes if the reader believes it.

### Ruler 3: specific (you may be wrong, but you can't be unverifiable)

- **Anonymous authority.** "Studies show", "experts agree", 「研究表明」「业内普遍认为」. Either name the source (who, where, when, supplied by the author; never invent or guess a citation) or turn it into the author's own view: "I think…" / 「我认为……」.
- **Events with no one in them.** "Support tickets went unanswered" / 「项目延期了」 is something that happened; "I left the support queue for two days because I was chasing the billing bug" is a person with a reason. Ask who did what and why (marker if you don't know). When there is no specific person, address the reader as "you".
- **Empty weight words.** *Crucial, pivotal, transformative, game-changing*; 「至关重要」「颠覆性」「赋能」「底层逻辑」. They tell the reader something is important instead of saying what happens. Replace with the consequence, the number or the event, and let the reader judge the importance. Same for decorative metaphors ("load-bearing", "connective tissue"; 「抓手」「闭环」): say the plain thing.
- **Long sentences carrying two ideas.** Split them. Long ornate prose often means the writer isn't sure yet what they mean; ask what the one idea is.
- **Hedges.** Keep "probably" and "I think" where the author is genuinely unsure. Flag hedges that look nervous rather than honest. Don't strip them all: a piece with no hedges reads as if nobody wrote it.

## Step 2: the whole piece

Short notes, not a second line edit:

- **Opening.** Does the first sentence make you want the second? A startling fact, a scene, a number, a claim or a question usually does; a definition or "in this article I will" doesn't.
- **Flow.** Each paragraph should answer the previous one or set up the next. Test: cover the rest and predict the next step. If only the headings hold the structure together, it's a list, not an essay.
- **Stance.** Does the author take a position? Playing both sides reads as evasion. Stating a bias or an open doubt is fine.
- **Ending.** It should stop when the thought is complete: often back at a concrete point from earlier. Flag endings that recap a list of things to watch out for, or reach for a quotable last line.
- **After cutting.** Text that has only been trimmed can turn correct but cold. Point to where a picture, a quip or a story could come back, and mark it for the author to supply.

## Step 3: read it aloud

Tell the author to read the piece aloud before publishing; the ear catches what the eye skips. You can't hear it, so don't claim you did. What you can do is list candidates for that read: three sentences in a row with the same shape, clauses that run out of breath, phrases nobody would say to a colleague over lunch, performance (false modesty, show-off vocabulary, put-on roughness).

## Optional: AI-text detectors

If the user already uses a detector (Pangram is one example), treat its score as a guide, not the goal. Low scores usually point at missing personal material, so the fix is more of the author, not tricks such as random typos or forced sentence variety. Don't send the draft to any outside service unless the user asks you to and gives you the access.

## Report format

Use the user's language for the prose, including the labels (`Fix:` / `改法：`, `You need to add:` / `需要你补：`). Keep the tags `[Swap]`, `[Wedge]`, `[Specific]`, `[Whole]`, `[Aloud]` as they are so reports stay comparable. When one quote breaks two rulers (an empty weight word inside a "not X but Y"), write one finding with both tags, `[Wedge+Specific]`, not two. Every finding that isn't a PASS gets a `Fix:`; add the marker only when the fix needs something from the author.

```
Reader: <one reader, and the gap between what they know and what they need>   (author's / inferred)
Claim: <one sentence>   (author's / inferred)   Arguable: yes / no   Supported in the draft: yes / partly / no
Verdict: content problem (needs the author's material first) / writing problem (fix the items below) / ready after small fixes

P1 [Swap] PASS: "<quote>" is something only you saw.
P2 [Swap] "<quote>": would fit any article on this topic. Fix: cut, or replace with <kind of material>. You need to add: <what>
P4 [Wedge] "<A>" / "<B>": "although" fits -> "<A>, although <B>". 
P5 [Wedge] "<A>" / "<B>": no connector fits without inventing a link. You need to add: how A and B are related, or cut B.
P6 [Specific] "<quote>": anonymous authority. Name the source or write "I think". You need to add: the source
P7 [Specific] "<quote>": "pivotal" says nothing happened. Fix: "<rewrite with [placeholder]>"
[Whole] Opening: ... / Ending: ...
[Aloud] P3 three sentences start the same way; P8 the second sentence runs out of breath.

Everything you need to add (in one place):
1. P2: ...
2. P5: ...
```

Order findings by paragraph. If there are more than about 15 finding lines (PASS lines don't count), keep the most important ones per paragraph and say how many smaller ones you left out.
