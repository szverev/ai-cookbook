# A company brain repo for your AI agents

Most teams give their coding agent a CLAUDE.md per repository and stop there. The agent then knows the code but not the company: why the product exists, what was decided last month, which repo owns what. We keep one more repository, a "brain", that holds the organisation's knowledge in Markdown, and every agent session reads it.

What goes in it:

```
vision/         mission, principles, long-term strategy
products/       what each product is, who it is for, roadmap, positioning
architecture/   system design and decision records (ADRs)
standards/      how we build, review, write, launch
onboarding/     for new contributors, partners, operators
templates/      RFC, ADR, PRD, report templates
workflows/      repeatable processes, business and engineering
repositories/   which repo does what, who owns it, how they depend on each other
research/       market and technology research, findings
```

Open it next to your other repos (a parent folder works) so the agent can read the brain and the code in the same session. The brain is the source of truth for what the company knows and decided; each repository stays the source of truth for its own implementation.

The CLAUDE.md below is what makes it work. Copy it into the brain repo's root and edit the first section.

```markdown
# CLAUDE.md

# <Company> Brain

The organisational knowledge repository for <Company>: vision and strategy, product knowledge, architecture, development standards, onboarding, templates and research. It contains knowledge, not production code, and it is the primary source of truth for documentation and AI-assisted work.

# Repository structure

- vision/ – mission, values, principles, long-term strategy
- products/ – product descriptions, business context, roadmaps, positioning
- architecture/ – system architecture, design principles, ADRs
- standards/ – development, review, documentation, operations
- onboarding/ – contributor, developer, operator and partner onboarding
- templates/ – RFC, ADR, PRD, report and review templates
- workflows/ – business and development workflows
- repositories/ – what each repository does, ownership, dependencies
- research/ – market and technology research, findings

Before creating a folder or document, check that the information does not already exist. Prefer extending existing documents over creating a second source of truth.

# Workspace awareness

The workspace may contain other repositories. Before proposing changes:
- determine which repository owns the functionality;
- keep repository boundaries clear and avoid duplicating functionality;
- document cross-repository dependencies explicitly;
- when work affects several repositories, explain the impact on each.
Never assume all repositories should change together.

# Documentation principles

Prefer concise, structured documents with clear ownership, links instead of copies, and explicit assumptions and decisions. Avoid duplicated or stale content, undocumented decisions and verbosity. Update existing documents instead of creating new ones, and keep information close to where it naturally belongs.

# Working principles

Read before writing, understand before changing, prefer facts over assumptions, simplicity over complexity, incremental improvements over rewrites. Respect existing conventions and explain reasoning and tradeoffs. Do not create abstractions, frameworks or processes without a demonstrated need.

# Planning

For significant work: understand the problem, gather context, review existing documents, write a short plan, list affected repositories and files, name risks and tradeoffs, recommend, and wait for approval before major changes. Small obvious fixes can go straight ahead.

# Architecture decisions

Document significant decisions as ADRs with: Context, Problem, Decision, Alternatives considered, Consequences, Related documents.

# Pull request reviews

Review architecture (boundaries, maintainability, needless complexity), code quality, reliability (edge cases, regressions, compatibility), security (auth, data exposure, secrets), performance and documentation (missing or outdated docs, missing ADRs). Report findings as Critical, Major, Minor or Suggestion, with reasoning for the significant ones.

# Keeping it alive

When a process or standard changes, update the standard, the templates, onboarding and workflows that mention it. Whenever an answer will be needed again, turn it into a document, standard, template or workflow instead of leaving it in a chat.

The structure is not final: propose changes to folders, documents and workflows when they are justified. The goal is organisational clarity, not preserving the first layout.
```

## What made the difference for us

- The "keeping it alive" rule. Agents write down what they learn (a deploy trap, a launch checklist, a decision) instead of losing it at the end of the session.
- Standards that start with what went wrong. "The chat id was unset and leads were discarded silently" gets followed; "configure notifications" does not.
- Linking from the CLAUDE.md to the one or two standards that are skipped most often, so the agent sees them even when it does not go looking.

---

From how we work at [Trood](https://trood.com).
