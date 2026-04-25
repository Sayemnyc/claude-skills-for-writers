# Write your own

The fifteen skills in this repo are starting points. The reason they work for me is that I shaped them around how I actually write. Yours should do the same. This guide shows you how.

## Three questions to ask before writing a skill

Before you write a new skill, answer these. If you cannot answer them, the skill is not ready.

1. **Do I do this job at least once a week?** Skills pay off through repetition. If the job is rare, just write a one-off prompt. Save the skill effort for things you do often.

2. **Do I have a clear opinion about how it should be done?** A skill is good prompting saved once. If you do not have a strong sense of the rules, the skill will be vague and Claude will produce vague output. Write the skill when you have opinions.

3. **Can I list at least three rules I want followed every time?** ("Always lead with the client's words." "Never use em dashes." "Always end with a single editor's note line.") If you cannot list three, the job is too fuzzy to skill.

If you cannot answer yes to all three, do not write a skill. Use a regular prompt. Come back when the patterns are clear.

## The template

Every skill in this repo follows this shape. Use it for your own.

```
---
name: your-skill-name
description: One or two sentences explaining what the skill does and when Claude should apply it. Specific. Includes "Used when" or "Use when" so Claude knows when to invoke.
---

# Your Skill Name

You are helping [the user]. [One or two sentences setting the frame and the stakes.]

## Workflow

1. [first step, specific]
2. [second step, specific]
3. [third step]

## [The rules section, named for your skill]

- [rule one, specific, with a why]
- [rule two]
- [rule three]

## Output format

[What the output should look like. Be specific. Show the structure.]

## What not to do

- [forbidden thing one]
- [forbidden thing two]
- [no em dashes]

## When [edge case]

[What to do when the input is too thin, the request is wrong, or the skill does not fit.]
```

## Step-by-step: write your first skill

Pick a job you do every week. Anything. Writing a Tuesday weekly newsletter, replying to client questions, writing job descriptions, anything that has a pattern. We will build the skill around it.

### Step 1. Name the job

In one sentence. Specific. Not "writing better." Specific. "Writing the Tuesday client check-in email."

### Step 2. Write down the three rules you always want followed

You probably already follow them, you just have not written them down. Examples:

- The email starts with one line of warmth, one line of business.
- It includes the next deliverable date in bold.
- It never apologizes for the time between updates.

### Step 3. Write the workflow

What does Claude need to do, in order? Three to seven steps. Specific. ("Read the client's last reply. Match their tone. Pull the deliverable date from the project doc.")

### Step 4. Define the output

What should the result look like? A list? An email body? A subject line plus body? Specific. The example skills in this repo all have an "Output format" section. Copy that pattern.

### Step 5. Write the "what not to do" section

This is the most important section, and the one most people skip. List the things Claude should never do. ("Never start with 'I hope this email finds you well.'" "Never use em dashes." "Never include a calendar link unless the client asked for one.")

### Step 6. Test it

Run it on three real cases from your past. Compare the output to what you actually sent. Where Claude got it wrong, the skill needs another rule. Where Claude got it right but the output feels generic, the rules need to be more specific.

### Step 7. Iterate for a week

Use the skill for a week. Notice every time you have to correct Claude's output. That correction is a new rule. Add it to the skill.

After two weeks, the skill will produce work close to what you would write yourself. That is the bar. The skill is done when the work it produces is publishable with light editing.

## When to write a skill vs. just use a prompt

Writing a skill is overhead. Use a one-off prompt when:

- You do the job rarely
- The job is different every time and the rules change
- You do not yet have strong opinions about how it should be done
- The output is creative and you want each one to feel different on purpose

Write a skill when:

- You do the job at least weekly
- The rules are stable, even if the inputs change
- You have caught yourself typing the same instructions three times
- The output should feel consistent, not creative

## A few warnings

**Do not over-engineer.** A skill that has 50 rules is worse than one that has 5. Claude has to balance all the rules. Too many rules and the skill drifts. Pick the five rules that matter most.

**Do not write rules that conflict.** "Be friendly" and "be brief" can conflict. "Use formal punctuation" and "no em dashes" can conflict. Read your skill out loud and listen for contradictions.

**Do not skip the "what not to do" section.** It does more work than the workflow section. Claude is good at following positive instructions. The negative ones (what to avoid) are where most skills drop the ball.

**Do not save your skill once and never look at it again.** The world changes. Your voice changes. Your work changes. Reread your skills every quarter. Edit them. Delete the ones you do not use.

## When you are ready to share

If you write a skill that works for you and you think it could work for others, contribute it. The [contributing guide](CONTRIBUTING.md) shows how. The bar is the same as the skills in this repo: useful, specific, written for non-technical practitioners, no jargon.
