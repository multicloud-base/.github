# Multi-Cloud KB

**A verified, LLM-maintained knowledge base for multi-cloud engineering.**

multicloud-base collects what we learn while building and operating multi-cloud software: how cloud service providers (CSPs) really differ, where their limits are, why things fail, and what to choose under which conditions. LLMs write it as a by-product of real work, people review it, and LLMs read it back when designing, developing, and consulting.

## Why

- Hard-won findings from driver work, tests, and incident fixes usually end up buried in chat logs and PR threads.
- CSP documentation is spread across providers, changes often, and rarely tells you how one CSP compares with another.
- An LLM that answers from memory cannot tell a tested fact from a guess.

Multi-Cloud KB keeps those findings in one place, with their evidence attached.

## How it works

```mermaid
flowchart LR
    A["Work sessions<br/>Claude Code · Copilot · other LLMs<br/>analysis files"] -->|kb-capture| B["inbox/<br/>raw notes"]
    B -->|kb-compile<br/>human review| C["Multi-Cloud KB<br/>csp · services · operations<br/>experiences · decisions<br/>insights · spider"]
    B -.->|source-code fixes| D["backlog/<br/>tracked until fixed<br/>in the source repo"]
    C -->|kb-ask| E["Design · development<br/>consulting"]
    C -.->|kb-lint| C
```

| Stage | What happens |
|---|---|
| Capture | `/kb-capture` distills reusable knowledge from an LLM session, a file, or past session logs into short notes. Conclusions and how they were verified, never whole conversations. |
| Compile | `/kb-compile` merges notes into topic pages. Duplicates are merged, conflicts are recorded side by side instead of overwritten, and bugs that need a code change go to a separate backlog. |
| Use | `/kb-ask` answers from the KB with page links, evidence level, and check date, and says "not in KB" instead of guessing. |
| Check | `/kb-lint` flags stale pages, broken links, unresolved conflicts, and documentation drift. |

## Every claim carries its evidence

| Level | Meaning |
|---|---|
| `official-doc` | Confirmed in CSP official documentation (URL and access date) |
| `tested` | Confirmed by an actual API call, deployment, or driver test (when and how) |
| `llm-inferred` | LLM reasoning, not yet verified |

Only `official-doc` and `tested` knowledge can become a selection guide in `decisions/`. Pages record when they were last verified; general pages are re-checked after 180 days and pricing after 30 days.

## What is inside

| Area | Content |
|---|---|
| `csp/` | Per-CSP profiles and quirks (AWS, Azure, GCP, Alibaba, Tencent, IBM, OpenStack, NCP, NHN, KT, ...) |
| `services/` | Cross-CSP comparison per service area: VPC/subnet, security group, VM, disk, image, NLB, Kubernetes, RDBMS, object and file storage, DNS, pricing, quota, ... |
| `operations/` | Errors, incidents, fixes, and runbooks |
| `experiences/` | Deployment and test records |
| `decisions/` | "Given these conditions, choose X" guides |
| `insights/` | Cross-cutting analysis, service ideas, consulting playbooks |
| `spider/` | Implementation knowledge for [CB-Spider](https://github.com/cloud-barista/cb-spider), tied to source commits |
| `backlog/` | Source-code fix candidates found while building the KB |

## Principles

- **Security first.** No credentials, account IDs, internal hosts, or confidential material, ever. Placeholders instead.
- **Evidence over confidence.** Unverified content is labeled, never promoted.
- **Disagreement is data.** When sources conflict, both versions stay on the page until resolved.
- **People stay in the loop.** Commands never commit or push; every change is reviewed as a diff.
- **Plain files.** Markdown in git, readable in Obsidian or any editor, synced across devices.

## Repositories

| Repository | Visibility | Description |
|---|---|---|
| `multicloud-base` | Private | The knowledge base, its schema (`CLAUDE.md`), plan, and `kb-*` commands |
