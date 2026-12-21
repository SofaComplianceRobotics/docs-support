# GUI User Manual

import sofa_robotics from './img/program.gif';
import lightmode from './img/gui-light-mode.png';
import darkmode from './img/gui-dark-mode.png';
import movewindow from './img/gui-move-window.png';
import movepad from './img/gui-move-pad.png';
import programwindow from './img/program-window.png';
import myrobotwindow from './img/gui-myrobot-window.png';
import plottingwindow from './img/gui-plotting-window.png';
import dashboardwindow from './img/gui-dashboard-window.png';
import simulationbutton from './img/gui-simulation-button.png';
import viewportbuttons from './img/gui-viewport-buttons.png';
import blockoptions from './img/gui-program-block-options.png';
import moveblock from './img/gui-move-block.png';
import waitblock from './img/gui-wait-block.png';
import pickblock from './img/gui-pick-block.png';
import placeblock from './img/gui-place-block.png';
import customblock from './img/gui-custom-block.png';
import interblocks from './img/gui-inter-blocks.png';
import trackmenu from './img/gui-track-menu.png';
import workbenches from './img/gui-workbenches.png';

export const BLOCK_SIZE = 15

Learn how to use the graphical user interface (GUI) for SOFA Robotics, designed to facilitate the programming and control of your robot simulations.

<img className="centered" src={sofa_robotics} alt="Programming Emio in SOFA Robotics" width="80%"/>
<figcaption>The **SOFA Robotics** GUI.</figcaption>

:::note[about]
[SOFA](https://www.sofa-framework.org/) is an open-source framework designed for interactive mechanical simulations, with a strong focus on bio-mechanics and robotics. It provides advanced constitutive models and algorithms for efficiently computing both soft and rigid body dynamics. SOFA supports linear and non-linear elastic models, offers both explicit and implicit integration schemes, and includes traditional linear solvers.

At Compliance Robotics, we have developed a dedicated graphical user interface (GUI) for SOFA, tailored specifically for robotics applications. This open-source software enables you to control and program your robot with ease. You can download SOFA Robotics directly from [this page](https://github.com/SofaComplianceRobotics/SofaRobotics.CI/releases).
:::

## GUI Overview

The software consists of three main components: a simulation **3D viewport**, where you can visualize the simulated robot, **workbenches**, and a series of **windows** that provide various functionalities.

### Overview of the Workbenches

**Workbenches** can be considered as a set of windows giving access to functionalities specially grouped for a certain task. There are three workbenches:

1. **Scene Editor** - For building and editing the scene.
2. **Simulation Mode** - For running the simulation.
3. **Live Control** - For connecting to and controlling the real robot with the finalized scene.

<img className="centered" src={workbenches} alt="Workbenches" width="35%"/>
<figcaption>Workbenches</figcaption>

### Overview of the Windows

The **windows** offer various functionalities, enabling you to program or directly control your robot.

- **Viewport:** The 3D view of the simulation.  
- **Move:** Directly control your robot using sliders for the tool center point’s (TCP) target or motor adjustments. 
- **My Robot:** View information about the robot and adjust settings.  
- **Program:** Create a program for your robot  
- **Plotting:** Display simulation data in graphical form.  
- **Dashboard:** Display and monitor simulation data.
- **Log:** Display the log of the simulation.   
- **Input/Output (wip):** Pilot your robot or create your program using inputs from external software.  
- **Scene Graph**: View the scene graph of the simulation.  

:::tip
Saving the project for the current simulation (`SIMULATION_FILENAME.crproj` file) will save the layout of the windows and workbenches, among other things. You can save the project using **File > Save (Ctrl+S)**.
:::

### Overview of the Viewport

The viewport displays:

- The 3D view of the simulated robot.
- The TCP target is visualized as a frame (blue, red, and green).
- **Play/Pause/Step/Reload** the simulation using the buttons at the top center of the 3D view.
- The *combo box*, near the *play/pause/step/reload* buttons, choose which window controls the TCP target:
    - Move (via sliders or a pad)
    - Input/Output (wip: via an external software)
    - Program (via way-points)

To change what is displayed in the viewport, from the main bar, go to **View>Show**. 

### Controlling the Real Robot

The *Simulation/Robot* switch button toggles the connection between the simulation and the real robot. In *Simulation* mode, the robot remains stationary. It's advisable to use this mode to test your programs before operating the actual robot.

<img className="centered" src={simulationbutton} alt="Simulation/Robot switch button" width="15%"/>
<figcaption>Simulation/Robot switch button</figcaption>

### Light / Dark Mode

Switch the GUI between dark and light mode using the *sun*/*moon* button at the top right of the GUI.

<div style={{display: "flex"}}>
<div>
    <img className="centered" src={darkmode} alt="GUI in dark mode" width="95%"/>
    <figcaption>Dark mode</figcaption>
</div>
<div>
    <img className="centered" src={lightmode} alt="GUI in light mode" width="95%"/>
    <figcaption>Dark mode</figcaption>
</div>
</div>

## Windows

### Move Window

<div style={{display: "flex"}}>
<div style={{flex: "1 1 0%"}}>
The Move Window allows you to directly control your robot in real-time using sliders (in global or local frame). There are typically two control modes available:

- **Effector Control:** Control the position and orientation of the robot's end-effector (TCP) using six sliders for X, Y, Z positions and Roll, Pitch, Yaw rotations.
- **Motor Control:** Directly control individual motor angles of the robot using dedicated sliders for each angle.

This window is particularly useful for:

- Exploring the workspace of the robot
- Testing specific positions that can be saved as waypoints in your program
</div>
<div style={{flex: "0 0 40%"}}>
    <img className="centered" src={movewindow} alt="Move Window" width="100%"/>
    <figcaption>Move Window</figcaption>
</div>
</div>

<div style={{display: "flex"}}>
<div style={{flex: "1 1 0%"}}>
You can also control the TCP target position using the *Move Pad* widget.

To control the target in a plane, 
- grab the knob and drag it into the pad
- press the left `Ctrl` keyboard key, to switch control to the third axis.
</div>
<div style={{flex: "0 0 40%"}}>
    <img className="centered" src={movepad} alt="Move Window" width="100%"/>
    <figcaption>Pad in Move Window</figcaption>
</div>
</div>

### My Robot Window

<div style={{display: "flex"}}>
<div style={{flex: "1 1 0%"}}>
The *My Robot Window* displays essential information about your robot and allows you to adjust various settings. What can be seen and modified is defined inside the simulation scene file.

Key features include:
- **Port Selection**: Select the port to which to connect and see the connection status. This means you can have multiple Emios connected to your computer.
- **Robot Information:** View technical specifications
- **Settings Configuration:** Adjust operational parameters such as maximum speed and acceleration
</div>
<div style={{flex: "0 0 40%"}}>
    <img className="centered" src={myrobotwindow} alt="My Robot Window" width="100%"/>
    <figcaption>My Robot Window</figcaption>
</div>
</div>

### Program Window

<img className="centered" src={programwindow} alt="Program Window" width="100%"/>
<figcaption>Program Window</figcaption>

This window is used to program the robot. It is organized around a timeline. To program the robot (digital twin or real), add actions blocks to tracks.

The *Program Window* top bar contains the following buttons (from left to right):

- **Import**: Import a program (.crprog file) to the software
- **Export**: Export a program
- **Restart**: Restart the program
- **Display Blocks** based on simulation time or not 
- **Draw the trajectory**
- **Repeat**: Repeat the entire program from start to end
- **Reverse**: Loop the entire program, going forward and backward

When the *Draw trajectory* button is toggled, you can highlight the section of the trajectory corresponding to a specific *Move Action Block* by hovering over the block with your mouse.

#### Program Blocks
There are several blocks to compose your program:

- **Action** blocks:
    - *Move*: Define a waypoint for the TCP target
    - *Wait*: Add a pause to your program
    - *Pick*: When equipped with a gripper, program the closing of the gripper
    - *Place*: Program the opening of the gripper
    - *Custom*: Create a custom block for any data in the simulation 

All blocks have a contextual menu with utility actions:
- *Add Before/After*: inserts a block before or after the block
- *Duplicate*: ducplicates a block after
- *Replace*: turns the block into another block type 
- *Swap*: swaps between either the block before or after
- *Overwrite*: overwrites the position of the waypoint with the current position in the move window (only available with Move block)
- *Delete*: deletes the block

You can also insert a block or swap blocks thanks to the inter-blocks buttons (see image below) that appear when hovering between two blocks.

<div style={{display: "flex", alignItems: 'flex-end', justifyContent: 'space-evenly'}}>
<div >
<img className="centered" src={blockoptions} style={{maxHeight:BLOCK_SIZE*1.3+'vh', minHeight:'50px'}}  alt="Example of a contextual menu for the Move block"/>
<figcaption>Example of a contextual menu for the Move block</figcaption>
</div>
<div>
<img className="centered" src={interblocks} style={{maxHeight:BLOCK_SIZE+'vh', minHeight:'50px'}} alt="image of the two buttons to swp and insert a block between two blocks" />
<figcaption>Example of the inter-block action buttons</figcaption>
</div>
</div>

##### Move Action Block

<div style={{display: "flex"}}>
<div style={{flex: "1 1 0%"}}>
The *Move* block adds a waypoint to the target's trajectory.

The *Move* block contains the following values:
- *duration*: duration in seconds for this block to reach the waypoint's position. Setting the duration will change the speed accordingly.
- *speed*: speed at which the target will move towards the waypoint. The unit depends on the scene unit. Setting the speed will change the duration accordingly.
- *wp.pos*: sets the waypoint position toward the target will move
- *wp.rot*: the waypoint rotation toward the target will move. Only available if the simulation allows it

If you use the *Move Window* to place the effector at a desired position and then add a *Move Action Block* to the track, it serves two purposes. First, it's an excellent way to test if the desired position is within the robot's working space. Second, this position will be used to initialize the *Move Action Block*. 

You can always adjust the *waypoint* position directly on the *block*. Additionally, you can modify the duration of the motion or its speed.
</div>
<div style={{flex: "0 0 40%"}}>
<img className="centered" src={moveblock} style={{maxHeight:BLOCK_SIZE+'vh', minHeight:'100px', objectFit: 'contain'}} alt="Image of a Move block with the duration, speed, position and rotation values."/>
<figcaption>Move block</figcaption>
</div>
</div>

##### Wait Action Block

<div style={{display: "flex"}}>
<div style={{flex: "1 1 0%"}}>
The *Wait* block pauses the trajectory for a given duration, set in seconds.
</div>
<div style={{flex: "0 0 40%"}}>
<img className="centered" src={waitblock} style={{maxHeight:BLOCK_SIZE+'vh', minHeight:'100px', objectFit: 'contain'}} />
<figcaption>Wait block</figcaption>
</div>
</div>

##### Pick and Place Action Blocks
<div style={{display: "flex"}}>
<div style={{flex: "1 1 0%"}}>
The *Pick* and *Place* blocks control the gripper's opening distance and so is only available if the simulation has a gripper.
Basically, these blocks are the same except that the release toggle is active in the case of the *Place* block. 
This means that the you can transform a *Pick* block into a *Place* one by activating  the *reease* toggle and vice-versa.

They both have the same values:
- *duration*: the duration for the opening or closing in seconds
- *distances*: the closing and opening gripper distance in your scene unit
- *release*: toggle to activate the release of the gripper, meaning apply the opening distance (right value)
</div>
<div style={{flex: "0 0 40%"}}>
<div className="centered" style={{display:'flex', justifyContent: 'center', flexDirection: 'row'}}>
    <img src={pickblock} style={{maxHeight:BLOCK_SIZE*1.02  +'vh', minHeight:'100px', objectFit: 'contain'}}/>
    <img src={placeblock} style={{maxHeight:BLOCK_SIZE+'vh', minHeight:'100px', objectFit: 'contain'}}/>
</div>
<figcaption>Pick/place blocks</figcaption>
</div>
</div>

##### Custom Action Block

<div style={{display: "flex"}}>
<div style={{flex: "1 1 0%"}}>
The *Custom* block allows you to program any simulation data. Just drag and drop the data you want to control from the *Scene Graph Window* into the *Custom Block*. You can then set the value of this data at the beginning and end of the block, given a duration.

</div>
<div style={{flex: "0 0 30%"}}>
<img className="centered" src={customblock} style={{maxHeight:BLOCK_SIZE+'vh', minHeight:'100px', objectFit: 'contain'}} />
<figcaption>Custom block</figcaption>
</div>
</div>


### Plotting Window

The Plotting Window provides powerful data visualization capabilities for analyzing simulation data in real-time. The available data are defined in the simulation scene file.

Key features include:

- **Real-time Plotting:** View live data from the simulation as it runs
- **Multiple Data Types:** Plot various parameters including:
    - Joint angles and velocities
    - Forces and torques
- **Customization Options:** Adjust plot settings such as:
    - Time window
    - Axis ranges
    - Data sampling rate
- **Data Export:** Save plot data for further analysis in external software

This tool is particularly useful for:

- Analyzing robot movement patterns
- Verifying program execution
- Debugging unexpected behavior

<img className="centered" src={plottingwindow} alt="Plotting Window" width="100%"/>
<figcaption>Plotting Window</figcaption>

### Dashboard Window

The Dashboard Window lets you monitor simulation data by creating a customizable dashboard. Add any data, of any type, from the Scene Graph Window. Dashboard layouts can be saved and reused in future sessions.

You can configure a dashboard in a Python script or directly in the GUI. To add data in the GUI, drag and drop items from the Scene Graph Window into the Dashboard Window, then save the project (ctrl+s) to persist the configuration.

<img className="centered" src={dashboardwindow} alt="Dashboard Window" width="60%"/>
<figcaption>Dashboard Window</figcaption>

### Input/Output Window (WIP)

:::warning
This window is under development. For now there are no suppor for ROS or any communication protocol.
:::

The Input/Output Window allows you to interface the simulation with external software. Using communication libraries like ROS (Robot Operating System), you can send data directly to control the robot's behavior.

This integration enables:

- Real-time control of the robot from external applications
- Data exchange between the simulation and other robotics software
- Implementation of custom control algorithms developed in other environments

The window provides options to configure the communication settings and monitor the data flow between the simulation and external software.
