# ai-ask

A Claude skill that refracts any AI-related question through your company's specific rules before giving a general technical answer. Think of it as a **prism**: a teammate asks "can I use ChatGPT for X?" or "how do I install Cursor?", and the same skill produces both *what your company allows here* and *how to do the thing well*, in a single short response.

## What you get

Every answer the skill produces has the same three sections, in the same order:

1. **Company context** — the specific rule from your policy that applies to this question, in one or two sentences.
2. **Steps** — a numbered checklist of actions. One action per line, no preamble.
3. **Reference docs** — a link to the canonical vendor documentation for the tool or topic.

The skill reads `company-context.md` on every invocation, so updating that one file updates every answer the skill gives from that point forward. The expensive part of running a skill like this on a team is keeping the policy current; the skill's design pushes you toward editing one well-known file rather than chasing rules across a wiki.

## Heads up: the example is fictional

`company-context.md` in this repo is built around a made-up company called **Acme**. Every name, email address, URL, and Slack channel in it is invented:

- "Acme" is a fictional 300-person B2B SaaS.
- "Sarah K", "Jordan L", and "Maya P" are not real people.
- `legal-ai@acme`, `support-it@acme`, and `vendor-risk@acme` are not real email addresses.
- `access.acme/forms/ai-tools` is not a real URL.
- `#ai-help`, `#ai-discussion`, and `#ai-tools-feedback` are not real Slack channels.

The tool names (Claude, Cursor, ChatGPT, GitHub Copilot, Midjourney, NotebookLM, Perplexity) are real, but the specific policy positions Acme takes on them are illustrative, not a recommendation. **Fork this repo and replace `company-context.md` with your own rules before you install the skill on anyone's account.** A skill running someone else's policy is worse than no skill at all.

## What's in the repo

```
ai-ask/
├── SKILL.md            # the skill's instructions: triggers, answer format, behavior
├── company-context.md  # your company's AI policy (currently filled with Acme placeholders)
└── README.md           # this file
```

`SKILL.md` is the part you probably don't need to change. It encodes the answer pattern (three sections, max one or two sentences for context, numbered steps, official docs link) and the triggering description Claude uses to decide whether to consult the skill. The interesting work is in `company-context.md`.

## Build the `.skill` archive

The two files need to be zipped together with `SKILL.md` at the **root** of the archive (not inside a subfolder). From the repo root:

```bash
zip ai-ask.skill SKILL.md company-context.md
```

That produces `ai-ask.skill` you can upload through the Claude app.

## Install

### Personal install (just you)

In the Claude desktop app or claude.ai:

1. Open **Settings → Customize → Skills**
2. Click the **+** button, then **Upload skill**
3. Pick the `ai-ask.skill` you just built
4. The skill activates the next time you ask anything AI-related

### Org-wide

There's no one official answer here; pick whichever fits how your team already distributes internal tooling:

- **Share the `.skill` file** through your usual channels (Slack pin, intranet, internal package registry). Anyone who downloads it installs it through the same Settings → Customize → Skills flow above.
- **Fork this repo to your internal GitHub**, edit `company-context.md` with your real policy, and publish `ai-ask.skill` as a release asset on your fork. Tell the team to install from the latest release. This is the cleanest pattern if your policy will change over time, because the release version doubles as a policy version.
- **Bundle into a Claude Code plugin** if your team already distributes plugins. Drop these files into your plugin's `skills/ai-ask/` directory and re-publish the plugin; anyone who installs the plugin gets the skill automatically.

## Customizing for your company

Two places you'll touch:

`company-context.md` is the main one. Delete the Acme content and replace it with your own. The section structure (Approved tools, Forbidden tools, Data tiers, Approval paths, Sharing rules, Gotchas, Open questions) isn't load-bearing — `SKILL.md` doesn't hardcode the section names — but the structure makes the file fast to scan for both humans and the model. Keep what's useful, rename what isn't.

`SKILL.md` you'll probably leave alone, but two things are worth knowing if you do edit it:

- The `description:` field in the frontmatter is the primary mechanism that determines when Claude consults the skill. If your team uses phrasings the current description doesn't cover (e.g. "is X SOC2-compliant?", "can we ship a model with Y license?"), add them to the description.
- The three-section output format is enforced in the body. If you want a different shape (e.g. a "Risks" section, or a "Who else to ask" section), edit there.

## How triggering works

Claude reads each skill's `description:` field and decides whether to consult the body based on what the user asked. This skill's description casts a wide net deliberately, because most people on a team don't realize their AI question has a company-specific answer until they ask. If you find it firing too often or not often enough on your team, tighten or loosen the description. There's a tradeoff: a narrow description misses questions that should have hit policy; a broad description fires on questions that don't really need it.

## License

MIT. Fork freely. Please replace the Acme content before publishing your version anywhere your teammates might mistake it for real policy.
