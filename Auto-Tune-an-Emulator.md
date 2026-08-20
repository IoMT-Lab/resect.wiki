Create a project and let auto-tune improve the emulator round by round: it runs synthesis, asks the LLM for changes, applies them, and runs again. Mechanical steps only.

## 1. Set up the project (same as the first tutorial)

Follow steps 1–5 of **[[Synthesize Your First Emulator]]**:

1. Copy the `.elf` and `.repl` into `workdir/my-device/` on the host.
2. Launch the GUI (`scripts/run_gui.sh` or `scripts/run_vnc.sh`).
3. LIBRARY → **New** → fill the "New Emulator" dialog → **Create**.
4. **File → Save Emulator**, navigating the dialog to `/workdir/my-device/`.
5. Wait until the SYNTHESIZE tab label un-dims.

**The save step is required here.** The Auto-tune button stays disabled on an unsaved project (its tooltip says "Save the project first so snapshots can persist.").

## 2. Start auto-tune

1. On the **SYNTHESIZE** tab, click **Auto-tune** (next to Run Synthesis).
2. The "Auto-tune configuration" dialog opens. For a first session, leave everything at its default:
   - **Review each round** (on) — pause each round so you can accept/reject the LLM's proposed changes. Turn off to let it run unattended.
   - **Warm-start rounds** (off) — leave off; each round is an independent, comparable run.
   - **Max LLM rounds** (5) — hard cap on rounds after the baseline.
   - **Max recommendations per round** (10) — cap on proposed changes per round.
   - **Stagnant-round limit** (2) — how many no-progress rounds before it stops early.
   - **Snapshot cap** (100) — how many round snapshots the project keeps.
   - **LLM context window (rounds)** (3) — how many recent rounds the LLM sees.
   - **Optimization target** (No explicit target) — optionally bias toward one metric.
3. Click **Start auto-tune**.

## 3. What you'll see during the session

The center pane becomes one scrollable column of three cards:

- **AUTO-TUNE** (top) — the live panel. Its status line walks through `baseline synthesis` → `LLM thinking (round 1)` → `synthesizing round 1` → … A monospace strip accumulates one line per finished round. A **Cancel** button is available throughout.
- **AUTO-TUNE SESSION** — a chart of Fidelity / Coverage fidelity / Coverage across rounds, summary stats (SYNTHESIS TIME, HOOK SELECTION, HOOK GENERATION, ADVISOR, FIRST STOP), and an expandable per-round list with **BEST** / **REVERTED** badges.
- **ROUND N OF M — SYNTHESIZING… / COMPLETE** — the familiar synthesis report for the round currently running or just finished.

**If "Review each round" is on**, the panel pauses at `review round N` showing the LLM's recommendations:

1. Each row has icon buttons (hover for the tooltip): **Accept** ✓, **Reject** ✕, **Edit** ✎. Rows default to accepted. **Accept all** / **Reject all** act on the whole batch.
2. Click **Apply and continue** to run the round with your choices — or **Stop auto-tune** to end the session.

## 4. When it stops

The panel's headline tells you why: "Session complete — LLM has no further recommendations.", "Session ended — max rounds reached.", "Session ended — coverage stopped improving.", etc., plus the final round number. Click **Close** to dismiss the panel. The session view (chart + rounds) stays on the SYNTHESIZE tab and comes back if you reopen the project later.

The session always ends holding its **best** round's configuration, not necessarily the last one — the per-round list marks which round that was.

## 5. Where the output went

On the host, next to your `.emu`:

```
workdir/my-device/
├── my-device.emu
├── manifests/                      ← one JSON per synthesis run
└── autotune_reports/
    └── 2026-08-20T15-02-11.482913/ ← one folder per session
        ├── round_00.md             ← baseline, human-readable
        ├── round_00_manifest.json
        ├── round_01.md
        ├── round_01_manifest.json
        ├── round_01_trace.txt      ← the full LLM prompt/response
        └── summary.md              ← the whole session on one page
```

Start with `summary.md`, then the per-round files. **[[Reading the Run Manifest]]** explains every number.
