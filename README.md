<p align="center">
  <img src="assets/banner.svg" alt="claude skills for writers" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-1B1B1B?style=for-the-badge" alt="license"/>
  <img src="https://img.shields.io/badge/skills-15-C25A1F?style=for-the-badge" alt="15 skills"/>
  <img src="https://img.shields.io/badge/made_for-non--technical_users-5A4A3A?style=for-the-badge" alt="made for non-technical users"/>
</p>

A small collection of Claude skills written by a non-technical practitioner for other non-technical practitioners. Every skill in this repo got built because I needed it. Writing Substack posts, posting on TikTok, sending cold DMs, billing clients, planning the week. These are tools pulled from actual weekly use, not theoretical examples.

## Who this is for

- Writers who use Claude to draft, edit, and ship faster
- Creators posting on Substack, LinkedIn, TikTok, or Twitter
- Small business owners writing proposals, invoices, and client emails
- Career-changers building a second act
- Anyone who uses Claude daily for non-code work and wants better results

## Who this is NOT for

- Engineers looking for code-generation skills. This is not that repo.
- Anyone who wants framework integrations, tool calls, or MCP wiring. Different repo.
- People looking for a comprehensive skills library. This is a focused, opinionated set.

## What is a Claude skill?

A skill is a small instruction file that teaches Claude how you want a specific job done. Instead of typing the same long prompt every time, you save the instructions once and Claude uses them whenever the work matches. [Read more in the official docs](https://docs.claude.com/en/docs/claude-code/skills).

## The fifteen skills

| Skill | Category | What it does |
| --- | --- | --- |
| [blog-post-from-voice-note](skills/writing/blog-post-from-voice-note) | writing | Turn a rambling voice note into a clean blog draft |
| [substack-headline-generator](skills/writing/substack-headline-generator) | writing | Generate ten Substack headlines that earn the click |
| [rewrite-for-voice](skills/writing/rewrite-for-voice) | writing | Rewrite a passage to sound like you, not a content marketer |
| [shorten-without-losing-punch](skills/writing/shorten-without-losing-punch) | writing | Cut length in half without killing the line that lands |
| [linkedin-post-pack](skills/social/linkedin-post-pack) | social | Generate a week of LinkedIn posts from one idea |
| [tiktok-hook-writer](skills/social/tiktok-hook-writer) | social | Write three-second hooks that stop the scroll |
| [thread-from-article](skills/social/thread-from-article) | social | Turn a blog post into a Twitter or LinkedIn thread |
| [repurpose-long-to-short](skills/social/repurpose-long-to-short) | social | Break long-form content into short-form variants |
| [cold-dm-writer](skills/outreach/cold-dm-writer) | outreach | Write a cold DM that does not feel like a cold DM |
| [coffee-chat-request](skills/outreach/coffee-chat-request) | outreach | Ask for a 15-minute call without being annoying |
| [follow-up-that-doesnt-annoy](skills/outreach/follow-up-that-doesnt-annoy) | outreach | Nudge someone who went silent without burning the relationship |
| [client-proposal-draft](skills/business/client-proposal-draft) | business | Draft a proposal that closes, not one that confuses |
| [invoice-email](skills/business/invoice-email) | business | Send an invoice email that gets paid faster |
| [polite-price-increase](skills/business/polite-price-increase) | business | Tell a client your rate is going up without losing them |
| [weekly-review-helper](skills/personal/weekly-review-helper) | personal | Run a Friday review that actually changes next week |

## How to install a skill

You do not need to be a developer to use these. Three steps.

1. **Pick a skill from the table above** and click into its folder.
2. **Open the file called `SKILL.md`** and copy everything inside it.
3. **Paste it into Claude as a saved instruction.** In Claude Code, drop the folder into your `.claude/skills/` directory. In Claude.ai, paste the contents into a Project's custom instructions, or save it as a custom skill if you have access. The skill activates whenever the work matches what it describes.

Full step-by-step walkthrough for first-timers in [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md).

## Write your own

These skills are starting points. The whole reason they work for me is that I shaped them around how I actually write. You should do the same. Read [docs/WRITE_YOUR_OWN.md](docs/WRITE_YOUR_OWN.md) for a template and the three questions to ask before writing one.

## Why I built this

I am not a developer. I spent fifteen years running restaurant operations in New York. When I started writing publicly and building [mysecondact.io](https://mysecondact.io), Claude became part of the daily kit. The problem was every prompt was a fresh start. Same context, same voice rules, same constraints, typed in again from scratch. Skills fixed that for me. I am putting them here in case they fix it for someone else.

> [!NOTE]
> I built these skills because I needed them. I am not a developer. If they help you, star the repo so others find it.

## See also

- [examples/real-outputs.md](examples/real-outputs.md) — three real before-and-after examples
- [docs/WHAT_ARE_SKILLS.md](docs/WHAT_ARE_SKILLS.md) — plain-English explainer
- [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) — how to submit your own

---

<table>
  <tr>
    <td width="120" valign="top">
      <img src="https://github.com/sayemnyc.png" width="100" alt="Sayem Islam" style="border-radius:50%;"/>
    </td>
    <td valign="top">
      <strong>Sayem Islam</strong><br/>
      Builder in New York. Fifteen years in restaurant operations, now writing and building AI tools. Non-technical by training, practitioner by necessity.<br/><br/>
      <a href="https://github.com/sayemnyc">github</a> · <a href="https://mysecondact.io">mysecondact.io</a>
    </td>
  </tr>
</table>

### Related repos

- [claude-skills-toolkit](https://github.com/sayemnyc/claude-skills-toolkit)
- [prompt-engineering-patterns](https://github.com/sayemnyc/prompt-engineering-patterns)
- [cold-outreach-prompts](https://github.com/sayemnyc/cold-outreach-prompts)
- [eval-rubrics](https://github.com/sayemnyc/eval-rubrics)
