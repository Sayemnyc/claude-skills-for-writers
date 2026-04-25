# What is a skill?

A skill is a way to teach Claude how you want a specific job done.

Without a skill, every time you ask Claude to do something, you start from scratch. You explain the job, set the rules, paste the example. Then you do it all again the next time, sometimes the next hour.

With a skill, you save the explanation once. Claude uses it whenever the work matches. You do not have to remind it. You do not have to re-explain.

## A real example

Say you write a Substack newsletter and you always want headlines in sentence case, no colons, ten options at a time, with one line of analysis after each. Without a skill, you type those rules in every prompt. With a skill, you save those rules once. From then on, when you ask Claude for headlines, it just knows.

The fifteen skills in this repo are exactly that, fifteen jobs I do every week. Saved once. Reused many times.

## A few more examples

**Without a skill.** "Hey Claude, can you turn this voice note into a blog draft? Keep my voice, do not over-edit, no em dashes, no buzzwords, end with one editor's note line, not three. Voice note is below..."

**With a skill.** "Turn this voice note into a draft." Claude already knows the rest because the skill is loaded.

**Without a skill.** "Write me five LinkedIn posts about this idea. First post should be a personal story, second contrarian, third tactical. Stagger them across the week. Keep them under 250 words each. Do not start every post with 'last week.'"

**With a skill.** "Write me a LinkedIn post pack on this idea." The skill carries all the structure.

**Without a skill.** "Help me run a weekly review. Ask me what worked, what did not work, where my time went, what I said yes to that I should have said no to, what I am avoiding, what I learned. Then give me three things to do next week. Do not let me skip the hard questions."

**With a skill.** "Run my weekly review." The skill walks you through.

## Three things that are true about skills

1. **They are just text.** A skill is a markdown file. No code, no install ceremony. You can read every word.
2. **They are yours to edit.** The fifteen skills here are starting points. The whole reason they work for me is that I shaped them around how I actually write. You should do the same.
3. **They are not magic.** A skill is good prompting saved once. The same things that make a good prompt make a good skill. Specific rules, specific examples, specific outputs.

## Read more

- The official Claude documentation on skills: [docs.claude.com/en/docs/claude-code/skills](https://docs.claude.com/en/docs/claude-code/skills)
- How to write your own: [WRITE_YOUR_OWN.md](WRITE_YOUR_OWN.md)
- How to install one of these: [GETTING_STARTED.md](GETTING_STARTED.md)
