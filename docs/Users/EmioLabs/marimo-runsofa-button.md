---
title: Marimo
sidebar_position: 5
---

import marimo_emio from './img/marimo-emio.png';

# Create a "Run SOFA" button in a Marimo notebook

This page shows how to add a button to a [Marimo](https://marimo.io) notebook that launches a SOFA Robotics simulation, the same way the `#runsofa-button` does inside Emio Labs.

It combines two things:

- Marimo's `mo.ui.run_button`, which triggers cell execution on click.
- The documented way to run SOFA Robotics outside Emio Labs: [SOFA Robotics w/o Emio Labs](https://docs-support.compliance-robotics.com/docs/next/Developers/sofa-robotics-without-emio-labs/).

> **Note:** the Compliance Robotics docs do not describe a Marimo integration. This page is an adaptation of the documented `runSofa` command line and environment setup. Test it on your installation before publishing it.

## How it relates to Emio Labs

Inside an Emio Labs lab (Markdown), a SOFA button is written as:

```markdown
#runsofa-button(file="assets/labs/<LAB_NAME>/MY_SCENE.py",
                pyargs=["MY_ARGUMENT_1", "MY_ARGUMENT_2"])
```

Emio Labs launches the scene with the SOFA Robotics GUI and replaces paths starting with `assets/` by the absolute path to the assets folder. In Marimo, nothing does this for you, so the notebook has to:

1. Point to the SOFA Robotics directory shipped with Emio Labs.
2. Build the environment variables `runSofa` needs.
3. Start `runSofa -l SofaPython3,SofaImGui <scene>` when the button is clicked.

## Prerequisites

- Emio Labs installed with an **installer** (`.deb`, `.msi`, `.dmg`) or extracted from the **`.zip`** archive, in a permanent location. Portable formats (`.AppImage`, portable `.exe`, `.app`) are not supported because they run from a temporary directory.
- Marimo installed in your own Python environment (`pip install marimo`).
- Marimo running **on the same machine you sit at**, with a desktop session. `runSofa` opens a GUI window on the machine where the notebook kernel runs, so it will not display from a remote server or a browser-only (WASM) notebook.

Locate the SOFA Robotics directory (`PATH_TO_SOFA_ROBOTICS_DIR`), which is `PATH_TO_EMIO_LABS/resources/sofa`. 

## The notebook

Try out the `run_sofa_button.py` (a Marimo notebook) provided in this [GitHub repository](https://github.com/SofaComplianceRobotics/Marimo.Emio). Edit it with `marimo edit run_sofa_button.py`. The first cell sets the paths to your Emio Labs installation and the scene you want to run. The last cell creates a button that launches the scene with SOFA Robotics.

<img className="centered" src={marimo_emio} width="50%" alt="marimo emio"/>

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `FileNotFoundError` on `runSofa` | `SOFA_ROOT` is wrong. It must be `PATH_TO_EMIO_LABS/resources/sofa`, and `bin/runSofa` must exist. |
| Window never appears | Marimo runs on a remote machine or without a display. Run Marimo locally. |
| `ModuleNotFoundError: emio` in the scene | `ASSETS` is missing from `PYTHONPATH`, or points to the wrong version folder. |
| Python errors mentioning `PYTHONHOME` | The environment was applied to the notebook process instead of the subprocess. Keep it in `env=` only. |
| Works with the installer but not the portable app | Portable formats are not supported: they run from a temporary directory. |

