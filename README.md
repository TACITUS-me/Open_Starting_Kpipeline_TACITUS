# TACITUS policy examples

Build a handoff for a colleague or check a draft against the document it cites. Both examples run locally with Python 3.11 or later, Git and Bash. They use the standard library and need no model key.

This starter pins [one version of the Knowledge Pipeline](https://github.com/sargonxg/TACITUS-Knowledge-Pipeline-open/tree/c9fb90596a8ee7a55f22a60132e913cb8c052113/reference-pipeline). Changes to the compiler belong [upstream](https://github.com/sargonxg/TACITUS-Knowledge-Pipeline-open). The original notebooks are [historical examples](docs/legacy-notebook.md).

[Organization](https://github.com/TACITUS-me) · [How the examples work](docs/GOLDEN_PATH.md) · [Verification](docs/TOUR.md)

## Check a briefing against the evidence

A recorded draft correctly cites paragraph 4 of Security Council resolution 2254. It mentions the six-month governance target but drops the separate election timetable. Read the third draft item alongside the passage printed below it.

```sh
git clone --recurse-submodules https://github.com/TACITUS-me/Open_Starting_Kpipeline_TACITUS.git
cd Open_Starting_Kpipeline_TACITUS/maintained-pipeline/reference-pipeline
bash scripts/golden_path_syria.sh
```

Open `build/syria-agent/step-2/draft.md`. The script compares the result with the saved recording byte for byte. The two model calls in the receipt describe the original run. Replaying it makes no new calls. This exercise concerns the resolution as adopted in 2015.

If you already cloned the starter, run `git submodule update --init --recursive` at the repository root before entering the pipeline directory.

## Prepare a handoff

From the same `maintained-pipeline/reference-pipeline` directory, run the tests and build the fictional team example.

```sh
PYTHONPATH=src python3 -m unittest discover -s tests -v
PYTHONPATH=src python3 -m tacitus_pipeline build \
  --input examples/team-handoff/collection.json \
  --ontology ontology/team-knowledge.json \
  --layer layers/team-handoff.json \
  --question "What context must travel with a recommendation to another teammate?" \
  --app-export --output build/team-handoff
```

Open `build/team-handoff/brief.md` for the selected statements and `receipt.json` in the same folder for the context checksum. The [import contract](https://github.com/sargonxg/TACITUS-Knowledge-Pipeline-open/blob/main/reference-pipeline/docs/app-import.md) describes the optional `app-bundle.json` handoff. You can inspect the files without a hosted account.

## Inspect the work

- [Implementation and outputs](https://github.com/sargonxg/TACITUS-Knowledge-Pipeline-open/tree/main/reference-pipeline): graph JSON/JSON-LD, capsule, workflow plan, receipt and review sheet.
- [Ontology guide](https://github.com/sargonxg/TACITUS-Knowledge-Pipeline-open/blob/main/reference-pipeline/docs/ontology.md): entity types and valid relationships.
- [Semantic layers](https://github.com/sargonxg/TACITUS-Knowledge-Pipeline-open/blob/main/reference-pipeline/docs/semantic-layers.md): task selection, evidence requirements and review questions.
- [Model and agent workflow](https://github.com/sargonxg/TACITUS-Knowledge-Pipeline-open/blob/main/reference-pipeline/docs/model-workflows.md): explicit providers and finite evidence inspection before a draft.
- [Workbench reader](https://github.com/sargonxg/tacitus-workbench/blob/main/apps/workbench/docs/policy-workflow.md): inspect the real model draft beside exact evidence.

The Syria example is a historical source exercise, not a current situation assessment. Exact citation checks do not establish semantic truth or expert approval. The one-task model smoke test did not establish general quality or efficiency gains.

![Actual policy draft and retained source evidence](https://raw.githubusercontent.com/sargonxg/TACITUS-Knowledge-Pipeline-open/main/assets/showcase/policy-workflow-desktop.png)

## Earlier notebooks

The original notebooks, queries and requirements remain in this repository, with their [earlier documentation](docs/legacy-notebook.md). They are historical experiments with separate provider and database requirements, not part of the credential-free reference's test result. Verify their service dependencies before running them.

Original licenses and third-party source rights apply to each example.

## Learn, inspect and verify

[Practical guide, code and research](TACITUS_GUIDE.md) · [Original 8-bit teaching adventure](tacitus-demo/index.html) · [Credits](tacitus-demo/CREDITS.md)

![Original TACITUS Source Workshop: saved sources, typed structure, bounded context and human review](https://raw.githubusercontent.com/sargonxg/sargonxg/a91027079c8ff8ebbd3623898a5e03a13cd80df5/assets/tacitus-source-workshop-8bit.png)

*Original concept illustration; the scene and documents are fictional. [Artwork and reuse](https://github.com/sargonxg/sargonxg/blob/a91027079c8ff8ebbd3623898a5e03a13cd80df5/docs/VISUAL_IDENTITY.md).*

## Format boundaries and verification

The pinned compiler includes the generic team ontology, explicit App export, a reproducible source-edition proof and the controlled model-evaluation protocol. Its 57 tests pass locally without a model account. App import uses its own authenticated preview, native versions and human review flow. [Advantage](docs/ADVANTAGE.md) · [Golden path (team-handoff + Syria→Workbench)](docs/GOLDEN_PATH.md) · [Verified tour](docs/TOUR.md) · [Import contract](https://github.com/sargonxg/TACITUS-Knowledge-Pipeline-open/blob/main/reference-pipeline/docs/app-import.md)

The test suite covers the pinned reference implementation. It does not exercise hosted services or the historical notebooks.
