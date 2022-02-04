## Setting up PC

First of all, you must place a computer and insert the appropriate components. You can find more information [here](https://ocdoc.cil.li/tutorial).

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/oc_tut_1.PNG)

## Connect Controller

The next step is to connect a [controller](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Signal-Controller) to the computer so that the corresponding signal can be controlled. The controller can either be placed directly next the PC or connected with a cable. Now the controller must be linked to a signal. You can find out how to do this [here](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Linking-Tool).

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/oc_tut_2.PNG) (controller with outdated texture)

## First Contact
Once you have placed and connected everything, you can type `lua` in the console to open the Lua interpreter. You can get out of this at any time with CTRL+D.

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/oc_tut_3.PNG)

Very important, each command must be preceded by `component.signalcontroller.`

***

```lua
component.signalcontroller.hasLink()
```
```java
Output: boolean
```
With this command you can check whether the signal is correctly linked.

***

```lua
component.signalcontroller.getSignalType()
```
```java
Output: string
```
With this command you can display the signal type of the linked signal.

***

```lua
component.signalcontroller.getSupportedSignalTypes()
```
```java
Output: table{string, int <type>}
```

With this command you can display which signal types you can control. It is recommended to save this table as a variable. For example like this:

```lua
types = component.signalcontroller.getSupportedSignalTypes()
```

***

```lua
component.signalcontroller.getSignalState(int <type>)
```
```java
Output: int <state>
```
```lua
Example: component.signalcontroller.getSignalState(types.zs3) -> 1
```
With this command, you can output which signal aspect displays the signal as an integer.

*** 

```lua
component.signalcontroller.changeSignal(int <type>, int <state>)
```
```java
Output: boolean
```
```lua
Example: component.signalcontroller.changeSignal(types.zs3,1)
```
With this command you can finally adjust the signal. Here we use the saved table from above and enter `types` at the first position. Now you have to enter a dot `.` followed by the part of the signal you want to change. With `component.signalcontroller.getSupportedSignalTypes()` you can view the list of supported signal types/parts. In our expample we want to change the zs3 part. Behind the `,` you enter an integer for the signal state. I recommended the trial and errror-method to find out which is the correct integer to insert.
A boolean is output whether it has been adjusted or not.

***

```lua
component.signalcontroller.address
```
```java
Output: string
```
With this command you can display the address of the controller.

## Own Program

If you want to run the signals via some kind of signal box, it is a good idea to write your own programme. You can find more information [here](https://ocdoc.cil.li/tutorial). And you can find examples of programmes in our [code samples](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Code-Examples). These are only simple examples and not fully functional signal boxes.