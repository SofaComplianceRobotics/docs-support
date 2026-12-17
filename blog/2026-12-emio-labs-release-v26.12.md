---
title: Release - Emio Labs v26.12
description: We are happy to announce **Emio Labs v26.12**
authors:
  - hanaerateau
  - eulaliecoevoet
tags: [v26.12, release, Emio Labs]
hide_table_of_contents: false
date: 2026-12-30T10:00
---

import emio_marimo from './2026-12-release/img/marimo-emio.png'

We are happy to announce **Emio Labs v26.12**!

No important changes have been made in this release. 

## Highlights

### ✨ MacOS

Since v25.12, Emio Labs was not compatible with MacOS. We are happy to announce that Emio Labs is now compatible with MacOS again. You can now run Emio Labs on your MacOS machine without any issues.


### ✨ Marimo

We have created a [GitHub repository](https://github.com/SofaComplianceRobotics/Marimo.Emio) to show how to create a "Run SOFA" button in a Marimo notebook. This button allows you to launch a SOFA Robotics simulation from a Marimo notebook, similar to the `#runsofa-button` in Emio Labs.

More information can be found in the [Users>EmioLabs>Marimo](https://docs-support.compliance-robotics.com/docs/v26.12/Users/EmioLabs/marimo-runsofa-button/) page of the documentation.

<img className="centered" src={emio_marimo} width="80%" style={{boxShadow:"rgba(149, 157, 165, 0.2) 0px 8px 24px"}}/>  

<!--truncate--> 

## Other Changes

We removed the dependency to Tkinter for the calibration of the camera which simplifies the installation of Emio Labs on MacOS and Linux.
