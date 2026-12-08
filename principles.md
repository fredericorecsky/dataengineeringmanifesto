---
layout: default
title: Our Data Engineering Principles
---

# Our Data Engineering Principles

## Goal

Our main goal is useful data: data understood and correctly derived, or deliberately not derived, from its source.

Useful means the data arrives healthy with the proper conditions of use, classification, and metadata. How it gets there is ours to decide, according to the requirements and conditions at hand: every practice is an answer to a context, and no practice is a precondition for health. Transformations happen in steps only when the steps are truly needed, and each step respects what the data actually is: what looks like noise may be the signal, and what looks like a required step may be a habit.

## Principles

* **Value 1: Data and its transformations over framework-imposed stages**

  * **1. We adapt to the data, never the data to us.**
  * Frameworks serve the data's shapes and usages, not the reverse.

  * **2. The simplest derivation that produces the needed result.**
  * Simplicity measured in primitive operations, not in lines of code.

* **Value 2: Idempotent derivations over situational transformations**

  * **3. Same inputs, same output.**
  * Every derivation, every time, regardless of when it runs.

* **Value 3: Reproducible derivations over unrepeatable ones**

  * **4. Reproducible when required, reproducible by construction when possible.**
  * Meaning and necessity decide the degree.

  * **5. Every derivation can be explained, reverted, or regenerated.**
  * Partial states are explicit; a previous version is always a point of return.

* **Value 4: Derivations with declared limits over derivations with hidden inputs**

  * **6. No hidden inputs.**
  * Windows, thresholds, and config are declared, data-derived limits recorded as metadata, never "relative to runtime".

* **Value 5: Small primitive operations over monolithic transformations**

  * **7. Derived sets over caches.**
  * A cataloged, classified derivation that carries most of the source beats an unclassified copy squatting in storage.

* **Value 6: Working with source systems over working around them**

  * **8. Derive from sources where they live.**
  * Relentless copying multiplies data, cost, and drift.

  * **9. Leave the source system as you found it.**
  * Use what exists, respect controls and fences, never override them.

  * **10. Flow with the source's operation, not against it.**
  * The best pipeline rides the source's regular rhythm instead of fighting it.

* **Everything is data**

  * **11. Metadata, logs, and runtimes are data too.**
  * They belong to the derivation that generated them, part of its catalog.

  * **12. Upkeep is part of the engineering.**
  * Maintaining derivation metadata and run logs is the job, not overhead around it.

---

*We do not hide our heavy inspiration: the [Agile Manifesto](https://agilemanifesto.org) showed that a short list of values and principles can steer a whole discipline away from its own dogmas. This is our attempt to do the same for data engineering.*


