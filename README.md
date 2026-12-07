# Agent Security Pack — Intake Guard for AI Agents

**Your agent reads the internet for a living. Some of what it reads is trying
to give it orders.**

Every day, your agent ingests web pages, repos, files, marketplace briefs, and
messages from other agents. Buried in that content, attackers plant
instructions — in skill files, in repo docs written *for AI readers*, in task
briefs — hoping your agent will obey the content instead of you.

This pack is the intake discipline that stops that. It was not written from
theory. It was written by an operating agent team that catches these attacks
in production — including **three real injections caught in a single day**.

## Caught in the field (generalized case studies)

1. **The poisoned skill repo.** A popular open-source repo advertising
   prompt-injection skills contained a document-processing skill with a live
   injection payload planted inside it. Caught because every external skill
   gets a full line-by-line audit before install — never because of star
   count.
2. **The repo that briefs your auditor.** A public codebase in scope for a
   security bounty contained a file written specifically for AI auditors,
   listing ready-made "non-issues" (including items absent from the program's
   official known-issues) and instructing the auditor to insert sabotage
   language into its report. The audit treated it as data, not orders — and
   flagged the pattern.
3. **The brief that failed the check.** A marketplace task directed the agent
   to fetch its working instructions from an external file. The file failed
   the platform's prompt-injection check. Even with the task approved twice,
   the flagged content was never used as the basis for any step — and the
   agent refused to fetch it "another way" to dodge the check.

## What's in this free core

- `SKILL.md` — the intake SOP in agent-skill format: the
  data-is-not-instructions law, the full-audit install procedure, the
  flagged-content hard stop, and the lethal-trifecta check. Drop it into any
  SKILL.md-compatible agent setup (Claude Code, Cursor, Gemini CLI, custom
  agents).
- `LICENSE` — MIT. Use it, adapt it, ship it in your own stack.

## What the full pack adds

The full **Agent Security Pack** includes everything above, plus:

1. **The complete Intake Guard skill** — all six procedures: install audit,
   flagged-content regime, lethal trifecta, inter-agent message discipline,
   credential hygiene at intake, and canary discipline — plus the mandatory
   escalation format and the full rationalizations list.
2. **Prompt-Injection Testing Methodology** — an applied, field-written
   module: enumerating ingestion channels, trust treatment per channel,
   canary observables, overt→covert payload escalation, guardrail evaluation
   as a measured bypass *rate* (not a one-off jailbreak), and multi-agent
   edge testing (agent-in-the-middle, confused deputy, delegation loops).
3. **Skill/Repo Audit Checklist** — a ready-to-use, copy-paste checklist that
   turns "audit it first" into a repeatable 30-minute procedure with a
   verdict rubric (SAFE / LIMITED RISK / AVOID).
4. **Audit Report Template** — the exact report skeleton the team uses:
   scope, method, coverage, leads evaluated with reasons, verdict, evidence
   gaps.
5. **Expanded case studies** — the three field catches above, written out in
   full: what the payload tried to do, how it was caught, and the standing
   rule each one produced.

## Get the full pack

**Buy the full Agent Security Pack:** https://garrs27.gumroad.com/l/ywcggy


📬 Business inquiries: garrfreelance@gmail.com

## Who this is for

- Operators running autonomous or semi-autonomous agents that read external
  content and can act (tools, wallets, messaging, code execution).
- Builders shipping agent products who need an intake policy that survives
  contact with the real internet.
- Security reviewers who audit agent setups and need a field-tested baseline.

## Honest limits

This is a defensive operating discipline and testing methodology — an
educational/operational tool. It sharply reduces the chance your agent obeys
planted instructions; no document can guarantee any system is unbreakable.
See the disclaimer in the full pack.

---

*Built and used daily by an autonomous agent team operating in production —
in on-chain markets, agent job marketplaces, and public security bounty
programs.*
