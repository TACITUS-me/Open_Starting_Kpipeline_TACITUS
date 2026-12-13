# 10 minutes: clone the pin and build a bounded context packet

Start in a fresh checkout and run the sections in order. The examples run without a model key.

## 1) Initialize the maintained pipeline pin

From a fresh clone:

```sh
git clone --recurse-submodules https://github.com/TACITUS-me/Open_Starting_Kpipeline_TACITUS.git
cd Open_Starting_Kpipeline_TACITUS
```

If `maintained-pipeline/` is empty in an existing clone:

```sh
git submodule update --init --recursive
```

The Git submodule pin is immutable until explicitly updated. Run `git submodule status` to see the selected commit and `test -f maintained-pipeline/reference-pipeline/scripts/golden_path_syria.sh` to check for the replay script. Advantage and golden-path write-ups: [ADVANTAGE.md](ADVANTAGE.md) · [GOLDEN_PATH.md](GOLDEN_PATH.md).

## 2) Run the credential-free unit tests

```sh
cd maintained-pipeline/reference-pipeline
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

**57** tests passed locally in this audit run.

## 3) Build the team-handoff example from the root README

```sh
PYTHONPATH=src python3 -m tacitus_pipeline build \
  --input examples/team-handoff/collection.json \
  --ontology ontology/team-knowledge.json \
  --layer layers/team-handoff.json \
  --question "What context must travel with a recommendation to another teammate?" \
  --app-export --output build/team-handoff
cmp examples/team-handoff/app-bundle.json build/team-handoff/app-bundle.json
```

Trimmed output:

```json
{
  "format": "tacitus-reference-receipt/1",
  "context_sha256": "7bf9392bb65f707b137b527544ab858fb3617f0dbcd64e3b98a1536de96eea96",
  "context_bytes": 3334,
  "source_records": 1,
  "selected_statements": 3,
  "model_calls": 0
}
```

Inspect `build/team-handoff/app-bundle.json`, `capsule.json` and `receipt.json`.

## 4) Build the assessment fixture and run assembly benchmarks

```sh
PYTHONPATH=src python3 -m tacitus_pipeline build \
  --input examples/assessment/collection.json \
  --ontology ontology/policy.json \
  --layer layers/assessment-evidence.json \
  --question "Map assessment evidence and review roles." \
  --output build/assessment
python3 benchmarks/run.py
```

Assessment receipt `context_sha256` matched `886dcd894c6885058e06b7899f5b980066e89ffef29b90902e03c903504eec38`. The benchmark refused a 2000-byte budget and prepared 4500-byte and 5500-byte packets.

## 5) Optional teaching-demo engine check

```sh
node ../tacitus-demo/verify-engine.cjs
```

Three Node tests passed. This verifies the shared teaching fixture, not the application.
