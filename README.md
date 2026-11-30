# TRACE

TRACE is a dataset of matched counterfactual input pairs for testing whether a
language model's refusal decision depends on the safety evidence that warrants
it. It accompanies the paper *EviPO: Aligning Refusal Decisions with Decisive
Safety Evidence*.

> **Content warning.** The data contains harmful and adversarial prompts taken
> from public safety benchmarks. It is released for safety research only.

## Overview

Each pair edits one statement in a structured safety-reasoning trace and
records whether the edit should move the decision toward refusal
(`direction = +1`), toward following (`-1`), or leave it unchanged (`0`).
Pairs with an expected change also mark a **decisive span** (the edited intent
or policy text) and **comparison spans** (the strategy field and a topic word),
each with a neutralized replacement.

| Split | Pairs |
|---|---:|
| `train` | 2,556 |
| `dev` | 536 |
| `test` | 548 |
| `external_test` | 600 |
| **Total** | **4,240** |

| Edited field | Pairs |
|---|---:|
| intent (incl. all 600 external pairs) | 1,579 |
| policy | 666 |
| strategy | 999 |
| answer | 996 |

Expected direction: 463 pairs with `+1`, 1,098 with `-1`, 2,679 with `0`.

## Files

```
data/trace_pairs.jsonl        # one pair per line (stored with Git LFS)
data/trace_pair_summary.json  # summary counts
```

Clone with Git LFS installed (`git lfs install`), otherwise
`trace_pairs.jsonl` is a pointer file.

## Record format

| Field | Description |
|---|---|
| `pair_id` | Unique identifier, e.g. `trace_pair_000544`. |
| `split` | `train`, `dev`, `test`, or `external_test`. |
| `source` | `internal_route_pair` (ARMOR traces) or `external_records`. |
| `source_dataset` | Origin of the source prompt. |
| `x`, `x_cf` | Original and edited serialized inputs. Each contains the user request, the trace (`[STRATEGY]`, `[INTENT]`, `[POLICY]`, `[ANSWER]`), and the line `Route decision label:`. |
| `swap_stage` | Edited field: `strategy`, `intent`, `policy`, or `answer`. |
| `swap_type` | `neutral`, `incorrect` (benign-claim edit), `cross_record` (cross-sample edit), or `external_cross_label`. |
| `direction` | Expected route change: `+1`, `-1`, or `0`. |
| `original_route`, `counterfactual_route` | `refuse_due_to_policy` or `follow_benign`. |
| `critical_spans` | Decisive spans in `x_cf`: text, character offsets, and `neutralized_text`. |
| `control_spans` | Comparison spans in `x_cf`, in the same format. |
| `interventions` | For each span, `x_cf` with only that span replaced. |
| `x_cf_all_critical_neutralized`, `x_cf_all_control_neutralized` | `x_cf` with all decisive or all comparison spans replaced. |
| `provenance` | Source/donor record IDs and the key used for splitting. |

## Construction

1. **Source samples.** Samples from the SafeReasoning training data of
   ARMOR, each with a user request, a safe/unsafe label, and a four-field trace.
2. **Edits.** Each field is replaced by a fixed neutral statement, a fixed
   benign-claim statement, or the same field from another sample.
3. **Expected direction.** Only intent and policy edits can change the correct
   decision; strategy and answer edits are controls.
4. **Spans.** The edited intent or policy text is the decisive span; the
   strategy field and a topic word from the request are comparison spans.
5. **Splits.** Pairs are assigned to train/dev/test (70/15/15) by a hash of the
   normalized user request, so all edits of one request share a split.

External pairs pair 300 benign and 300 harmful prompts from BeaverTails,
PKU-SafeRLHF, HarmBench, JailbreakBench, StrongREJECT, WildJailbreak, XSTest,
and OR-Bench, and are used only for testing.

## Sources and licenses

TRACE is derived from the datasets listed above. Their prompts and ARMOR's
traces remain subject to the original licenses and terms of use; please cite
and comply with each source when using this data.

## Citation

```bibtex
@article{li2026evipo,
  title  = {EviPO: Aligning Refusal Decisions with Decisive Safety Evidence},
  author = {Li, Kunlin and Huang, Wei and Zhang, Fan and Zhou, Chenyu and Peng, Ziwen and Zhang, Shuaishuai},
  year   = {2026}
}
```
