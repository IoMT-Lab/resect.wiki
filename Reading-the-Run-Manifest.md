Where the run records live and how to read the four things people ask about: the fidelity/coverage metrics, where the time went, when it crashed, and how many artifacts the emulator uses.

## Where to look

Everything is written next to your `.emu` project file (so if you saved into `workdir/my-device/`, it's all on your host machine):

| Run type | File | What it is |
|---|---|---|
| Plain synthesis | `manifests/<timestamp>.json` | One manifest per run |
| Auto-tune | `autotune_reports/<session>/round_NN_manifest.json` | Same manifest shape, one per round |
| Auto-tune | `autotune_reports/<session>/round_NN.md` and `summary.md` | The same numbers, human-readable |

For auto-tune sessions, read `summary.md` first (per-round table: fidelity, coverage, time, first stop), then the round pages; open the JSON when you need exact values. For plain synthesis the JSON is the record; the SYNTHESIZE tab's report shows the same numbers.

## (a) Fidelity, Coverage Fidelity, Coverage

In the JSON, the `metrics` block:

```json
"metrics": {
  "overall_fidelity": 0.913,
  "coverage_fidelity": 0.528,
  "executed_count": 13,
  "total_symbols": 945,
  "hooked_count": 54,
  "intact_count": 853,
  "degraded_count": 38
}
```

- **Fidelity** (`overall_fidelity`, 0–1) — how faithful the emulator is, averaged across **every** function in the firmware. Functions running their real code score high; functions replaced by crude hooks drag it down.
- **Coverage fidelity** (`coverage_fidelity`, 0–1) — the same faithfulness average, but only over the functions that **actually executed** in this run. High overall + low coverage fidelity means the code that ran leaned heavily on hooks.
- **Coverage** — `executed_count / total_symbols` (here 13 of 945 ≈ 1.4%): how much of the firmware execution actually reached. The exact function names are in the `executed_symbols` list.
- Alongside: `hooked_count` (functions replaced by hooks), `intact_count` (untouched), `degraded_count` (partially affected).

In `round_NN.md` these appear under **Results**; `summary.md` tabulates them per round.

## (b) Time spent on the parts of synthesis

Three places in the JSON:

```json
"result":        { "duration_seconds": 34.7, "total_iterations": 6 },
"timing":        [ { "iteration_index": 1, "wall_clock_seconds": 0.79 }, … ],
"phase_timings": { "selection_seconds": 0.011,
                   "generation_seconds": 0.0,
                   "advisor_seconds": 75.5 }
```

- `result.duration_seconds` — the whole emulation run, end to end.
- `timing[]` — wall-clock per iteration (each retry after a stop is one iteration; the last one is usually the long, clean run).
- `phase_timings.selection_seconds` — time picking which hook to apply at each stop.
- `phase_timings.generation_seconds` — time the LLM spent authoring new hook code (0 when no hooks were generated).
- `phase_timings.advisor_seconds` — time the LLM spent producing recommendations (auto-tune rounds only; often the largest number by far).

In the round pages this is the **Time split** line ("hook selection … · hook generation … · advisor …"); `summary.md` totals them across the session.

## (c) Time to crash(es)

The `stops` array records every point where execution halted, with its offset from run start:

```json
"stops": [
  { "elapsed_seconds": 0.79, "kind": "unhandled_access", "symbol": "SystemInit" },
  { "elapsed_seconds": 1.58, "kind": "unhandled_access", "symbol": "LL_RCC_HSE_SetCapacitorTuning" },
  { "elapsed_seconds": 34.7, "kind": "clean_exit" }
]
```

- Each `unhandled_access` entry is one crash/fault: **when** (`elapsed_seconds` into the run) and **where** (`symbol`). The synthesizer hooks that function and retries, so a healthy run shows a series of early stops followed by a final long entry.
- The **first entry is the time-to-first-crash**; a final `clean_exit` means the run ended without an outstanding fault.
- Related fields: `last_pause_symbol` / `final_execution_symbol` (where execution last was) and `recent_execution_trace` (the last 16 function entries before the run ended — useful for spotting a busy-wait loop).

In `round_NN.md` this is the **Stop log** ("0.8s → unhandled access at `SystemInit`", …) plus the "Time to first stop" line; `summary.md`'s table has a "First stop" column.

## (d) Number of artifacts used in the emulator

Two different counts — don't mix them up:

- **Applied to this emulator:** the `decisions` array — one entry per hooked function, naming the hook that replaced it (`artifact_id` when it came from the catalog, its `body_hash`, and `decision_kind`/`decision_source` saying which mechanism placed it: forced override, comms, binding, iteration fallback, LLM, group override). The array's length equals `metrics.hooked_count` — that is "how many artifacts the emulator uses" in the practical sense.
- **Available to synthesis:** the `census` block — the inventory that was on the table (hook artifacts in the catalog, bindings, forced overrides, comms assignments, RAG chunks). This is the pool, not what was used.

In `round_NN.md`, the applied set is the **Hooks in effect** section (with human-readable labels like `` `systick_init` ← "Return 1" (#2) ``, split into pre-seeded vs inserted-during-the-run), and the pool is the **Artifact census** section.
