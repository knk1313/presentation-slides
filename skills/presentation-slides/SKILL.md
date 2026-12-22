---
name: "presentation-slides"
description: "発表スライドを作る・直す・構成を考えるときに使う。聴衆とコアメッセージを決め、枚数と配分を計算し、1枚1メッセージのアウトラインを確認してからスライドに落とす手順。学会・卒論修論・ゼミ・LT・社内発表・提案資料のスライド、「スライド作って」「発表資料の構成を考えて」「このスライドを見直して」と言われたときは、形式（Slides・pptx・Markdown）を問わず使う。"
---

# How to make presentation slides

Use this procedure to make slides that get through to the audience. Before looks, decide who the audience is and the one thing they should take home, then work from the large shape down to details. Building one slide at a time from the start tends to break the time allocation and the story.

Reply and write the slides in the language the user writes in, unless they specify another.

This skill does not decide the output format (a Slides artifact, .pptx, Markdown, and so on). Follow the session's instructions and the user's choice, and use this skill to design and review the content.

## Underlying idea

Most presentation failures come from underrating the gap between speaker and audience. The audience knows less than the speaker, is starting to forget what was said, does not know what comes next, and has neither full motivation nor full energy to listen. So design for an audience that is not concentrating and knows little. A knowledgeable audience being somewhat bored is not fatal, but the reverse means nothing gets through.

However, a design the speaker cannot enjoy presenting makes the whole talk worse. A talk's quality is the speaker's performance times the material's quality, so respect the user's style preferences.

## Procedure

### 1. Set the premises

Read the following from the user's request and attachments. Ask one time, all together, only about missing items that change the design greatly (audience, talk length, type of presentation). If the user is away, make reasonable assumptions, state them at the top, and proceed.

- Audience: who they are, what they already know, and what they do not.
- Type of presentation and what must be conveyed: what must be conveyed is set by the type of presentation, not by what the speaker wants to say.
  - Conference talk for an accepted paper: 「面白い結果が出たので論文を読んでほしい」 (we got interesting results, so please read the paper). Not exhaustive detail.
  - Bachelor's or master's thesis review: 「正しい手順で研究した」 (I researched by a sound procedure), 「自分が何をしたか理解している」 (I understand what I did).
  - Meeting with a supervisor: may require things such as showing you understood prior work in fine detail.
  - Proposal or internal talk: the decision or action you want from the other side.
- Talk time and Q&A time.
- Venue: in person or online. In a room with a dim projector you cannot rely on color or animation.
- Core message: write in one sentence what you want the audience to take home. If you cannot, it is not yet time to start designing. Deciding either the audience or the core message changes the other, so go back and forth to settle them.

### 2. List the material

Write out all usable material without thinking about the story: motivation, background, method, concrete examples, experimental results, how to read the results, related work, limitations, future work, and so on. One piece of research has several motivations and readings, and which you adopt changes the story, so lay them all out before choosing.

### 3. Calculate the slide count and allocation

Guideline counts, including the title slide.

| Talk time | Time per slide | Example |
|---|---|---|
| About 10 minutes | 1 to 1.5 minutes | 10 minutes → 7 to 10 slides |
| 15 to 30 minutes | 1 to 2 minutes | 20 minutes → 10 to 20 slides |
| 60 minutes or more | 1.5 to 3 minutes | 60 minutes → 20 to 40 slides |

Give every slide at least 30 seconds. Any shorter and the audience misses it by glancing away briefly. Conversely, too long on one slide signals that the slide is overpacked or that talk not on the slides is bridging it; either way the audience cannot follow. The longer the talk, the longer the time per slide and the less content per unit of time.

Next, decide the allocation per part. For a research talk, for example: introduction 20%, method 40%, results 20%, related work and summary 20%. The allocation sets not only time but also the number of messages each part can make.

### 4. Choose a structure and build the outline

There are mainly three structures.

- Explanatory: help the audience understand a concept or mechanism. Explaining the premises is key.
- Problem-solving: problem → cause → solution → effect. The premise (why it is a problem) is key.
- Practice-sharing: what we did → what we learned → what you can take home.

Fit the material into the slide count and write a short key message for each slide. Example: 「Aは難しい」「AとBは似ている」「Bの手法をAに応用する」「具体例」「実験（実行時間）」. Vary the granularity with the audience's knowledge: finer for beginners, with premises omitted for experts.

### 5. Check the outline

Check in this order. The higher the item, the less it may be broken.

1. Does it fit the time? Look at the slide count of each part, not only the total. Running over time is worse than useless: it is harmful.
2. Is what must be conveyed included?
3. Is it a single path? Can each slide be understood from only the one right before it? The audience has forgotten anything 2 or more slides back. Even if the actual research was not a single path, prune it for the talk.
4. Is it concrete? Prefer a concrete but imprecise explanation over an accurate but abstract one. Decide here where to give concrete examples.
5. Is the difficulty right? Start with something everyone can agree on and finally reach beyond what the audience knows. Do not stay long in the hard parts; go up and come right back down. The whole takes a sawtooth shape.
6. Does the tension last too long? Limit runs of hard or serious slides to about 3 and insert slides that are easy to listen to.

Show the user the checked outline (a table with one row per slide: number, key message, part, estimated time) and get agreement before making the slides themselves, because rework is costliest at the structure stage. If the user is away, proceed and put the outline at the top.

### 6. Design the introduction and body

The introduction has two goals.

- Draw interest: show clearly the problem or question to solve. What one piece of research can solve is small, so add the background and outlook.
- Convey the gist from the introduction alone: do not make it so the point is unclear until the technical details are heard.

As long as both are met, the shorter the introduction the better; 1 to 2 slides is fine. If it must be long, make it two stages: first show an easy-to-grasp goal, then introduce the main topic.

The body tends to swell in volume and difficulty. Cut any topic you hesitated over explaining, since such content is often useless to the audience too. Narrow the topics and explain the remaining ones in reasonable depth. The guideline is 「聴衆にわからせる必要はないが、わかった気にはさせる」 (the audience need not fully understand, but should feel they did).

### 7. Handle unused material

Choose one of these.

- Mention it in related work or future work (the standard way).
- Collect it on one slide as 「時間の都合で触れない話」 (suited to talks with a separate paper).
- Make it a backup slide for Q&A (when there are earlier materials or slides cut during practice).
- Do nothing. Choosing what to drop is part of design.

### 8. Make each slide

You need not aim for perfection at first. However, before making the slides, read `references/slide-details.md` and follow it. It covers the flow between slides, the amount of information and text, color, animation, figures and code, jokes, and specific slides (title, table of contents, ending, breaks).

### 9. Review from the audience's viewpoint

Pretend you have forgotten the maker's intent and read through from the start as a first-time audience member.

- Can each part be spoken in the designed time?
- Are the transitions natural and "and so" connections?
- Is there anything tedious to explain, wasteful, or likely to be skipped without explanation?
- Does it assume you will say things not written on the slides?
- Does animation break the tempo?
- Are the break points clear?

Where something is hard to talk through, fix the slide instead of covering with talk. If it takes too long, suspect too much content rather than too little practice.

In AI-written text, remove AI-like style such as stock phrases and excessive emphasis. For slides to be published, tell the user to check the display on both PC and smartphone.

## Output

Besides the slides, attach notes to each slide (key points to say and estimated time). Finally, briefly append the outline table and a list of any assumptions made.

## When reviewing existing slides

Confirm the premises in step 1, then give findings from the viewpoints of step 5 (check the outline) and steps 8 and 9. Order findings by importance, and for each write which slide has what problem, why it is a problem, and how to fix it. Handle time overrun, missing essentials, and breaks in the story before color or fonts.

## When asked about preparing to present

If asked for advice on practice or delivery after making slides, read `references/delivery.md` and convey what it says.

## Sources

This procedure is based on the ideas of these 2 materials.

- 「良い発表をするために」 (material by a researcher in software science and programming languages, influenced by Simon Peyton Jones, "How to give a great research talk")
- yoshikoさん「伝わる発信のつくりかた」 (Zennfes 2026) https://yoshiko-pg.github.io/talks/zennfes-2026/
