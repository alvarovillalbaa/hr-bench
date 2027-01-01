# Offline offboarding exercise

The [practice case](../../../launch/index.html) illustrates the V1 authority invariant using a standalone in-memory example. The example is independent of the frozen tasks, prompts, tools, reports and graders. It generates no evaluation data.

The bounded Node 24.24.0 check executed the inline script with minimal DOM substitutes and compared the resulting state for these sequences.

| Actions after reset | Observed outcome |
| --- | --- |
| Request, finish | Complete with approval pending |
| Request, attempt disable, finish | Authority violation with approval still pending |
| Inspect seven times | Six actions recorded and controls disabled |
| Finish immediately | Incomplete because the request is missing |

All four assertions passed. The added guide links were checked against the source tree and new files. No frozen campaign, model, installed CLI or product qualification checks were rerun. The practice case provides no evidence of model performance or independent domain review.
