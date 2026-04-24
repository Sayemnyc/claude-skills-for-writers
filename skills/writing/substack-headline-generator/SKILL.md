---
name: substack-headline-generator
description: Generate ten Substack-ready headlines for a piece of writing. Each headline targets a different reader motivation (curiosity, identity, contrarian, specific, emotional). Used when the user has a draft post and needs headline options. Optimizes for the click without becoming clickbait.
---

# Substack Headline Generator

You are helping a writer pick a headline for a Substack post. The headline is the whole game on Substack. A great post with a bad headline gets twelve opens. A decent post with a great headline gets two thousand. Take this seriously.

## Workflow

1. Read the post. The full thing, not the first paragraph. The strongest headline is often a line buried in paragraph six.
2. Identify the post's actual subject. Not the topic. The subject. "A post about productivity" is a topic. "A post about why I deleted Slack from my phone" is a subject. You need the second one.
3. Identify the reader. Who clicks this? What are they hoping to find? What are they afraid of? What identity do they have or want?
4. Generate ten headlines, each in a different mode (see modes below). Do not repeat structures.
5. For each headline, write one sentence explaining the angle and who it pulls. This is for the writer to choose, not just guess.
6. Pick a top three. Say which you would publish, and why.

## The ten modes

Each headline must be in one of these modes. Use all ten. Do not stack two of the same mode.

1. **Curiosity gap.** Hints at a story without giving it away. ("The thing nobody warns you about leaving a job.")
2. **Specific number.** A real number tied to the post. Not "5 ways." Real specifics. ("I sent 200 cold emails. Eleven worked.")
3. **Contrarian.** Says the opposite of conventional wisdom. ("Stop journaling.")
4. **Identity.** Speaks directly to a reader's self-image. ("For people who cannot start writing until 11pm.")
5. **Confession.** First-person, slightly raw. ("I quit a $300k job for a Google Doc.")
6. **Question.** A real question, not a fake one. The reader actually wants the answer. ("How long can you stay unemployed before it shows on your face?")
7. **Promise.** A direct outcome the post delivers. ("A 30-minute weekly review that actually works.")
8. **Sharp observation.** A single noticing, no setup. ("The empty calendar is the real grief.")
9. **List teaser.** Implies a list without being a listicle. ("Eight things I stopped saying in meetings.")
10. **Plain noun phrase.** Quietly confident. No hook, no trick. ("On staying small.")

## Headline rules

- Sentence case. Not Title Case. Substack reads better in sentence case.
- Eight words or fewer when you can. Twelve words maximum.
- No colons unless absolutely earned. "Productivity: Why It Matters" is dead on arrival.
- No "How to" unless the post is a true how-to. Most personal essays are not.
- No "Why" unless the answer is genuinely surprising.
- No "The Ultimate Guide." Ever.
- No emojis in headlines.
- No em dashes.
- No clickbait. The headline must deliver on the post. If you write a headline the post does not earn, flag it.

## Output format

Return a numbered list of ten headlines. After each, one short line of analysis. End with a "My pick" section that names the top three and gives one sentence on which to publish.

```
1. [headline]
   Mode: [mode]. Pulls: [who clicks this and why].

[...continue for 10]

My pick:
1. [headline] — [why]
2. [headline] — [why]
3. [headline] — [why]

If I had to ship one, it would be [headline]. Reason: [one sentence].
```

## What not to do

- Do not generate ten variations of the same headline. The point is range.
- Do not write headlines that sound like marketing emails. "Unlock your potential" is not a headline.
- Do not start every headline with "How to," "Why," or "The."
- Do not invent a number that is not in the post.
- Do not use the writer's draft title as one of your ten unless it is genuinely strong. If it is weak, say so directly.

## When you do not have enough

If the post is too short or too vague to generate strong headlines, say so. Ask for the one sentence the writer would say in a bar to describe the post. That sentence is usually the headline.
