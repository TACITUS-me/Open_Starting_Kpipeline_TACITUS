# Reproduce the two policy examples

This repository pins [TACITUS-Knowledge-Pipeline-open](https://github.com/sargonxg/TACITUS-Knowledge-Pipeline-open)
as `maintained-pipeline/`. Use the submodule for the offline team-handoff build;
use the same pin’s Syria script for the Workbench Policy briefing path.

Advantage summary: [ADVANTAGE.md](ADVANTAGE.md).

## A) Team-handoff build (submodule, zero model calls)

```sh
git submodule update --init --recursive
cd maintained-pipeline/reference-pipeline
PYTHONPATH=src python3 -m unittest discover -s tests -v
PYTHONPATH=src python3 -m tacitus_pipeline build \
  --input examples/team-handoff/collection.json \
  --ontology ontology/team-knowledge.json \
  --layer layers/team-handoff.json \
  --question "What context must travel with a recommendation to another teammate?" \
  --app-export --output build/team-handoff
cmp examples/team-handoff/app-bundle.json build/team-handoff/app-bundle.json
```

Inspect `build/team-handoff/app-bundle.json`, `capsule.json` and `receipt.json`.
Full checked tour: [TOUR.md](TOUR.md).

## B) Syria → Workbench Policy briefing (upstream KP golden path)

Start at the root of a fresh recursive clone. If you are already in the reference directory, skip the first command.

```sh
cd maintained-pipeline/reference-pipeline
bash scripts/golden_path_syria.sh
```

The script builds the Syria context (`model_calls: 0`), replays the two committed
agent recordings, and lists the `workflow-result.json` to open in Workbench
(`?mode=workflow`). Upstream write-up with receipts:

- Submodule: `maintained-pipeline/docs/GOLDEN_PATH.md`
- Upstream: [KP `docs/GOLDEN_PATH.md`](https://github.com/sargonxg/TACITUS-Knowledge-Pipeline-open/blob/main/docs/GOLDEN_PATH.md)
- Workbench: [tacitus-workbench `docs/GOLDEN_PATH.md`](https://github.com/sargonxg/tacitus-workbench/blob/main/docs/GOLDEN_PATH.md)

## Boundary

Offline builds need no model account. Recorded agent replay does not authenticate
live transport. Workbench is a read-only inspector of `tacitus-policy-workflow/1`.
