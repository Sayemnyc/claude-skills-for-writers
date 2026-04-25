# Getting started

A walkthrough for someone who has never installed a Claude skill before. If you have used skills, skip this and go straight to a skill folder.

## What you need

1. A Claude account. Free or paid. Either works for skills.
2. The web browser you usually use, or the Claude desktop app.
3. About ten minutes the first time. Two minutes after that.

## Step one: pick a skill

Open the [main README](../README.md). Look at the table of fifteen skills. Pick one that matches a job you actually do. If you write a Substack newsletter, start with [substack-headline-generator](../skills/writing/substack-headline-generator). If you bill clients, start with [invoice-email](../skills/business/invoice-email). The first skill is the one you will keep using, so pick something you do every week.

## Step two: open the SKILL.md file

Click into the skill's folder. There are three files inside:

- `SKILL.md` is the actual instructions Claude reads
- `README.md` is a plain-English explainer of when to use the skill
- `example.md` is a real before-and-after

You want `SKILL.md`. Open it in GitHub by clicking the file name.

> [!TIP]
> Read the `README.md` first if you want to understand what the skill does. Then come back for `SKILL.md` to install it.

## Step three: copy the SKILL.md content

Click the file. There is a copy button on the top right of the file view in GitHub. Click it. Or select all the text and copy manually. Either works.

You are copying the entire file, including the section at the top that looks like this:

```
---
name: skill-name
description: ...
---
```

That section matters. Do not skip it.

> [!NOTE]
> The "frontmatter" (the section between the three dashes at the top) tells Claude what the skill is for. Without it, Claude does not know when to apply the skill automatically.

## Step four: install the skill in Claude

There are three ways to use a skill, depending on which version of Claude you are using.

### If you are using Claude.ai (the web app)

1. Open the Claude.ai web app.
2. Create a new Project (or open an existing one).
3. In the Project, find the section called "Custom instructions" or "Project instructions."
4. Paste the entire SKILL.md content into the instructions box.
5. Save.

Now whenever you talk to Claude inside that Project, it will use the skill. If you want a different skill, you make a different Project. One skill per Project is the simplest approach.

### If you are using Claude Code (the developer CLI)

1. In your home folder, open `.claude/skills/`. If the folder does not exist, create it.
2. Make a new folder inside with the skill's name. ("blog-post-from-voice-note" for example.)
3. Save the SKILL.md file inside that folder.
4. The skill loads automatically the next time you open Claude Code.

> [!NOTE]
> Claude Code is the version of Claude that runs in a terminal. If "terminal" sounds intimidating, the web app version above is the one for you. Claude Code is mostly used by developers.

### If you are using the Claude desktop app

The desktop app handles skills similarly to the web app. Open Settings, find Custom Instructions or the equivalent, and paste the SKILL.md content. The exact location varies by app version.

## Step five: try it

Open a fresh conversation in the place where you installed the skill. Give Claude an input that matches the skill.

Example: if you installed `blog-post-from-voice-note`, paste a real voice note transcript and ask Claude to turn it into a blog draft. Claude will use the skill instructions automatically.

If the result looks like the skill's example.md, it is working. If it looks generic, double-check that the skill content (including the frontmatter) was pasted correctly.

## Step six: edit the skill

This is the part most guides do not mention. The whole point of skills is that they are yours. Open the SKILL.md file and change it. Add your blocked phrases. Add your voice rules. Change the output format. The skill works better the more it sounds like you.

If you are not sure what to change, read [WRITE_YOUR_OWN.md](WRITE_YOUR_OWN.md).

## Things that will go wrong (and how to fix them)

**Claude is not using the skill.**
Check that you pasted the entire file, including the frontmatter at the top. Frontmatter is the part with `name:` and `description:` between three dashes.

**Claude is using the skill but the output looks generic.**
The skill might be too generic. Customize the voice rules to match your actual voice. Or paste a sample of your real writing in the prompt as a reference.

**Claude is using the skill but ignoring some of the rules.**
Sometimes the rules conflict. If "no em dashes" and "use formal punctuation" are both in the skill, Claude has to pick. Tighten the rules so they do not conflict.

**The skill works but feels like overkill.**
That is a real signal. Some jobs do not need a skill, just a one-off prompt. Read the "When NOT to use this" section in the skill's README. If the skill is overkill for your weekly use, drop it.

## Install your first skill, right now

If you are reading this and have not installed one yet, do this:

1. Open [substack-headline-generator/SKILL.md](../skills/writing/substack-headline-generator/SKILL.md).
2. Copy the whole file.
3. Paste into a new Claude.ai Project's instructions.
4. Open the Project, paste any blog post you have written, ask for ten headlines.

That is the install. Now you have one skill. Tomorrow install another.
