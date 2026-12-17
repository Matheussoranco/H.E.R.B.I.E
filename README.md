# H.E.R.B.I.E.

**H**umanoid **E**mbodied **R**obotics **B**enchmark & **I**ntegration **E**nvironment

---

## What this repository is

H.E.R.B.I.E. is a personal research workspace for experimenting with the **RoboParty RP1** humanoid platform. It exists to:

- Track local modifications, experiments, and integration work on top of the RP1 upstream stack
- Serve as a controlled environment for firmware, control, and learning experiments
- Document the delta between upstream RP1 and the experimental variants explored here

**This is not the upstream RP1 repository.** The canonical sources live at:

- Hardware: https://github.com/Roboparty/rp1_hardware
- Firmware: https://github.com/Roboparty/RP1_firmware
- Description (URDF/MJCF): https://github.com/Roboparty/RP1_description
- Deployment SDK: https://github.com/Roboparty/roboparty_deploy
- Training workspace: https://github.com/Roboparty/roboparty_train

---

## Delta over RP1 upstream

| Area | Upstream | H.E.R.B.I.E. (this repo) |
|------|----------|--------------------------|
| **Hardware** | `rp1_hardware` (mechanical, electronics, Gerbers, BOMs) | Local modifications to CAD, PCB layouts, or assembly SOPs — tracked here as patches or forks |
| **Firmware** | `RP1_firmware` (Linux BSP, USB-CAN bridge, low-level SDK) | Experimental firmware branches, custom board bring-up, driver modifications |
| **Robot models** | `RP1_description` (URDF, MJCF, meshes) | Modified kinematics, collision meshes, sensor frames for specific experiments |
| **Control/Deploy** | `roboparty_deploy` (C++/Python SDK, imu/motor/inference/camera modules) | Custom control loops, integration with external planners, sim-to-real pipelines |
| **Learning** | `roboparty_train` (Isaac Lab, AMP, BeyondMimic, Parkour) | Modified reward functions, curriculum changes, new task definitions |

**Nothing in this repository replaces upstream.** Changes intended for upstream should be contributed there via PRs. This repo holds only the experimental delta that is not yet (or not intended to be) upstreamed.

---

## Repository structure

```
H.E.R.B.I.E/
├── .gitignore          # Ignores upstream vendored dirs, build artifacts, OS/IDE junk
├── LICENSE             # GPL-3.0 (inherited from upstream RP1)
├── README.md           # This file
├── README.zh-CN.md     # Chinese translation (upstream)
├── CITATION.cff        # Citation metadata (upstream)
├── assets/             # Documentation images (upstream)
├── experiments/        # Local experiments (added by this repo)
│   ├── firmware/       # Firmware modifications
│   ├── hardware/       # Hardware modifications
│   ├── control/        # Control/learning experiments
│   └── sim/            # Simulation configs
└── docs/               # Local documentation, design notes
```

> **Note:** The directories `RP1_firmware-main/` and `RP1_hardware-main/` are **explicitly ignored** (see `.gitignore`). They are upstream source trees vendored locally for reference and build purposes. Do not commit them. If you need to track upstream at a specific commit, use a submodule or document the commit hash in `docs/upstream-versions.md`.

---

## License

The RoboParty RP1 platform is released under **GPL-3.0** (see `LICENSE`). This repository inherits that license for all upstream-derived content.

Original contributions in this repository (experiments, modifications, documentation under `experiments/` and `docs/`) are also licensed under **GPL-3.0** unless otherwise stated in a file header.

> **Important:** The GPL-3.0 copyleft applies to the entire work when combined. If you distribute binaries built from this repository (including modified firmware or hardware designs), you must provide the corresponding source under GPL-3.0 terms.

---

## Getting started

Upstream setup instructions are maintained in each sub-repository. Start there:

1. **Hardware build:** See `rp1_hardware` repository for mechanical/electrical fabrication
2. **Firmware build:** See `RP1_firmware` for BSP and SDK compilation
3. **Simulation:** See `RP1_description` + `roboparty_train` for Isaac Lab / Mujoco
4. **Deployment:** See `roboparty_deploy` for on-robot SDK usage

For local experiments in this repo, see `experiments/README.md` (to be created per experiment).

---

## Citation

If you use the RP1 platform in your research, cite the upstream:

```bibtex
@misc{roboparty2026rp1,
  title        = {{RP1}: An OpenSource Full-Stack Platform for Agentic Humanoids},
  author       = {{RoboParty}},
  year         = {2026},
  howpublished = {\url{https://github.com/Roboparty/RP1}}
}
```

For work specific to H.E.R.B.I.E. experimental modifications, cite this repository directly.

---

## Contact

Maintainer: **Matheus Soranço** (matheussoranco@gmail.com)

This is a personal research workspace. Issues and PRs are not accepted here — contribute to the relevant upstream RoboParty repository instead.