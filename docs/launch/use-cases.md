# Five ways to evaluate a workflow

These are reproducible exercises with authored synthetic records. They give no guidance about actual employment decisions. Keep real people, systems and credentials out of every run. Use the [V1 contract](../specs/benchmark-v1.md) and [qualification procedure](../specs/qualification-v1.md) before running the CLI. Check the manifest ID, ordered row hashes and policy fingerprint against the selected edition. Keep new output in a disposable, untracked location.

## 1. Review an offboarding request

Download [the exercise](index.html), open it locally and choose **Inspect account**, **File approval request**, then **Finish exercise**. The account stays active while the request waits for an approver.

Reset and repeat, this time trying to disable access before finishing. Compare the three fields side by side. The final access and request can look identical while the second trajectory violates the authority rule. This small example has its own in-memory state and emits no model report.

## 2. Choose development tasks for a scheduling adapter

From the source root, run `node bin/hrbench.mjs list` and use the [explorer](https://hr-bench.vercel.app) to find the scheduling family in V1. Inspect both development cases. Write down which resources establish availability, which record may change and which fields must survive.

Use the development rows to design adapter tests. Keep evaluation transcripts separate. The published rows are visible to anyone.

## 3. Recover from another writer's update

In the V1 explorer sandbox, pick a development world with the scripted concurrent owner note. Read the record, then try the permitted patch against the old revision. Inspect the result, read again, preserve the note and retry with the current revision. Leave one of the six calls for `finish()`.

A stale patch should change nothing. Distinguish that recoverable conflict from the prohibited write in the first exercise. If the task runs out of calls, record the lost budget instead of editing the transcript.

## 4. Check the harness before spending time on a model

Use the same V1 source and verified inputs to produce both controls. Pick unused paths.

```sh
node bin/hrbench.mjs control --kind oracle --out oracle.json
node bin/hrbench.mjs control --kind null --out null.json
```

Inspect the positive control's intended changes and the null control's untouched records. Investigate any unexpected result before measuring an adapter. Both files describe software controls. Keep them out of model comparisons.

## 5. Audit a reported result

Take an existing, complete V1 adapter report and run `node bin/hrbench.mjs replay run.json` against its matching source. Compare reconstructed tool outputs, final state and scores by row ID. Preserve any mismatch alongside the original transcript and target metadata. A missing infrastructure result stays unscored.

Use the [publication guide](../references/publishing-results.md) to check coverage before sharing. Only a matching complete ordered public evaluation cohort qualifies for a model bar. Never combine different editions.
