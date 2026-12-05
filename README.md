# Yuhao Xu

**Independent AI Product Builder — Industrial AI & Agent Workflows**

I turn operational problems into structured, testable systems: define the problem and its
constraints, build the model or product logic, direct AI coding agents through implementation,
then verify the result with reproducible tests. I care less about shipping a demo that looks
right and more about being able to explain *why* it is right, *where* it breaks, and *what
evidence* would change the answer.

**[→ Project index: everything public, with status and verification for each](https://github.com/wakkki29-commits/wakkki29-commits/blob/master/PROJECT_INDEX.md)**

GitHub · [@wakkki29-commits](https://github.com/wakkki29-commits) &nbsp;|&nbsp; X · [@Wakkki888](https://x.com/Wakkki888)

---

## What I work on

- **Industrial AI and decision support.** Specification auditing, mass/geometry cross-checks,
  manufacturing event processing, and measurement pipelines — always with an explicit boundary
  between "the arithmetic says X" and "a human is allowed to act on X".
- **Agent-assisted product development.** Using coding agents as an implementation and review
  workforce, while keeping requirements, acceptance criteria, failure modes and verification
  under human control.
- **Product definition for real operations.** Turning shop-floor observations into data
  contracts, state machines, exception taxonomies and review workflows.

## Selected work

| Project | What it is | Status |
| --- | --- | --- |
| [ForgeSpec — case study](https://github.com/wakkki29-commits/ForgeSpec-case-study) | A gated workflow that audits a coil mass specification, fits a one-parameter candidate, validates it on held-out batches, and blocks approval when the evidence does not support it. Published as a design case study with real interface captures; the engine itself is private. | Case study (private build) |
| [industrial-ai-portfolio](https://github.com/wakkki29-commits/industrial-ai-portfolio) | Case studies plus three runnable synthetic-data demos: roll geometry, MES event flow, vision-based measurement. | Runnable, synthetic data |
| [ai-product-portfolio](https://github.com/wakkki29-commits/ai-product-portfolio) | Product and workflow case studies with a runnable booking-lifecycle prototype where the design is strong enough to build. | Case studies + prototype |

Every project states its status explicitly. The status vocabulary I use is:

| Status | Meaning |
| --- | --- |
| **Verified** | The claim was reproduced by running the code in the repository. |
| **Self-reported** | Comes from my own project history; not independently verifiable here. |
| **Designed** | A design or proposal that has not been deployed. |
| **Synthetic demo** | Built independently as a reproducible demonstration, not a reproduction of any production system. |
| **Private build** | Verified privately; only the case study and captures are public. |

I do not publish numbers I cannot reproduce, and I do not describe a design study as a deployment.

## How I verify my own work

The rule I apply to everything I publish:

1. A verifiable claim needs a command that reproduces it.
2. A model needs a stated validity range and at least one case where it should fail.
3. A "better" result needs a held-out check and a per-group check — an improving average that
   hides a regressing segment is a defect, not a result.
4. A human-in-the-loop system needs to show what happens when the human is *not* allowed to act.
5. Synthesised content is labelled as such at the point of publication, not in a footnote.

## Background

Manufacturing operations experience — production-line rotation, shop-floor process
observation, and improvement work — followed by independent AI product development. This
combination is why my work tends to start from an operational constraint rather than a
technology. I have also built and operated small businesses in local services and cross-border
commerce, which shaped how I think about product economics, fulfilment constraints and trust.

## Current focus

- Making agent-assisted development auditable: what evidence should a coding agent be required
  to produce before a change is accepted?
- Decision-support tools where the interesting engineering is the refusal to act, not the
  recommendation.
- Applying AI to industrial work without weakening quality, safety or traceability boundaries.

## Contact

- GitHub: [@wakkki29-commits](https://github.com/wakkki29-commits)
- X: [@Wakkki888](https://x.com/Wakkki888)
- Open an issue on any repository for code access, corrections or collaboration.

---

<sub>This profile describes work I can show. Where a project is a design study or a synthetic
demonstration, it is labelled that way.</sub>



