---
title: Marimo
sidebar_position: 5
---

import marimo_emio from './img/marimo-emio.png';

# Create a "Run SOFA" button in a Marimo notebook

This page shows how to add a button to a [Marimo](https://marimo.io) notebook that launches a SOFA Robotics simulation, the same way the `#runsofa-button` does inside Emio Labs.

It essentially applies the documented way to run SOFA Robotics outside Emio Labs: [SOFA Robotics w/o Emio Labs](https://docs-support.compliance-robotics.com/docs/next/Developers/sofa-robotics-without-emio-labs/).


## How it relates to Emio Labs

Inside an Emio Labs lab (Markdown), a SOFA button is written as:

```markdown
#runsofa-button(file="assets/labs/<LAB_NAME>/MY_SCENE.py",
                pyargs=["MY_ARGUMENT_1", "MY_ARGUMENT_2"])
```

Emio Labs launches the scene with the SOFA Robotics GUI and replaces paths starting with `assets/` by the absolute path to the assets folder. In Marimo, nothing does this for you, so the notebook has to:

1. Point to the SOFA Robotics directory shipped with Emio Labs.
2. Add the Emio Labs `assets` folder to the `PYTHONPATH`.
2. Build the environment variables `runSofa` needs.
3. Start `runSofa -l SofaPython3,SofaImGui <scene>` when the button is clicked.

## Prerequisites

- Emio Labs installed with an **installer** (`.deb`, `.msi`, `.dmg`) or extracted from the **`.zip`** archive, in a permanent location. Portable formats (`.AppImage`, portable `.exe`, `.app`) are not supported because they run from a temporary directory.
- Marimo installed in your own Python environment (`pip install marimo`).
- Marimo running **on the same machine you sit at**, with a desktop session. `runSofa` opens a GUI window on the machine where the notebook kernel runs, so it will not display from a remote server or a browser-only (WASM) notebook.

## The notebook
Try out the `run_sofa_button.py` marimo notebook provided in this [GitHub repository](https://github.com/SofaComplianceRobotics/Marimo.Emio). Edit it with `marimo edit run_sofa_button.py`. The first cell sets the paths to your Emio Labs installation and the scene you want to run.

To enable the "Run SOFA" button"
1. Locate the path to your Emio Labs and copy it.
2. In the setup cell, set the `PATH_TO_EMIO_LABS` to the previously copied Emio Labs location.
3. Run all the cells.

You will then be able to select the SOFA scene you want to run in a first file picker, then a second file picker allows you to add directories to add to the `PYTHONPATH`. 

For example:
1. Select the `~/emio-labs/<emiolabs-version>/assets/labs/introduction.py` file in the first file picker.
2. Select the `~/emio-labs/<emiolabs-version>/assets` folder in the second file picker. 
3. Click on the "Run SOFA" button.

<img className="centered" src={marimo_emio} width="80%" alt="marimo emio"/>
<figcaption>Example of set up to launch the _introduction_ lab of Emio Labs from marimo.</figcaption>

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `FileNotFoundError` on `runSofa` | `SOFA_ROOT` is wrong. It must be `PATH_TO_EMIO_LABS/resources/sofa`, and `bin/runSofa` must exist. |
| Window never appears | Marimo runs on a remote machine or without a display. Run Marimo locally. |
| `ModuleNotFoundError: emio` in the scene | You forgot to select the assets folder of Emio Labs in the second file picker. |
| Python errors mentioning `PYTHONHOME` | The environment was applied to the notebook process instead of the subprocess. Keep it in `env=` only. |
| Works with the installer but not the portable app | Portable formats are not supported: they run from a temporary directory. |

