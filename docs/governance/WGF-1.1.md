# WEAVE Governance Framework — WGF-1.1

**Status:** Founder-approved operating protocol (approval recorded in Decision Register; merge into `main` pending Founder authorization)

**Version:** 1.1

**Compiled:** 2026-12-06 (Asia/Bangkok)

**Maintainer:** KAIROS / Program Orchestrator

**Final decision authority:** Founder (human)

**Classification:** Operational governance; does not override WEAVE architecture canon, grant rules, applicable law, or technical security reviews.

## 1. Purpose and hierarchy

WGF-1.1 sets the rules for how human and AI team members hand off work on the WEAVE project. It keeps our execution traceable and easy to audit without bogging down low-risk tasks in unnecessary red tape.

Order of authority (highest to lowest):
1. Founder-approved decisions recorded with date, scope, and source.
2. Approved WEAVE architecture baseline and locked constraints.
3. WGF-1.1 operating protocol and approved Work Orders.
4. Working drafts, research notes, AI suggestions, and unverified external references.

Critical distinctions:
- The WEAVE v1.1 Master Reference Blueprint is our latest Founder-supplied design, but listing a feature in it does not mean the feature is built or verified.
- The proposed Fellowship scope (WV-SCOPE-001) remains a draft proposal until explicitly approved.
- No municipality, community, or cooperative counts as a confirmed partner based solely on outreach lists or confidence estimates.

## 2. Team roles

| Actor | Core Responsibility | Hard Boundaries (Requires separate Founder directive) |
| --- | --- | --- |
| FOUNDER | Sets vision, defines scope, approves deliverables, and speaks for the project externally | Accountable for final accuracy and authorizations. |
| KAIROS (ChatGPT) | Advises on strategy, orchestrates workflows, drafts Work Orders, integrates outputs, and logs proposed decisions | Cannot self-approve work or present draft decisions as final. |
| RESEARCH_LEAD (Gemini Enterprise) | Finds and verifies sources, maintains the evidence register, researches grants, and plans user research | Cannot contact partners, claim partnerships, submit LOIs, or alter scope. |
| ARCHITECTURE_LEAD (Qwen) | Keeps GSIM, ServeAll, CTB, and ROL designs aligned; defines interfaces and system boundaries | Cannot import Synapsa canon into WEAVE or approve architecture changes on its own. |
| ENGINEERING_LEAD (Gemini Pro) | Writes approved code, builds unit/integration/negative tests, and ensures reproducible builds | Cannot build unapproved features, certify its own code, or publish releases. |
| INDEPENDENT_QA (DeepSeek) | Reviews claims, requirements, code, and risks independently | Cannot make Founder decisions or sign off on verification without inspecting actual evidence. |

*Note: Manus Pro, AiPASS, and other tools may be assigned to specific tasks, but having access to a task does not grant them approval authority.*

## 3. Locked constraints

- **ARCH-01:** All work must fit within the four WEAVE v1.1 domains (GSIM, ServeAll, CTB, ROL) and follow our shared security, privacy, and evidence rules. Treat the master blueprint as a design reference, not proof of a working product. Only the Founder can change the canon.
- **GRANT-01:** Back up every factual claim in grants or public materials with a traceable `EVID-xx` source—or explicitly label it `UNVERIFIED`, `INFERENCE`, or `HYPOTHESIS`. Researching a fact does not prove WEAVE can do it.
- **ENG-01:** Every core function must have runnable unit tests matched to its risk level. Report the exact command, environment, and output. Security, authorization, and offline recovery features also require failure-mode or integration tests. Research-only tasks do not require code tests.
- **GOV-01:** Humans hold final authority over external commitments, high-impact actions, and project decisions. An AI recommendation is never an approval.
- **GOV-02:** No one grades their own homework. For material deliverables, the person or AI reviewing the evidence must be separate from the one who produced it.
- **GOV-03:** Do not alter WEAVE canon, WGF rules, or locked decisions without authorization. Proposals stay proposals until the Founder records approval.

**Information handling**
- Share only the minimum context needed for each task. Never paste confidential records, household location data, identifiable patient info, passwords, live tokens, or private contacts into AI chats or public repos without explicit authorization and safeguards.
- Keep our public-benefit open core separate from optional commercial services. Do not create mandatory dependencies on Synapsa, and never claim public or institutional endorsement without written proof.
- External emails, partner outreach, GitHub pushes, deployments, and formal submissions all require a valid Work Order and explicit approval.

## 4. Work stages and work-size rule

`01-RESEARCH → 02-ARCH_CHECK → 03-BUILD → 04-RED_TEAM → 05-FOUNDER_GATE`

This pipeline is a full lifecycle map, not a mandatory checklist for every minor task. You may skip stages that genuinely do not apply, provided you log the reason. However, any public claim, software release, personal-data handling, or change to locked constraints must go through independent review and Founder approval. Room onboarding is setup only, not a task dispatch. The onboarding handshake is required even when no full Work Order is needed.

## 5. Required WGF-1.1 capsule

```yaml
WGF_CAPSULE:
  protocol: WGF-1.1
  task_id: WV-XXX
  stage: 01-RESEARCH
  from_actor: KAIROS
  to_actor: RESEARCH_LEAD
  source_ref:
    - id: WEAVE-MASTER-v1.1
      version: 1.1
      access: ATTACHED | URL | MISSING
  locked_constraints: [ARCH-01, GRANT-01, ENG-01, GOV-01, GOV-02, GOV-03]
  verified_decisions: []   # cite exact Founder decision and scope
  evidence:
    verified: []          # source inspected and claim bounded to what it establishes
    unverified: []
    missing: []
  open_risks: []
  active_payload: ""
  acceptance_criteria: []
  output: []
  next_actor: KAIROS
  approval_authority: FOUNDER
  dispatch_status: PRE-DISPATCH | AUTHORIZED | IN_PROGRESS | REVIEW | ACCEPTED | RETURNED
```

## 6. Handshake, source checking, and conflict logic

Start every room initialization and Work Order reply with:

`HANDSHAKE: [TO_ACTOR] | CANON_CHECK: PASS/FAIL`

- PASS means only that the files you actually inspected show no contradictions with locked rules. Always state which files and available versions or commit references you checked; PASS does not mean the code is ready to run, eligible for grants, or fully verified.
- If a required file is missing or unreadable, report `CANON_CHECK: FAIL — NOT_VERIFIABLE` for that check (or state clearly what is missing in a partial check). Never pretend you inspected a file you could not open.
- Raise `CONFLICT_ALERT` only when you find a direct clash with a locked rule. Cite the exact source, section, affected work, and options to fix it. Pause only the conflicting work, not unrelated tasks.
- Label uninspected external links as `SOURCE-CAND-xx`, never `EVID-xx: VERIFIED`.

## 7. Evidence standard and decisions

- Minimum Evidence Register fields: `EVID-ID | Claim | Evidence type | Exact source/path/URL | Section/commit | Source date | Verified date | Verification method | Status | Limitations | Reviewer`
- Evidence statuses: `VERIFIED` (confirmed against the source for that specific narrow claim), `UNVERIFIED`, `MISSING`, `INFERENCE`, `HYPOTHESIS`.
- Software statuses (track separately): `SPECIFIED`, `IMPLEMENTED`, `TESTED`, `VERIFIED`.
- Note on hashes: A matching cryptographic hash can establish byte-level consistency against a trusted reference hash; a hash alone does not establish when a file was created, that it has never changed, or that its contents are true.
- Minimum Decision Register fields: `DEC-ID | Founder decision | Effective date | Scope | Supporting evidence | Replaced decision (if any)`. Never log a team suggestion as a `DEC` entry without Founder approval. Informal direction confirmed in chat can be logged temporarily as `DEC-LOCAL` until formally recorded.

## 8. Acceptance and handoff

Before marking any task accepted, verify that:
- Every acceptance criterion has a clear result backed by evidence (or is explicitly marked `OPEN` / `NOT_VERIFIABLE`).
- Material claims cite a checked source or carry an uncertainty label.
- An independent reviewer (separate from the author) has checked material work.
- All conflicts and risks have an assigned owner and next step.
- Output file paths/links and the `NEXT_ACTOR` are clearly logged.
- An AI saying `PASS` never substitutes for final Founder sign-off.

Required final receipt fields: `EVIDENCE_INDEX`, `OPEN_RISKS`, `DELIVERABLES`, `NEXT_ACTOR`, `ACCEPTANCE: PASS/FAIL/UNKNOWN`, `FOUNDER_DECISION: PENDING/ACCEPTED/RETURNED`.

## 9. Immediate rollout

1. Publish this charter to the shared workspace only after the Founder approves the repository and confirms no sensitive data is exposed.
2. Share this exact version with all 4 AI workrooms to get their `SOURCE_AVAILABILITY` status and explicit acknowledgement (do not ask them for another broad project review).
3. Attach the WEAVE v1.1 Master Reference and the draft `WV-SCOPE-001` only when relevant to a task; never assume a file is accessible just because a repo link exists.
4. Issue the first authorized WGF-1.1 Work Order and link all future evidence and decisions directly to it.

## 10. Version provenance

- **WGF-1.0:** Initial Governance Capsule provided by the Founder (defined stages, roles, ARCH-01, GRANT-01, ENG-01, decision/evidence tracking, risks, and handshake/conflict rules).
- **WGF-1.1:** Upgraded protocol approved by the Founder in conversation. Added source/version tracking, granular evidence statuses, formal handoff receipts, `GOV-01..03`, rules separating "unverifiable" from "conflicting", and CTB domain alignment.
- **Current document:** Clean operational charter ready for team distribution. Does not approve `WV-SCOPE-001` or validate technical claims inside WEAVE v1.1.
