# Company context for AI questions

> This file is read by the `ai-ask` skill every time someone asks an AI-related question. Keep it accurate. When a rule changes, update this file — don't rely on people remembering.
>
> Be specific. "Use approved tools" is unhelpful; "Claude.ai Team plan and GitHub Copilot Business are approved; ChatGPT free tier is not" is useful.

## Approved AI tools and models

Claude on the Pro, Team, Max, and Enterprise plans is approved for Acme work. The Enterprise plan is the only Claude tier permitted for customer data; the other plans are fine for Tier 1 and Tier 2 use as defined below.

Cursor with Acme SSO is approved for engineering work across all Acme codebases, with the path-based exception noted in the gotchas section.

GitHub Copilot is approved for the Engineering function for code work.

NotebookLM is approved for research synthesis and document-grounded summarization.

Perplexity is approved for web research and citation lookup.

ChatGPT is conditionally approved on the Team and Enterprise plans only. The free tier and the Plus tier are never permitted for Acme data because Acme does not have a DPA covering them.

Gemini consumer products are approved for personal use on personal accounts only and must not touch Acme data.

Midjourney is approved for the Marketing function, and only after vendor-risk@acme has given written approval for the specific project.

## Forbidden or not-yet-approved AI tools

Any free-tier consumer LLM is forbidden for Acme data of any sensitivity. This includes free ChatGPT, free Gemini, the Claude.ai free plan, and free Perplexity.

Unapproved self-hosted models are forbidden, including models you might run on personal hardware, until IT and Legal have completed a review.

Any tool that does not have a DPA on file with Acme is forbidden for anything beyond Tier 1 public data.

Anything not on the approved list above is treated as not approved until vendor-risk@acme has reviewed it. Start that review through the access portal at access.acme/forms/ai-tools before piloting the tool with Acme data.

## Data handling rules

These four tiers determine which tools you may use for which data. When in doubt about which tier applies, ask in #ai-help or escalate to Maya P at legal-ai@acme.

### Tier 1: Public
Already-public material such as open-source code, published marketing copy, public documentation, and content sourced from the open web. Any approved tool may be used.

### Tier 2: Internal
Internal documents, non-customer source code, roadmaps, internal Slack threads, and product plans that have not been announced externally. Only approved enterprise tools with a DPA on file may be used. In practice this means Claude on the Team or Enterprise plan, Cursor with Acme SSO, GitHub Copilot, NotebookLM in the Acme workspace, and ChatGPT on the Team or Enterprise plan.

### Tier 3: Customer data
Customer PII, customer-uploaded content, support tickets containing identifiable information, and source code that touches customer records. Only Claude Enterprise or Cursor with Acme SSO may be used, because Acme has DPAs in place with both vendors for this category. No other AI tool, including otherwise-approved tools, may receive Tier 3 data without explicit written approval from Maya P.

### Tier 4: Regulated data
Financial records, data covered by HIPAA or equivalent health data regimes, and any data subject to GDPR or CCPA right-of-erasure or data-residency requirements. Escalate to Maya P at legal-ai@acme before any AI use. The default assumption is that no AI tool is approved for Tier 4 data until Legal signs off in writing for the specific use case.

## Approved use cases by function

The examples below are illustrative, not exhaustive. The data-tier rules above always take precedence over the use cases here.

### Engineering
Common approved uses include code generation for new features and prototypes, code review on pending pull requests, large-scale refactoring, and writing unit and integration tests. Cursor and GitHub Copilot are the everyday tools; Claude is the better fit for harder design and review conversations.

### Product
Approved uses include drafting PRDs and one-pagers from rough notes, synthesizing user research interviews into themes, and competitor analysis from public sources. NotebookLM is well suited for the research synthesis case because it grounds output in the documents you upload.

### Design
Approved uses include early visual ideation, moodboards generated through Midjourney once vendor-risk@acme has approved the project, and producing UI copy variants for testing. Final assets always go through human review and the standard design crit before shipping.

### Marketing
Approved uses include drafting long-form copy, generating multiple social media drafts to choose from, and writing scripts for short-form video. Every output must pass human review before being published externally, including a fact-check pass on any claims about Acme metrics or customers.

### Sales
Approved uses include drafting outbound and follow-up emails, summarizing call recordings only when the customer has consented to recording, and rewriting CRM notes for clarity. Do not paste raw call transcripts containing customer-identifiable detail into any tool that is not approved for Tier 3.

### Support
Approved uses include suggesting macro responses, drafting initial ticket triage and routing, and writing first drafts of knowledge base articles from resolved tickets. Customer-identifiable detail in tickets is Tier 3 data, so use Claude Enterprise or Cursor only.

## Licensing and IP

AI-generated code may be committed to Acme repositories. Flag in the pull request description that the change was AI-assisted so reviewers can calibrate their review.

Avoid models with non-commercial licenses. The Llama community license is acceptable at Acme's current company size and revenue. Research-only or evaluation-only weights are not acceptable for production use.

Do not upload third-party code under unknown or restrictive licenses as context for code generation tools. In particular, GPL or AGPL source code should not be pasted into prompts whose output will be incorporated into closed-source Acme products.

## Approval and escalation paths

**New AI tool request:** submit the access form at access.acme/forms/ai-tools. The vendor-risk@acme team triages within five business days.

**Security review:** vendor-risk@acme owns security review for new AI tools. Typical turnaround is one to two weeks depending on vendor responsiveness.

**Legal questions (licensing, IP, contracts):** Maya P at legal-ai@acme.

**Procurement and budget for AI tools:** loop in your manager and Finance through the standard procurement form linked from the access portal.

**Incident (data leak, prompt injection, suspected misuse):** post in #ai-help and email support-it@acme. For confirmed data exposure, also page Maya P directly so Legal can engage immediately.

**AI Champions for informal questions:** Sarah K in Product and Jordan L in Engineering hold weekly office hours and are happy to be DMed in Slack for quick questions.

## Preferred providers and defaults

**Default LLM provider:** Anthropic Claude on the Acme Enterprise plan. Use it unless there is a specific reason a different model is better for the task at hand.

**Default coding assistant:** Cursor with Acme SSO. GitHub Copilot is the fallback in environments where Cursor is not yet rolled out.

**Self-hosted or on-prem option:** none currently in production. The platform team is evaluating a hosted open-weights deployment; progress is tracked in #ai-discussion.

## Sharing rules

Internal AI conversation lives in three Slack channels. Use #ai-discussion for general chat about models, papers, and experiments. Use #ai-tools-feedback for product feedback on the tools themselves. Use #ai-help for help requests and incident escalation. Treat all three as Tier 2 internal content.

For external sharing about AI work at Acme, including LinkedIn posts and external blog posts, get your manager's review before publishing. Do not name specific customers. Do not include internal metrics such as revenue, conversion, retention, or headcount targets. Do not reveal product features or roadmap items that have not been publicly announced.

Conference talks that mention AI use at Acme require approval from a VP or above, both for the submission and again before delivery. Loop in your VP early because review cycles can run several weeks.

Open-source contributions made on Acme time are allowed for permissively-licensed projects such as MIT, Apache 2.0, and BSD. Check with Maya P at legal-ai@acme before contributing to copyleft projects (GPL, AGPL), or to any project where the contribution might overlap with Acme-proprietary code or patterns.

## Acme-specific gotchas

The things that surprise new joiners. Read this section even if you skim the rest.

An internal Confluence MCP exists and is wired into the standard Claude and Cursor setups. Use it to pull Confluence content directly rather than copying URLs or full page bodies into prompts. It respects Acme SSO permissions, so it will only surface pages you already have access to.

Acme SSO breaks magic-link login on a handful of tools, with Perplexity Pro and the standalone Claude desktop app on first launch being the recurring culprits. The reliable workaround is the email and password fallback, using the password reset flow if needed. Report any new breakages in #ai-tools-feedback so the list can be updated.

Cursor autocomplete is intentionally disabled on any file path matching `**/customer-data/**`. This is a known limitation of the current ruleset, not a bug. For those files, switch to Claude Enterprise in chat mode, or work against a sanitized fixture and port the change in by hand.

Claude Projects with uploaded files do not auto-delete their files when you delete the chat. The chat is removed; the files remain in the Project. Clean up Project files separately, or empty the Project when you are finished, especially for any work that involved Tier 2 or Tier 3 content.

The preferred external model for benchmark comparisons against Claude is GPT-4o, accessed through the Acme ChatGPT Team workspace. The DPA is in place for that workspace only. Do not run benchmarks through free ChatGPT or a personal ChatGPT account, even with synthetic data, because the results will not be reproducible by anyone else and may be flagged in audit.

## Open questions / not yet decided

Whether agentic browser tools, including computer-use products that drive a real browser session, are approved for any Acme workflow. Treat as not approved until vendor-risk@acme posts a position update in #ai-discussion.

Whether AI-generated voice cloning is permitted for internal training videos. Currently handled case by case through Maya P.

Whether on-device models such as Apple Intelligence and Copilot+ PC features count as approved tools when they operate purely locally on Acme-issued hardware. IT is drafting guidance and will post in #ai-discussion when ready.
