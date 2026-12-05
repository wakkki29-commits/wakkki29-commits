# Yuhao Xu — Project Index

A single page for everything public under this account. Every project below has a stated status,
a reason to trust it (or a reason not to), and a direct link. Nothing here is a placeholder.

**Status as of 2026-12-05.** Four public repositories. 276 automated tests pass in the two
runnable repositories. One case study documents a privately held engine. No production system,
customer, revenue figure or unverifiable number is claimed anywhere.

---

## 1. What to look at first

| If you have... | Read this | Why |
| --- | --- | --- |
| 5 minutes | [ForgeSpec case study](https://github.com/wakkki29-commits/ForgeSpec-case-study) | The clearest example of how I design decision systems: the interesting engineering is the refusal to act |
| 15 minutes | [Industrial AI portfolio](https://github.com/wakkki29-commits/industrial-ai-portfolio) | Breadth: five industrial cases plus three runnable demos with 212 tests |
| 10 minutes | [AI product portfolio](https://github.com/wakkki29-commits/ai-product-portfolio) | Product judgement: three designs with kill criteria, plus a booking-lifecycle prototype |
| Code review | `demos/vision-measure` in the industrial repo | 78 tests over from-scratch DLT homography, rectification and metric measurement |

## 2. Projects

### 2.1 ForgeSpec — gated specification auditing

**Repo:** [ForgeSpec-case-study](https://github.com/wakkki29-commits/ForgeSpec-case-study) ·
**Status:** case study; engine is a **private build**

A deterministic engine that audits a manufacturing coil-mass specification against measurement
data. It fits exactly one parameter, validates on held-out batches, rejects improvements that
degrade any specification group, and blocks human approval when the evidence is incomplete.

The design decisions worth reading:

| Decision | Why it matters |
| --- | --- |
| One parameter only | A proposal that moves one parameter is auditable; one that moves five cannot be attributed to a cause |
| Three decision values | `candidate` / `rejected` / `insufficient_evidence` — none of them means "live" |
| Approval blockers are separate from statistics | Missing calibration does not change the arithmetic; it changes whether a human may act |
| The report is not the evidence | Approval re-derives the decision from the gate list; editing the report alone cannot pass |
| Per-group degradation gates | An improving average that hides a regressing specification is a defect |

What was verified in the private build: 124 tests, 11/11 smoke scenarios, three demonstration
outcomes recorded in the [case study](https://github.com/wakkki29-commits/ForgeSpec-case-study)
with real interface captures.

What is **not** claimed: any competition ranking, any production accuracy, any real-plant result.

### 2.2 Industrial AI portfolio

**Repo:** [industrial-ai-portfolio](https://github.com/wakkki29-commits/industrial-ai-portfolio) ·
**Status:** DESIGNED case documents + runnable synthetic-data demos

Five documents and three runnable demonstrations:

| Artefact | What it does | Verified |
| --- | --- | --- |
| `docs/cases/01-roll-geometry.md` | Cross-checks mass and outer diameter for a tapered web, states the model's validity conditions and bias | derivation + worked arithmetic |
| `docs/cases/02-mes-event-flow.md` | Projects production events into task state, raises explainable exceptions with evidence IDs | design + demo |
| `docs/cases/03-vision-measurement.md` | Separates synthetic ground-truth validation from any real-camera claim | design + demo |
| `docs/cases/04-enterprise-ai-enablement.md` | Turns individual AI skill into reviewed, versioned organisational knowledge | DESIGNED only |
| `demos/roll-geometry` | Closed-form mass/diameter model, analytics sensitivities, synthetic residuals | **50 tests** |
| `demos/mes-event-flow` | Idempotent ingestion, out-of-order tolerance, illegal-transition refusal, deterministic handover | **84 tests** |
| `demos/vision-measure` | DLT homography, inverse-warp rectification, sub-pixel edges, millimetre measurement | **78 tests** |

Each demo is self-contained: its own README, its own `RESULTS.md` with captured output, its own
tests, and synthetic data generated from a fixed seed. None of them reproduces a production
system, and each README says so.

### 2.3 AI product portfolio

**Repo:** [ai-product-portfolio](https://github.com/wakkki29-commits/ai-product-portfolio) ·
**Status:** DESIGNED case documents + one runnable prototype

| Artefact | What it covers |
| --- | --- |
| `docs/cases/01-local-travel-marketplace.md` | Two-sided marketplace cold start, trust and safety, booking lifecycle, compliance questions, kill criteria |
| `docs/cases/02-cross-border-brand-commerce.md` | Product data as the core asset, AI-assisted content with human review, honest attribution caveats |
| `docs/cases/03-ai-enablement-knowledge-platform.md` | Review-and-promote loop, knowledge-entry schema, permission and anonymity rules |
| `prototype/booking-lifecycle` | 8 states, 17 guarded transitions, 3 roles, append-only log, deterministic replay — **64 tests** |

No user counts, orders, revenue, conversion rates, ROAS or headcount appear anywhere in it.

## 3. The verification story

I do not ask a reader to believe a number. In the two runnable repositories, every quantitative
claim in a README is produced by a documented command and captured in a `RESULTS.md`:

```bash
# industrial AI portfolio
cd demos/roll-geometry    && python -m pytest -q   # 50 passed
cd demos/mes-event-flow   && python -m pytest -q   # 84 passed
cd demos/vision-measure   && python -m pytest -q   # 78 passed

# AI product portfolio
cd prototype/booking-lifecycle && python -m pytest -q   # 64 passed
```

All of these were also run from fresh `git clone`s, not only in the author's working directory.

For the ForgeSpec case study the situation is different, and it is stated rather than hidden:
the engine is private, so the test count is **self-reported in that repository**. The case study
exposes the design so it can be judged on its reasoning, and says explicitly that a reader cannot
re-run it.

## 4. How I work

| Strength | Concrete evidence in this account |
| --- | --- |
| Finding the real constraint behind a request | Roll-geometry case: the naive single-thickness model makes mass and diameter disagree, and the useful question becomes which observable measures what |
| Designing decision logic, including refusals | ForgeSpec: three decision values, separate approval blockers, group-level regression gates |
| Making a model falsifiable | Every demo states its validity range and at least one case where it must fail |
| Directing AI coding agents and accepting the result | All repositories: problem, model, acceptance criteria and failure modes defined by me; implementation iterated with agents; every claim reviewed and re-run |
| Keeping claims honest under pressure to sound impressive | Claim registers with 30 and 39 rows; explicit "not claimed" sections; no invented metrics |
| Product judgement | Product cases carry unit-economics formulas symbolically, kill criteria, and compliance questions flagged for counsel rather than answered |

## 5. What this account does not demonstrate

I would rather say this than let a reader assume otherwise:

- **Not a large open-source project.** These are my own projects, recently published, with no
  external contributors and no adoption claims.
- **No production deployment.** Everything runnable runs on synthetic data on a local machine.
- **No real-camera, real-plant or real-customer validation.** The relevant documents say so in
  the limitations sections.
- **No claim of hand-writing all code.** The model is human–AI collaboration, described the same
  way in every repository.
- **No certifications, awards or job titles** are claimed anywhere.

## 6. Contact

- GitHub: [@wakkki29-commits](https://github.com/wakkki29-commits)
- X: [@Wakkki888](https://x.com/Wakkki888)
- For code access to ForgeSpec (review or collaboration): open an issue on the case-study
  repository with your context.

---

<sub>Last updated 2026-12-05. Figures: 276 tests across two runnable repositories; 7 case
documents; 69 registered claims; 4 public repositories. All links on this page were checked in a
logged-out browser session at publication time.</sub>
