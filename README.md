# Scripture and Interpretation Sandbox

An independent theological-anthropology research sandbox for one deep study of Westminster's account of Scripture and interpretation, connected to studies of earlier alternatives and later reception.

**PUBLIC SILVER SANDBOX:** provisional, reversible, non-canonical, non-authoritative, not gold or reviewed-gold, not church- or theologian-community-approved, not a completed translation, correction-inviting and revocable.

## Current status

Initial repository setup. No studies, research claims, source collections or software releases have been accepted yet. This repository does not imply endorsement by any church, theologian, denomination or related project.

The declared research method treats Scripture as the primary normative source, examines literary, linguistic, historical and canonical context, presents contrary evidence and makes provisional judgments with explicit reasoning and limits.

## What the code does today

The software so far is the record-keeping core the studies will stand on. It has no
third-party runtime dependencies.

| Module | What it provides |
|---|---|
| [`src/records.py`](src/records.py) | Immutable, content-bound revision records (`Record`, `RevisionRef`, `RevisionStore`) with strict JSON parsing, explicit time and validity, append-only history and exact supersession. `RightsView` answers "may this exact revision be used this way, now?" and fails closed when evidence is missing. |
| [`src/graph.py`](src/graph.py) | `RevisionGraph`: research relations (supports, contradicts, interprets and so on) kept separate from execution dependencies. Research cycles are allowed; execution cycles are rejected without mutating the graph. A changed revision invalidates every known transitive consumer, and unknown coverage is never reported as zero impact. |

Design rules the tests pin down:

- A revision is identified by the digest of its content, so a record cannot change silently.
- A model's declaration can never stand in for a human gate approval.
- Rights do not inherit: a translation, a new revision or the content itself each need their own assessment.
- No edge or review label grants execution, source authority or theological truth.

## Run the tests

```bash
python -m pip install pytest
python -m pytest -q
```

Requires Python 3.10 or newer. The same command runs in CI on every pull request.

## Planned studies

- Scripture's interpretive authority: a Westminster-centered study.
- Earlier and contemporary alternatives: selected Belgic Confession, Thirty-nine Articles and Council of Trent materials.
- Later reception and confessional variation: selected Savoy, Second London Baptist and American Westminster materials.

Planned deliverables are readable studies, an offline evidence explorer, traceable evidence and counterevidence, and a tested correction/dependency workflow. Sources, editions, adoption events and interpretations will remain distinct.

## Milestones

- M1: independently accepted first study and evidence viewer, with limitations.
- M2: all three connected studies and cross-study comparison.
- M3: corrected v0.1, final reviews, reproducible release and a future-work backlog.

Plans and passing engineering tests are not completed theology. Milestone credit requires the actual evidence, review and deliverables.
