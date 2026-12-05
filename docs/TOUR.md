# 10 minutes: clone the pin and build a bounded context packet

This tour uses only commands run and verified locally in this repository after `git submodule update --init --recursive`.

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

The Git submodule pin is immutable until explicitly updated. Confirm the current pin with `git submodule status` (must include `reference-pipeline/scripts/golden_path_syria.sh`). Advantage and golden-path write-ups: [ADVANTAGE.md](ADVANTAGE.md) · [GOLDEN_PATH.md](GOLDEN_PATH.md).

## 2) Run the credential-free unit tests

```sh
cd maintained-pipeline/reference-pipeline
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

**57** tests passed locally in this audit run.

## 3) Build the team-handoff example from the root README

```sh
cd maintained-pipeline/reference-pipeline
PYTHONPATH=src python3 -m tacitus_pipeline build \
  --input examples/team-handoff/collection.json \
  --ontology ontology/team-knowledge.json \
  --layer layers/team-handoff.json \
  --question "What context should travel with a team handoff?" \
  --app-export --output build/team-handoff
```

Trimmed output:

```json
{
  "format": "tacitus-reference-receipt/1",
  "context_sha256": "53d95cbf6928083b48df391aa0c0ee7ca7d00fd6863b841b29f5ee11ebfa9c00",
  "context_bytes": 3314,
  "source_records": 1,
  "selected_statements": 3,
  "model_calls": 0
}
```

Inspect `build/team-handoff/app-bundle.json`, `capsule.json` and `receipt.json`.

## 4) Build the assessment fixture and run assembly benchmarks

```sh
cd maintained-pipeline/reference-pipeline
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
node maintained-pipeline/tacitus-demo/verify-engine.cjs
```

Three Node tests passed. This verifies the shared teaching fixture, not the application.
