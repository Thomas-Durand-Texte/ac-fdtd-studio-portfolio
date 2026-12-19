# ac-fdtd studio: a desktop front end for a 3D acoustic FDTD solver

A desktop app for **building, running and listening to wave-based room-acoustic simulations**. You draw a room and its obstacles, place sources and virtual microphones, and run the solve on a backend the app picks for you. You then watch the pressure field propagate and read the impulse responses and frequency-response functions it produces. All the physics comes from the open-source solver [`ac-fdtd`](https://github.com/Thomas-Durand-Texte/ac-fdtd). The studio adds no acoustics of its own: it is the editor, the run manager and the analysis bench around that solver.

This repository is the **portfolio write-up**: what the studio does, screenshots, and the auralisation demo built on the same solver. The studio's source code is private.

> **▶ Listen to it in the browser: [auralisation demo](https://ac-fdtd-auralisation-web.thomas-durandtexte.workers.dev/)**. Pick a room, a wall absorption and a listening position, and hear a dry sample through a simulated impulse response, in mono or binaural.
>
> **▶ The solver: [`ac-fdtd`](https://github.com/Thomas-Durand-Texte/ac-fdtd)** (open source). Staggered-grid acoustic FDTD in 2D and 3D, with NumPy, PyTorch and compiled C backends.
>
> **▶ Video: the studio from scene to FRF** · _[placeholder: the 1–2 min screen recording is still to be made]_.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/01-room-editor-dark.png">
    <img src="media/01-room-editor.png" width="900" alt="The studio's scene editor: a room with a source and microphones">
  </picture>
</p>

<sub>**The scene editor.** The room, its wall absorption, the source and the virtual microphones, all edited as an element tree beside the 3D view. The grid the solver will actually use is shown with the simulated room size, which is a whole number of cells and not exactly the size typed in.</sub>

---

## What it does

- **Scene editing in 2D and 3D.** A box room with **per-wall absorption**, each wall rigid, absorbing (α) or open (a CFS-CPML layer, in 2D). In 2D, interior obstacles: box, disc, ellipse, wall, pipe, arc, polyline and a **Helmholtz resonator** with a movable neck. Obstacles can be rotated, grouped and given their own absorption. Geometry snaps to the grid, and the app warns about walls thinner than a cell and sources inside a solid.
- **Sources.** Several named sources, each a point, a disk or a **loudspeaker** (cone + optional dome) driving volume, velocity or pressure. Excitations: a flat band-limited impulse (best for FRFs), a Hann-windowed **tone burst**, or a steady **sine** to watch a resonator ring. A waveform and spectrum preview shows each one.
- **Backend auto-selection with a cost estimate.** Before a run, the app estimates memory and wall-clock time from measured throughput on the target machine, then picks C fp32, PyTorch (MPS/CPU/CUDA) or NumPy. A 3D room without air absorption runs on the pressure-only C kernel, about 5× faster and with half the memory. A memory guard suggests a lower maximum frequency when a scene would not fit. The choice and its reason are shown, and you can always override them.
- **Live field and replay.** The field streams to the UI while it computes, as binary `float32` frames over a WebSocket. It is kept in a memory-budgeted history so you can scrub, step and replay the propagation afterwards.
- **Results.** Raw receiver signals in time and frequency. **Impulse responses** and **FRFs**, source→mic and mic→mic, as many as you like per run, with 1/N-octave smoothing, dB/linear and log/linear axes, and zero-padding. Results are marked out of date when the scene changes after the run.
- **Projects.** A `.acsim` package (TOML, human-readable and commented by hand if you like) with autosave, crash recovery and schema migrations. A managed library plus a recent-projects list.

## Screenshots

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/02-field-dark.png">
    <img src="media/02-field.png" width="900" alt="The pressure field during a run">
  </picture>
</p>

<sub>**The field during a run.** A horizontal slice through the source, about 9 ms after the impulse: the direct wavefront and its first reflections off two walls, with the replay transport below.</sub>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/run-field-dark.gif">
    <img src="media/run-field.gif" width="720" alt="Replay of the pressure field, from the source pulse to a diffuse field">
  </picture>
</p>

<sub>**Replay.** The first ~30 ms at half speed: the pulse leaves the source, reflects off the walls and becomes a diffuse field.</sub>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/03-frf-ir-dark.png">
    <img src="media/03-frf-ir.png" width="900" alt="Impulse response and frequency-response plots">
  </picture>
</p>

<sub>**Results.** The impulse response at mic 1 (left) and the source→mic frequency-response functions of both microphones, 1/3-octave smoothed (right), computed after the run from the recorded signals.</sub>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/04-backend-dark.png">
    <img src="media/04-backend.png" width="500" alt="Backend selection and cost estimate">
  </picture>
</p>

<sub>**Before the run.** The grid size, the memory and time estimate, and the backend the app chose, with the reason.</sub>

## The auralisation demo

A separate static web page built on the same solver, made to be **listened to**: [ac-fdtd-auralisation-web.thomas-durandtexte.workers.dev](https://ac-fdtd-auralisation-web.thomas-durandtexte.workers.dev/).

- **Eleven simulated scenes.** An office, a classroom and a hall-like box, each with live, medium and dry walls, plus the classroom with and without a 2 m rigid screen, so the A/B comparison plays its acoustic shadow. Three listening positions in each. Each scene is one 3D run of the pressure-only C kernel, computed offline.
- **First-order Ambisonics from the grid.** Each listening position records pressure and six particle-velocity probes around the cell. Pressure gives W, and −ρc times the cell-centred, time-aligned velocity gives X, Y and Z, with no microphone model or encoding filter. A test checks the result against the analytic monopole: within 5 % in magnitude and 0.1 time step in alignment.
- **In the browser.** WebAudio convolves a dry sample (or your own file) with the impulse response, in mono or **binaural**. Binaural uses eight virtual loudspeakers and a spherical-head model, with a head-turn slider. The page also has an A/B comparison, the decay curve, a T30 / EDT / C50 / C80 table and a wavefront snapshot.
- **Checked against theory.** Measured T30 follows the Sabine estimate, for example 2.1 s against 2.3 s in the live hall. The direct sound's direction in B-format matches the geometric azimuth within a few degrees at every position.
- **Upper band.** The simulation stops at a few kHz (2 to 4 kHz, set per room), because the cost grows as the fourth power of frequency. Above a crossover the page adds image sources of the box and a statistical tail, level-matched to the simulation in the overlap band; with the screen, the image paths bend round its edges with a diffraction loss. A toggle plays the simulation alone for comparison.
- **Stated limits.** The walls are frequency-flat and the simulation has no air absorption (the upper band does). The binaural rendering uses a spherical head, not a measured HRTF.

## How it is built

- **Engine:** [`ac-fdtd`](https://github.com/Thomas-Durand-Texte/ac-fdtd), vendored at a recorded commit behind a single adapter module. When the studio needs something new from the solver (masked rigid and absorbing boundaries, prescribed sources, the scalar kernel's CPML), it is added to the solver, tested there, and then vendored into the studio.
- **Backend:** Python, FastAPI, Pydantic v2, NumPy/SciPy, in a `pywebview` desktop window.
- **Frontend:** React + TypeScript (strict), react-three-fiber for the 3D view, a canvas heatmap for the field, uPlot for the plots.

## License

Text and screenshots: **CC-BY 4.0** (see [LICENSE](LICENSE)). The solver [`ac-fdtd`](https://github.com/Thomas-Durand-Texte/ac-fdtd) is licensed separately in its own repository.
