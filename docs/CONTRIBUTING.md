# Contributing

I welcome contributions, but the bar is specific. This is not a "more is better" repo. This is a small, opinionated set of skills that work for non-technical writers. New skills have to clear the same bar.

## What I am looking for

- Skills that solve a real, recurring problem for writers, creators, or small business owners
- Skills written in plain English, not developer jargon
- Skills with a clear "When to use" and "When NOT to use" section
- Skills with a real before-and-after example, not a hypothetical
- Skills that respect the style rules (no em dashes, sentence case, no buzzwords)

## What I am not looking for

- Skills aimed at engineers (code generation, framework-specific helpers, infra tools)
- Skills that depend on specific paid tools or external integrations
- Skills that are essentially a long prompt without rules
- Skills that overlap heavily with existing ones in the repo (one good rewrite skill is enough)
- Skills that require five examples to make sense

## How to submit

1. Fork the repo.
2. Add your skill in the appropriate category folder under `skills/`. If your skill does not fit an existing category, propose a new category in the PR description.
3. Use the standard skill structure: a folder containing `SKILL.md`, `README.md`, and `example.md`.
4. Add your skill to the table in the main [README.md](../README.md).
5. Open a pull request with the template below.

## Pull request template

```
## What this skill does

One or two sentences.

## Why I built it

What problem this solves for you. Real story preferred over abstract pitch.

## Who it is for

The kind of person who would use this. Be specific.

## How I tested it

What real inputs you ran it on. What worked. What is still rough.

## Where it fits in the repo

Which category folder. If a new category, why.
```

## Quality bar

Before you submit, run this checklist on your skill:

- [ ] The SKILL.md frontmatter has both `name` and `description`
- [ ] The description includes "Use when" or "Used when" so Claude knows when to apply
- [ ] The skill has a workflow section with numbered steps
- [ ] The skill has rules and a "what not to do" section
- [ ] The skill has an output format
- [ ] The skill has a "when in doubt" or edge case section
- [ ] No em dashes anywhere in the skill
- [ ] No "leverage," "unlock," "synergy," or other buzzwords
- [ ] The README has "When to use" and "When NOT to use" sections
- [ ] The example.md has a real before-and-after, not a hypothetical
- [ ] A non-technical user can read the README and understand the skill in two minutes

If a checkbox is unchecked, the PR is not ready. That is okay. Polish and resubmit.

## Style rules

- No em dashes.
- Sentence case for headings (not Title Case).
- No emojis in skill content unless the skill is specifically about emojis.
- Plain English only. No jargon.
- Active voice.
- Short sentences when possible.
- Specific over general.

## Code of conduct

Be kind in PR reviews. Be specific in feedback. If a skill is not ready, say so directly without being mean. The goal is a small repo of high-quality skills, not a contest.

## Questions

If you are not sure whether your skill belongs here, open an issue first with the title "Skill proposal: [name]" and a paragraph describing what it does. I will reply within a week.
