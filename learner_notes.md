# Stretch Tue — Learner Notes

This file is your writeup. Use it to record your design decisions, the
behavior you observed against the eval set, and (optionally) how you
wired the critic into the M8 stretch query router. The TA reads this
alongside `critic/verify.py` when grading the "README + optional
warm-up" rubric dimension.

A short, structured writeup is better than a long unstructured one.

## Design decisions

Briefly describe the choices you made in `verify_claim`:

* **How did you structure the Stage 2 entailment query? Did you use a single variable-length `[:SUBCLASS_OF*0..]` traversal, or two separate Cypher calls (one for depth-0, one for depth >=1)? Why?**
  * I separated the concerns completely across the stages rather than using a single `[:SUBCLASS_OF*0..]` query or multiple Cypher calls for entailment. 
  * Depth-0 is handled purely as an in-memory reflexive check (`subject_id == object_id`) in **Stage 1** to instantly capture direct `type` matching. 
  * **Stage 2** uses a single variable-length Cypher query explicitly constrained to `[:SUBCLASS_OF*1..]`. This ensures we cleanly separate the `supported` verdict (depth-0) from the `entailed` verdict (depth >= 1), preventing any logical bleed or misclassification between the two stages.

* **For Stage 3 (domain/range), did you fetch labels once per call or cache them across calls?**
  * I used the provided `_labels_of` helper to fetch the non-`:Entity` labels once per call dynamically from the graph for both the subject and object. Since `verify_claim` operates on a single claim triple at a time, local per-call fetching ensures consistency with the graph's transactional state without the overhead or stale-data risks of an unmanaged cache layer.

* **Anything you considered but rejected? (Stage ordering, confidence values, extra signals you tried.)**
  * I rejected altering the stage order because it would violate the cascade's strict contract. For instance, putting Stage 3 (Contradiction) before Stage 2 (Entailment) would incorrectly flag valid sub-classes as contradicted if they didn't match a top-level schema label immediately. 
  * I also avoided trying to deduce contradictions for the `type` predicate in Stage 3, since class membership is dynamic and governed by the `SUBCLASS_OF` hierarchy rather than rigid label pairs.

## Eval-set behavior

Run the autograder locally and record what you observed:

| Class          | Precision | Recall |
|---|---|---|
| supported      |   1.00    |  1.00  |
| entailed       |   1.00    |  1.00  |
| contradicted   |   1.00    |  1.00  |

Notes:
* **Which class was hardest to hit the gate on? Why?**
  * `entailed` was the trickiest to isolate because if the variable length path isn't strictly floor-bounded at `*1..`, it risks capturing depth-0 paths and accidentally stealing recall from `supported`. Once the depth boundaries were cleanly split between Stage 1 and Stage 2, both hit perfect metrics.
* **Did any individual claim surprise you (predicted differently than you expected on inspection of the cascade)?**
  * Claims with missing entities in Stage 3 were interesting; if an entity doesn't exist, `_labels_of` returns `[]`. The cascade correctly treats this as a lack of evidence (`unsupported`) rather than a explicit `contradicted` violation, which perfectly aligns with open-world reasoning.

## Abstention boundary

In your own words: *what is the right way to think about when the critic should return `"unsupported"` vs. one of the other three verdicts?* Why is over-flagging "contradicted" worse than abstaining?

* **The Abstention Rule:** A verdict of `"unsupported"` represents a principled **"I don't know"** under the Open-World Assumption (OWA). The critic should only return `supported`, `entailed`, or `contradicted` when there is positive, deterministic structural proof in the graph (a direct edge, a clear subclass path, or a direct label schema violation). If the graph is simply missing the nodes or lacks explicit paths to connect them, it means the graph is incomplete—not that the claim is false.
* **Why over-flagging is worse:** Flagging a claim as `contradicted` asserts a high-confidence ($0.8$) structural impossibility. If we aggressively mark missing information as a contradiction, we commit a critical logical error (confusing "absence of evidence" with "evidence of absence"). This poisons downstream multi-agent decisions by falsely penalizing an upstream LLM generator for outputting factual real-world claims that our Graph simply hasn't ingested yet.

## Optional — M8 router warm-up

*I am not completed the M8 stretch query router 