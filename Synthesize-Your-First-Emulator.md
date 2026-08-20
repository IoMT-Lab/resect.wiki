Create a new project from a firmware ELF and run one synthesis. Mechanical steps only.

**You need:** a firmware `.elf`, a Renode platform description `.repl`, and the Resect Docker stack installed (`scripts/install.sh`). If you don't have firmware handy, the repo ships an example pair in `workdir/example/` (`aya_ppg.elf`, `stm32wb05_empty.repl`).

## 1. Put the firmware where Resect can see it

The app runs inside a container. The only host folder it can see is the repo's `workdir/`, which is mounted at `/workdir` inside the container. File pickers in the app browse the **container's** filesystem, so anything outside `workdir/` is invisible to them.

On the host:

```bash
cd <your resect checkout>
mkdir -p workdir/my-device
cp /path/to/firmware.elf /path/to/platform.repl workdir/my-device/
```

Inside the app these will appear as `/workdir/my-device/firmware.elf` and `/workdir/my-device/platform.repl`.

## 2. Launch the GUI

From the repo root, either:

- `scripts/run_gui.sh` — the app opens as a window on your desktop, or
- `scripts/run_vnc.sh` — the app runs headless; connect a VNC client to `localhost:5900`.

The app opens on the **LIBRARY** tab. The tab strip across the top reads: LIBRARY · CALL GRAPH · COMMS · SYNTHESIZE · PUBLISH. (Tabs whose prerequisites aren't met are dimmed but still clickable.)

## 3. Create the project

1. On the LIBRARY tab, find the **CREATE NEW EMULATOR** card and click **New**.
2. In the "New Emulator" dialog:
   - **Emulator Name** — replace "Untitled Emulator" with your project's name.
   - **Firmware ELF File** — click **Select**, navigate to `/workdir/my-device/`, pick your `.elf`.
   - **Platform File (.repl)** — click **Select**, pick your `.repl`.
3. Click **Create**.

The project is now open (marked `UNSAVED`), and call-graph extraction starts automatically in the background — you do not need to visit the CALL GRAPH tab.

## 4. Save the project into the workdir folder

1. Open the **File** menu → **Save Emulator**. (Use the menu click — the Ctrl+S shown next to it is informational only.)
2. **Important:** the save dialog opens in `/static_home/call_graph_viewer/projects`, which is a container-private volume. **Navigate to `/workdir/my-device/` instead** and save there — that way the project file and everything synthesis writes next to it (manifests, reports) appear on your host under `workdir/my-device/`.
3. Name it (e.g. `my-device`) and save. The `.emu` extension is added automatically.

The `UNSAVED` badge disappears and a "Saved: …" message confirms the path.

## 5. Wait for the call graph, then go to SYNTHESIZE

Watch the tab strip: the **SYNTHESIZE** label un-dims when the call graph has finished extracting (a few seconds to a couple of minutes depending on firmware size). If you click Run Synthesis too early you'll get a "Firmware not processed. Ensure the call graph has loaded." error — just wait and try again.

Click the **SYNTHESIZE** tab.

- Left rail: the run configuration — **Start From**, **Stop At**, **Memory Map**, **Pause on unhandled**. Leave all of these at their defaults for a first run.
- Center: the pre-synthesis review card (Ready / Hook candidates / Needs discovery) and the **Run Synthesis** button.

## 6. Run synthesis

1. Click **Run Synthesis**.
   - If a dialog titled "No Memory Map" appears, click **Continue Anyway**.
   - If a dialog titled "Emulation Mode" appears (only on re-runs of a project that already has hooks), click **Synthesize**.
2. While it runs you'll see a countdown ring (each attempt gets a 30-second observation window), a status line, and live **Iteration** / **Hooks applied** / **Current** rows. A **Stop** button cancels.
3. When it finishes, the header reads **SYNTHESIS COMPLETE** (or SYNTHESIS FAILED) above a report with the fidelity headline, coverage, and the substituted-functions list. **Run Again** re-runs; **Save** persists the resolved hooks onto the project.

## 7. Where the output went

On the host, next to your `.emu` file:

```
workdir/my-device/
├── my-device.emu
└── manifests/
    └── 2026-08-20T14-31-05.123456.json   ← one per run, named by timestamp
```

That JSON is the run manifest — every number in the on-screen report and more. See **[[Reading the Run Manifest]]** for how to interpret it.
