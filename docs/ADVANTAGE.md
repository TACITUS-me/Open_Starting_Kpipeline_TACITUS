# Advantage: inspectable context packets

This organization pin ships a **credential-free reference pipeline** as a Git
submodule. The inspectable win is a source-linked graph, bounded capsule and
receipt (`model_calls` recorded) that teams can reopen — not an opaque chat
summary.

## What stays inspectable

| Layer | What you can reopen |
| --- | --- |
| Sources | Exact passages retained in the collection / graph |
| Capsule | Bounded context with selected statements and omissions |
| Receipt | `context_sha256`, byte counts and `model_calls` |
| App export | `app-bundle.json` for authenticated preview (hosted generation paused) |

## Two verified paths

1. **Team handoff (submodule, offline):** build `examples/team-handoff` from
   `maintained-pipeline/reference-pipeline` — see [GOLDEN_PATH.md](GOLDEN_PATH.md)
   and [TOUR.md](TOUR.md).
2. **Syria → Workbench (upstream KP golden path):**
   `maintained-pipeline/reference-pipeline/scripts/golden_path_syria.sh`, then
   import into Workbench Policy briefing
   ([KP `docs/GOLDEN_PATH.md`](https://github.com/sargonxg/TACITUS-Knowledge-Pipeline-open/blob/main/docs/GOLDEN_PATH.md)).

Upstream advantage statement (pinned submodule):
`maintained-pipeline/docs/ADVANTAGE.md`.

## Non-claims

- Exact citation checks do not establish semantic truth or expert approval.
- The Syria fixture is a historical source exercise, not a current assessment.
- Hosted TACITUS App generation remains paused; this local pin is separate.
