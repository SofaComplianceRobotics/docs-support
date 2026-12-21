# SOFA Robotics API

## Sofa.ImGui

Sofa.ImGui is a Python module that provides Python bindings for the SOFA Robotics GUI. 
It allows users to set up the GUI from their SOFA Python scene.
It is divided into several submodules, each corresponding to a specific window or functionality within the GUI.

Usage:
```python
    import Sofa.ImGui as MyGui

    # Add a TCP target to pilot from the Move, Program or IO windows.
    MyGui.addTCPTarget(label, constraint, min, max, group, help, minRotation, maxRotation)
    MyGui.addActuator(label, constraint, min, max, group, help)

    # Add a data to the Plotting window of the GUI. It will be displayed in a subplot.
    MyGui.PlottingWindow.addData("MydataLabel", data)
```

### addAccessoryFeature

```python
def addAccessoryFeature(accessoryLabel: str,
                        featureLabel: str,
                        data: typing.Any,
                        min: typing.Any = None,
                        max: typing.Any = None,
                        type: str = 'double') -> None
```

Add an accessory (e.g. gripper) feature (e.g. opening) to the Move and IO windows.

**Arguments**:

- `accessoryLabel` _str_ - The label for the accessory.
- `featureLabel` _str_ - The label for the feature.
- `data` _object_ - The data associated with the feature.
- `min` _object, optional_ - The minimum value for the feature. Default is None.
- `max` _object, optional_ - The maximum value for the feature. Default is None.
- `type` _str, optional_ - The type of the feature. Default is "double".

### addActuator

```python
def addActuator(label: str,
                constraint: Sofa.SoftRobots.SoftRobotsBaseConstraint,
                min: typing.Any,
                max: typing.Any,
                group: str = '',
                help: str = '') -> None
```

Add an actuator to pilot from the Move and IO windows.

**Arguments**:

- `label` _str_ - The label for the actuator.
- `constraint` _SoftRobotsBaseConstraint_ - The constraint associated with the actuator.
- `min` _object_ - The minimum value for the actuator.
- `max` _object_ - The maximum value for the actuator.
- `group` _str, optional_ - The group to which the actuator belongs. Default is an empty string.
- `help` _str, optional_ - Help text for the actuator. Default is an empty string.

### addTCPTarget

```python
def addTCPTarget(
        label: str,
        constraint: Sofa.SoftRobots.SoftRobotsBaseConstraint,
        min: typing.Any,
        max: typing.Any,
        group: str = '',
        help: str = '',
        minRotation: typing.SupportsFloat = -6.283185307179586,
        maxRotation: typing.SupportsFloat = 6.283185307179586) -> None
```

Add a TCP target to pilot from the Move, Program or IO windows.
From the `constraint` parameter, the TCP and its target are automatically retrieved from the SoftRobotsBaseConstraint component's parameters.

**Example**:

```python
# Definition of the target to follow for the TCP. It is controllable from the GUI (_i.e._ Move, IO or Program windows).
target = modelling.addChild('Target')
target.addObject('EulerImplicitIntegrationScheme', firstOrder=True)
target.addObject('CGLinearSolver', iterations=50, tolerance=1e-10, threshold=1e-10)
target.addObject('MechanicalObject', template='Rigid3',
                    position=[0, -150, 0, 0, 0, 0, 1],
                    showObject=True, showObjectScale=20)
[...]

# Definition of the TCP effector.
effector.addObject('PositionEffector', 
                    template='Rigid3', indices=[0],
                    effectorGoal=target.getMechanicalState().position.linkpath)

# Add the TCP target to the GUI.
Sofa.ImGui.addTCPTarget(label="TCP Target", 
                        constraint=effector.PositionEffector, 
                        min=-40, max=40)

```
  

**Arguments**:

- `label` _str_ - The label for the TCP target.
- `constraint` _SoftRobotsBaseConstraint_ - The constraint associated with the TCP. For example, PositionEffector or BarycentricCenterEffector.
- `min` _object_ - Maximum distance allowed below the initial value on x, y and z axis.
- `max` _object_ - Maximum distance allowed above the initial value on x, y and z axis.
- `group` _str, optional_ - The group to which the TCP taraget belongs to. Default is an empty string.
- `help` _str, optional_ - Help text for the TCP target. Default is an empty string.
- `minRotation` _float, optional_ - The minimum rotation value for the TCP targer. Default is -2 * pi.
- `maxRotation` _float, optional_ - The maximum rotation value for the TCP target. Default is 2 * pi.

### clearAccessoryFeatures

```python
def clearAccessoryFeatures() -> None
```

Clear all added accessory features.

### clearActuators

```python
def clearActuators() -> None
```

Clear all added actuators.

### clearTCPTargets

```python
def clearTCPTargets() -> None
```

Clear all added TCPTargets.

### getRobotConnectionToggle

```python
def getRobotConnectionToggle() -> bool
```

Get the value of the GUI simulation/robot connection toggle.

**Returns**:

- `bool` - The current value of the robot connection toggle.

### setIPController

```python
def setIPController(
        arg0: Sofa.Core.Node, arg1: Sofa.Core.Node,
        arg2: Sofa.SofaConstraintSolver.ConstraintSolverImpl) -> None
```

:::info[DEPRECATED]

Use `Sofa.ImGui.setInverseProblemSolver`, `Sofa.ImGui.addTCPTarget`, and `Sofa.ImGui.addActuator` instead.

:::

**Arguments**:

- `TCPTargetNode` _Node_ - The target node for the TCP.
- `TCPNode` _Node_ - The node representing the TCP.
- `solver` _ConstraintSolverImpl_ - The constraint solver to be used.

### setInverseProblemSolver

```python
def setInverseProblemSolver(
        solver: Sofa.SofaConstraintSolver.ConstraintSolverImpl) -> None
```

Set the inverse problem solver for piloting TCP from the GUI.

**Arguments**:

- `solver` _ConstraintSolverImpl_ - The inverse problem solver to be set.

### setRobotConnectionToggle

```python
def setRobotConnectionToggle(arg0: bool) -> None
```

Set the value of the GUI simulation/robot connection toggle.

**Arguments**:

- `value` _bool_ - The value to set for the robot connection toggle.

## Sofa.ImGui.IOWindow.Output



### addData

```python
def addData(label: str,
            data: typing.Any,
            min: typing.Any = None,
            max: typing.Any = None,
            group: str = '',
            help: str = '',
            type: str = 'double') -> None
```

Add a data to publish from the IO window.

**Arguments**:

- `label` _str_ - The label for the data.
- `data` _object_ - The data to be published.
- `min` _object, optional_ - The minimum value for the data. Default is None.
- `max` _object, optional_ - The maximum value for the data. Default is None.
- `group` _str, optional_ - The group to which the data belongs. Default is an empty string.
- `help` _str, optional_ - Help text for the data. Default is an empty string.
- `type` _str, optional_ - The type of the data. Default is "double".

## Sofa.ImGui.IOWindow.Input



### addData

```python
def addData(label: str,
            data: typing.Any,
            min: typing.Any = None,
            max: typing.Any = None,
            group: str = '',
            help: str = '',
            type: str = 'double') -> None
```

Add a data to subscribe to in the IO window.

**Arguments**:

- `label` _str_ - The label for the data.
- `data` _object_ - The data to be subscribed to.
- `min` _object, optional_ - The minimum value for the data. Default is None.
- `max` _object, optional_ - The maximum value for the data. Default is None.
- `group` _str, optional_ - The group to which the data belongs. Default is an empty string.
- `help` _str, optional_ - Help text for the data. Default is an empty string.
- `type` _str, optional_ - The type of the data. Default is "double".

## Sofa.ImGui.IOWindow

The IOWindow is a window in the GUI that allows to share data with an external software. This sub-module allows users to add data that can be subscribed to or published from the IOWindow.

    Usage:
    ```python
        import Sofa.ImGui as MyGui

        # Add a data to subscribe to in the IO window.
        MyGui.IOWindow.Input.addData(label1, data1)

        # Add a data to publish from the IO window.
        MyGui.IOWindow.Output.addData(label2, data2)

        # Add a data to subscribe to and publish from the IO window.
        MyGui.IOWindow.addData(label3, data3)
    ```

### addData

```python
def addData(label: str,
            data: typing.Any,
            min: typing.Any = None,
            max: typing.Any = None,
            group: str = '',
            help: str = '',
            type: str = 'double') -> None
```

Add a data to subscribe to and publish from the IO window.

**Arguments**:

- `label` _str_ - The label for the data.
- `data` _object_ - The data to be subscribed to and published from.
- `min` _object, optional_ - The minimum value for the data. Default is None.
- `max` _object, optional_ - The maximum value for the data. Default is None.
- `group` _str, optional_ - The group to which the data belongs. Default is an empty string.
- `help` _str, optional_ - Help text for the data. Default is an empty string.
- `type` _str, optional_ - The type of the data. Default is "double".

### addSubscribableData

```python
def addSubscribableData(label: str,
                        data: typing.Any,
                        min: typing.Any = None,
                        max: typing.Any = None,
                        group: str = '',
                        help: str = '',
                        type: str = 'double') -> None
```

:::info[DEPRECATED]

Use `IOWindow.Input.addData` instead.

:::

Add a data to subscribe to in the IO window.

**Arguments**:

- `label` _str_ - The label for the data.
- `data` _object_ - The data to be subscribed to.
- `min` _object, optional_ - The minimum value for the data. Default is None.
- `max` _object, optional_ - The maximum value for the data. Default is None.
- `group` _str, optional_ - The group to which the data belongs. Default is an empty string.
- `help` _str, optional_ - Help text for the data. Default is an empty string.
- `type` _str, optional_ - The type of the data. Default is "double".

## Sofa.ImGui.MyRobotWindow.Information



### addData

```python
def addData(label: str,
            data: typing.Any,
            group: str = '',
            help: str = '') -> None
```

Add information to the MyRobot window.

**Arguments**:

- `label` _str_ - The label displayed for the information.
- `data` _object_ - The information value to display (read only).
- `group` _str_ - The group in which the information is displayed. Default is an empty string.
- `help` _str_ - Help text associated with the information. Default is an empty string.

## Sofa.ImGui.MyRobotWindow.Connection



### getSelectedPort

```python
def getSelectedPort() -> str
```

Get the port currently selected in the MyRobot window.

**Returns**:

- `str` - The selected port name.

### registerAvailablePortsCallback

```python
def registerAvailablePortsCallback(arg0: typing.Any, arg1: str) -> None
```

Register an object method that returns the available connection ports.
The method is called when updateAvailablePorts() is invoked.

**Arguments**:

- `instance` _object_ - The object containing the callback method.
- `callbackName` _str_ - The name of the method that returns a list of port names.

### updateAvailablePorts

```python
def updateAvailablePorts() -> None
```

Update the connection window with the ports returned by the registered callback.

## Sofa.ImGui.MyRobotWindow.Settings



### addData

```python
def addData(label: str,
            data: typing.Any,
            min: typing.Any = None,
            max: typing.Any = None,
            group: str = '',
            help: str = '',
            type: str = 'double') -> None
```

Add a setting to the MyRobot window.

**Arguments**:

- `label` _str_ - The label displayed for the setting.
- `data` _object_ - The setting value.
- `min` _object, optional_ - The minimum allowed value. Defaults to None.
- `max` _object, optional_ - The maximum allowed value. Defaults to None.
- `group` _str, optional_ - The group in which the setting is displayed. Default is empty.
- `help` _str, optional_ - Help text associated with the setting. Defaults to an empty string.
- `type` _str, optional_ - The type of the setting, such as "double", "int", or "string". Defaults to "double".

## Sofa.ImGui.MyRobotWindow

The MyRobotWindow is a window in the GUI that allows to display and monitor the robot information and settings.
 This sub-module allows to set up this window.

 Usage:
 ```python
     import Sofa.ImGui as MyGui

     # Add an information to the MyRobot window of the GUI.
     MyGui.MyRobotWindow.Information.addData(description, data, group, help)

     # Add a setting to the MyRobot window of the GUI.
     MyGui.MyRobotWindow.Settings.addData(description, data, min, max, group, help, type)
 ```

### addInformation

```python
def addInformation(arg0: str, arg1: typing.Any) -> None
```

:::info[DEPRECATED]

Use `Sofa.ImGui.MyRobotWindow.Information.addData` instead.

:::

Add an information to the MyRobot window of the GUI.

**Arguments**:

- `description` _str_ - Description of the information that will be displayed on the GUI.
- `data` _object_ - The data to be displayed. It can be a list, a numpy array, or any other iterable object.

### addInformationInGroup

```python
def addInformationInGroup(arg0: str, arg1: typing.Any, arg2: str) -> None
```

:::info[DEPRECATED]

Use `MyRobotWindow.Information.addData` instead.

:::

Add an information to the MyRobot window under the specified group.

**Arguments**:

- `description` _str_ - Description of the information that will be displayed.
- `data` _object_ - The data to be displayed.
- `group` _str_ - The group in which the information will be displayed.

### addSetting

```python
def addSetting(arg0: str, arg1: typing.Any, arg2: typing.Any,
               arg3: typing.Any) -> None
```

:::info[DEPRECATED]

Use `MyRobotWindow.Settings.addData` instead.

:::

Add a setting to the MyRobot window.

**Arguments**:

- `description` _str_ - Description of the setting that will be displayed.
- `data` _object_ - The setting value.
- `min` _object_ - The minimum allowed value.
- `max` _object_ - The maximum allowed value.

### addSettingInGroup

```python
def addSettingInGroup(arg0: str, arg1: typing.Any, arg2: typing.Any,
                      arg3: typing.Any, arg4: str) -> None
```

:::info[DEPRECATED]

Use `MyRobotWindow.Settings.addData` instead.

:::

Add a setting to the MyRobot window under the specified group.

**Arguments**:

- `description` _str_ - Description of the setting that will be displayed.
- `data` _object_ - The setting value.
- `min` _object_ - The minimum allowed value.
- `max` _object_ - The maximum allowed value.
- `group` _str_ - The group in which the setting will be displayed.

### getSelectedPort

```python
def getSelectedPort() -> str
```

:::info[DEPRECATED]

Use `MyRobotWindow.Connection.getSelectedPort` instead.

:::

Get the port currently selected in the MyRobot window.

**Returns**:

- `str` - The selected port name.

### listAvailablePortsCallback

```python
def listAvailablePortsCallback(arg0: typing.Any, arg1: str) -> None
```

:::info[DEPRECATED]

Use `MyRobotWindow.Connection.registerAvailablePortsCallback` instead.

:::

Register an object method that returns the available connection ports.
The method is called when the available ports are updated.

**Arguments**:

- `instance` _object_ - The object containing the callback method.
- `callbackName` _str_ - The name of the method that returns a list of port names.

### updateAvailablePorts

```python
def updateAvailablePorts() -> None
```

:::info[DEPRECATED]

Use `MyRobotWindow.Connection.updateAvailablePorts` instead.

:::

Update the connection window with the ports returned by the registered callback.

## Sofa.ImGui.DashboardWindow

The DashboardWindow is a window in the GUI that allows users to display and monitor data. This sub-module allows to set up this window.

Usage:
```python
    import Sofa.ImGui as MyGui

    # Add data to the DashboardWindow.
    MyGui.DashboardWindow.addData(label, data, min, max, group, help, type)
```

### addData

```python
def addData(label: str,
            data: typing.Any,
            min: typing.Any = None,
            max: typing.Any = None,
            group: str = '',
            help: str = '',
            type: str = 'double') -> None
```

Add data to the DashboardWindow.

**Arguments**:

- `label` _str_ - The label for the data.
- `data` _object_ - The data to be added. It can be of various types such as int, float, list, etc.
- `min` _object, optional_ - The minimum value for the data. Default is None.
- `max` _object, optional_ - The maximum value for the data. Default is None.
- `group` _str, optional_ - The group to which the data belongs. Default is an empty string.
- `help` _str, optional_ - Help text for the data. Default is an empty string.
- `type` _str, optional_ - The type of the data. Default is "double".

## Sofa.ImGui.MoveWindow

:::info[DEPRECATED]

MoveWindow is deprecated and will be removed in future versions. 
Use `Sofa.ImGui.addTCPTarget`, `Sofa.ImGui.addActuator`, and `Sofa.ImGui.addAccessoryFeature` instead.

:::

 The MoveWindow is a window in the GUI that allows to pilot the robot using sliders.

Usage:
```python
    import Sofa.ImGui as MyGui

    # Set the description displayed on the GUI for the TCP and actuators.
    MyGui.MoveWindow.setTCPDescription(positionDescription, rotationDescription)
    MyGui.MoveWindow.setActuatorsDescription(description)

    # Set the sliders limits for the TCP and actuators.
    MyGui.MoveWindow.setTCPLimits(minPosition, maxPosition, minOrientation, maxOrientation)
    MyGui.MoveWindow.setActuatorsLimits(min, max)

    # Set the actuators to be displayed on the GUI.
    MyGui.MoveWindow.setActuators(actuatorsData, indicesInProblem, valueType)

    # Add an accessory (e.g. gripper) to the Move window.
    MyGui.MoveWindow.addAccessory(description, data, min, max)
```

### addAccessory

```python
def addAccessory(arg0: str, arg1: Sofa.Core.Data, arg2: typing.SupportsFloat,
                 arg3: typing.SupportsFloat) -> None
```

:::info[DEPRECATED]

Use `Sofa.ImGui.addAccessoryFeature` instead.

:::

Add an accessory (e.g. gripper) to the Move, Program or IO windows.

**Arguments**:

- `description` _str_ - The label of the feature.
- `data` _BaseData_ - The data associated with the feature.
- `min` _float_ - The minimum value for the feature.
- `max` _float_ - The maximum value for the feature.

### setActuatorLimits

```python
def setActuatorLimits(arg0: typing.SupportsInt, arg1: typing.SupportsFloat,
                      arg2: typing.SupportsFloat) -> None
```

:::info[DEPRECATED]

Use `Sofa.ImGui.addActuator` instead.

:::

Set the sliders limits for the actuator number 'id'.

**Arguments**:

- `id` _int_ - The index of the actuator to set the limits for.
- `min` _float_ - Minimum value for the actuator sliders.
- `max` _float_ - Maximum value for the actuator sliders.

### setActuators

```python
def setActuators(arg0: collections.abc.Sequence[Sofa.Core.Data],
                 arg1: collections.abc.Sequence[typing.SupportsInt],
                 arg2: str) -> None
```

:::info[DEPRECATED]

Use `Sofa.ImGui.addActuator` instead.

:::

Set the actuators to be displayed on the GUI.

**Arguments**:

- `actuatorsData` _list of BaseData_ - The list of actuators data to be displayed on the GUI.
- `indicesInProblem` _list of int_ - The list of indices of the actuators in the problem.
- `valueType` _str_ - The type of the actuator values (e.g., "double", "float", etc.).

### setActuatorsDescription

```python
def setActuatorsDescription(arg0: str) -> None
```

:::info[DEPRECATED]

Use `Sofa.ImGui.addActuator` instead.

:::

Set the description displayed on the GUI.
Use this to display the right info and unit.

**Arguments**:

- `description` _str_ - Description of the actuator that will be displayed on the GUI.

### setActuatorsLimits

```python
def setActuatorsLimits(arg0: typing.SupportsFloat,
                       arg1: typing.SupportsFloat) -> None
```

:::info[DEPRECATED]

Use `Sofa.ImGui.addActuator` instead.

:::

Set the sliders limits for the actuator number 'id'.

**Arguments**:

- `min` _float_ - Minimum value for the actuator sliders.
- `max` _float_ - Maximum value for the actuator sliders.

### setTCPDescription

```python
def setTCPDescription(arg0: str, arg1: str) -> None
```

:::info[DEPRECATED]

Use `Sofa.ImGui.addTCPTarget` instead.

:::

Set the description displayed on the GUI(positionDescription, rotationDescription).
Use this to display the right unit.

**Arguments**:

- `positionDescription` _str_ - Description of the TCP position that will be displayed on the GUI.

### setTCPLimits

```python
def setTCPLimits(arg0: typing.SupportsFloat, arg1: typing.SupportsFloat,
                 arg2: typing.SupportsFloat,
                 arg3: typing.SupportsFloat) -> None
```

:::info[DEPRECATED]

Use `Sofa.ImGui.addTCPTarget` instead.

:::

Set the sliders limits for the TCP.

**Arguments**:

- `minPosition` _float_ - Maximum distance allowed below the initial value on x, y and z axis.
- `maxPosition` _float_ - Maximum distance allowed above the initial value on x, y and z axis.
- `minOrientation` _float_ - Minimum value for the TCP sliders.
- `maxOrientation` _float_ - Maximum value for the TCP sliders.

## Sofa.ImGui.SimulationState

:::warning[REMOVED]

SimulationState submodule has been removed.
See the documentation for the corresponding Sofa.ImGui module adapted to your needs. 

:::

### addData

```python
def addData(arg0: str, arg1: str, arg2: typing.Any) -> None
```

:::warning[REMOVED]

SimulationState submodule has been removed.
See the documentation for the corresponding Sofa.ImGui module adapted to your needs. 

:::

## Sofa.ImGui.ProgramWindow

The ProgramWindow is a window in the GUI that allows to program the robot and simulation data in general. This sub-module allows to set up this window.

Usage:
```python
import Sofa.ImGui
Sofa.ImGui.ProgramWindow.addGripper(gripperData, minClosingDistance, maxOpeningDistance)
Sofa.ImGui.ProgramWindow.setProgramFilename(filename)
```

### addGripper

```python
def addGripper(data: Sofa.Core.Data, minClosingDistance: typing.SupportsFloat,
               maxClosingDistance: typing.SupportsFloat) -> None
```

Add the pick and place actions to the ProgramWindow.

**Arguments**:

- `data` _BaseData_ - The data representing the gripper's distance.
- `minClosingDistance` _float_ - The minimum closing distance of the gripper.
- `maxOpeningDistance` _float_ - The maximum opening distance of the gripper.

### importProgram

```python
def importProgram(arg0: str) -> None
```

:::info[DEPRECATED]

Use `ProgramWindow.setProgramFilename` instead.

:::

Import a program from the specified filename.

**Arguments**:

- `filename` _str_ - The filename of the program to import.

### setProgramFilename

```python
def setProgramFilename(filename: str) -> None
```

Set the program filename to import.

**Arguments**:

- `filename` _str_ - The filename of the program to import.

## Sofa.ImGui.PlottingWindow

The PlottingWindow is a window in the GUI that allows to plot data over simulation time.
This sub-module allows to set up the window.

Usage:
```python
    import Sofa.ImGui

    # Add a data to the Plotting window of the GUI. It will be displayed in a subplot.
    Sofa.ImGui.PlottingWindow.addData("MydataLabel", data)

    # Add a data in the subplot with index 1 of the Plotting window of the GUI.
    Sofa.ImGui.PlottingWindow.addData("MydataLabel", data, subplotIndex=1)
```

### addData

```python
def addData(label: str,
            data: typing.Any,
            type: str = 'double',
            subplotIndex: typing.SupportsInt = 0) -> None
```

Add data to the Plotting window of the GUI

**Arguments**:

- `label` _str_ - The label for the data.
- `data` _object_ - The data to be plotted. It can be a list, a numpy array, or any other iterable object. In case of a list, only the first element is plotted.
- `type` _str, optional_ - The type of the data. It can be "double", "int", or "string". Default is "double".
- `subplotIndex` _int, optional_ - The index of the subplot where the data will be plotted. Default is 0.

