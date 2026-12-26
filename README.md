# Failure Museum

**A structured, public archive of real failures — because negative results are evidence too.**

Science publishes successes. Engineering learns from failures. This museum collects documented failure cases with enough structure to be searchable, citable, and reusable: what was attempted, what evidence existed, what decision was made, what broke, and what would have prevented it.

## Why

- Failure data is the scarcest training and evaluation resource in applied AI.
- A documented failure with a DOI can be cited; an anecdote cannot.
- Systems that learn abstention need examples of when acting was wrong.

## Case format

```json
{
  "id": "fm-0001",
  "domain": "additive-manufacturing | bci | robotics | agent",
  "title": "Short descriptive title",
  "date": "YYYY-MM-DD",
  "attempted": "What was being done.",
  "evidence_available": "What the decision-maker could see at the time.",
  "decision": "ACT | ABSTAIN | CONDITION — and what was chosen.",
  "outcome": "What actually happened.",
  "root_cause": "Why it failed, at the mechanism level.",
  "prevention": "What check, abstention, or condition would have prevented it.",
  "cost": "Money, time, safety, or trust lost.",
  "source": "Link or DOI to primary evidence. No source, no entry."
}
```

## Rules

1. **No source, no entry.** Every case links to primary evidence (log, dataset, paper, postmortem).
2. **No blame.** Cases describe mechanisms, not people.
3. **Consent for private data.** Customer or personal failures only with permission and de-identification.
4. **Versioned snapshots.** Periodic Zenodo deposits give each release a DOI.

## Status

Draft v0.1 — format defined; first cases being curated from additive-manufacturing judgment work. Not yet published. License: CC BY 4.0.

Author: Zoe Li (ORCID 0009-0005-6911-617X), Independent Researcher.
