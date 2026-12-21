---
title: Release - SOFA Robotics v26.12
description: We are happy to announce **SOFA Robotics v26.12**
authors:
  - hanaerateau
  - eulaliecoevoet
tags: [v26.12, release, SOFA Robotics]
hide_table_of_contents: false
date: 2026-12-30T10:00
---

import local_frame from './2026-12-release/img/local-frame.gif'
import multi_tracks from './2026-12-release/img/multi-track.png'
import dashboard_window from './2026-12-release/img/gui-dashboard-window.png'

We are happy to announce **SOFA Robotics v26.12**, distributed with **Emio Labs v26.12** but [not only](https://github.com/SofaComplianceRobotics/SofaRobotics.CI/releases)!

## Highlights

### ✨ Pilot your Robot in the Local Frame

From the Move Window, you can now choose to pilot your robot in the local frame of the robot. This allows you to move your robot in the direction of its end effector, which can be more intuitive than moving it in the global frame.

<img className="centered" src={local_frame} width="80%" style={{boxShadow:"rgba(149, 157, 165, 0.2) 0px 8px 24px"}}/>  

### ✨ Multi Tracks in the Program Window

You can now create multiple tracks in the Program Window. This allows you to program parallel operations like opening a gripper while moving the robot. If you want Emio to throw objects it is now possible ! 

<img className="centered" src={multi_tracks} width="100%" style={{boxShadow:"rgba(149, 157, 165, 0.2) 0px 8px 24px"}}/>

<!--truncate-->

### ✨ New Window: Dashboard

We have created a new window called **Dashboard**. It allows you to display and monitor simulation data. You can add any data from the Scene Graph Window, and save your layout for the next sessions. Add as many data as you want, of any type, and create your own dashboard to monitor your simulation. You can setup your Dashboard from the Python script, or directly from the GUI. In the GUI, drag and drop the data you want to monitor from the Scene Graph Window to the Dashboard Window. More information can be found in the [Users>SOFARobotics>Dashboard](https://docs-support.compliance-robotics.com/docs/v26.12/Users/SOFARobotics/GUI-user-manual/#dashboard-window) page of the documentation or the [Developers>Python API>Sofa Robotics](https://docs-support.compliance-robotics.com/docs/v26.12/Developers/PythonAPI/doc-Sofa-ImGui/) page.

<img className="centered" src={dashboard_window} width="80%" style={{boxShadow:"rgba(149, 157, 165, 0.2) 0px 8px 24px"}}/>

## Other changes

The modifier blocks have been removed from the Program Window.

### Enhancements
- We have revamped the Python bindings and generated headers that you can import in your IDE allowing autocompletion. Documentation for the bindings is now available on our website.  
- In the Plotting Window, you can now save the subplot setup (ctrl+s) or specify the subplot index of your data directly from your Python script.
- In the Log Window, you can now filter the messages by level. This allows you to focus on the messages that are important to you. 

### New features
- You can drag and drop data between windows. 
- In the Program Window, we introduce a new block called **Custom Block**. It allows you to program any simulation data. Simply add the block to the Program Window, drag and drop the data you want to program (ex: from the Scene Graph Window), and set the desired value changes. 
- In the Program Window, you can now scale all the block's duration, or set the speed of all the Move blocks. 

### Bug fixes
- In the Program Window, we have improved the interpolation of the quaternion of the Move block. The interpolation uses now the shortest path between two quaternions, which avoids unexpected rotations.
- In the Move Window, we have fixed the issue where the sliders of the orientation section flip. 
- We fixed the GUI docks size initalization on XWayland. 
- In the Program Window, we fixed a bug that could update the simulation time with the program time. This allows the Plotting Window to work correctly while a program is running.
- In the Potting Window, it is now possible to plot two data with the same label. 
