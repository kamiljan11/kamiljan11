<p align="center">
  <img src="assets/banner.svg" width="720"
       alt="Kamil Jan - AI Automation &amp; Implementation Engineer, Builder &amp; Operator">
</p>

AI automation and implementation engineer in Reykjavík. I build AI systems around a real business
process and train the people who will run them. AI coding agents write most of the code; I own the
spec, the architecture, the review, the deployment and the support.

**Start here:** [case studies](https://kamiljan.com/case-studies) · [CV](https://kamiljan.com/cv) · hello@kamiljan.com

## Open code you can read

| Repo | What it is |
|:--|:--|
| [coding-higher-mind](https://github.com/kamiljan11/coding-higher-mind) | Quality gates and reviewer agents that block a bad change from an AI coding agent before it ships. |
| [claude-autoshutdown](https://github.com/kamiljan11/claude-autoshutdown) | Shuts Windows or Linux down only after every Claude Code session has really finished. |
| [waiting-for-you](https://github.com/kamiljan11/waiting-for-you) | A side panel with every question Claude Code is waiting for you to answer. |
| [articles-redactor](https://github.com/kamiljan11/articles-redactor) | Fact-checked how-to articles with Claude Code. A human publishes. |
| [comfy-container](https://github.com/kamiljan11/comfy-container) | This portfolio: kamiljan.com. |

## Write-ups of closed-source systems

| Write-up | What it is |
|:--|:--|
| [mas-group](https://github.com/kamiljan11/mas-group) | B2B operations platform: price calculators, 13-stage quote-to-order pipeline, commissions. |
| [flyt-marketplace](https://github.com/kamiljan11/flyt-marketplace) | Freight exchange and group-import marketplace. |
| [reykjawwwik-platform](https://github.com/kamiljan11/reykjawwwik-platform) | Web-agency platform: pricing for 10 markets, lead-to-contract CRM, PDF contracts. |

## Stack

TypeScript throughout. React with Vite, or Next.js App Router where the page needs server
rendering. Postgres on Supabase, with Row Level Security as the authorisation boundary instead
of checks in the client, and Edge Functions for server logic. Hosted on Vercel and Lovable.
Vitest for unit tests, Playwright for end-to-end smoke. Python for the tooling around the
repos: CI checks, releases, secret injection, migration linting.

## How I work

**The gates are deterministic and run in two places.** Before a commit lands: ESLint or oxlint,
`tsc -b` (not `--noEmit`, which exits zero without checking anything under project
references), the unit tests, a gitleaks secret scan, and a SQL linter that fails a migration
adding a table without RLS or a `SECURITY DEFINER` function without a pinned `search_path`. The
same checks run again in GitHub Actions on every push and pull request, so a green local run
means the same thing as a green badge.

**Review is scored from the diff, not from how I feel about the change.** A docs edit and a
change to auth, RLS, payments or a migration are not the same risk, so the tier is computed from
the files touched. Above a threshold the diff goes to reviewer agents with fresh context and
read-only access, one per concern: correctness, security, data, operations, UX, product. Every
finding has to carry a command that reproduces it. A separate verifier re-runs that command and
drops the findings that do not reproduce. That step is most of the difference between a review
and a list of opinions.

**The gates have their own test suite.** A golden set of cases each gate must catch, plus cases
it must not trip on, run before I change anything about a gate. Otherwise there is no way to
tell that an edit made one of them blinder.

Conventional Commits, enforced by a commit-msg hook. Architecture decisions written down as ADRs
with the rejected alternative recorded. Secrets live in a self-hosted vault and are injected at
run time; none of them are pasted into a file, a config or a chat.

## What I am not

I use foundation models through their APIs. I do not train or fine-tune them. My reliability
record is SME scale, not hyperscale. If you need someone hand-writing production code as a peer
inside an existing senior engineering team, that is not the job I do well.

## Open to

AI engineer, full-stack developer, AI automation and implementation engineer, AI solutions engineer. Reykjavík, remote-first, open to relocating for the right role.

[kamiljan.com](https://kamiljan.com) · hello@kamiljan.com · [LinkedIn](https://linkedin.com/in/kamiljan11)
