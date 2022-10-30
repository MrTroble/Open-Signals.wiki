![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/controller.PNG)

The **controller** is a block that can be used to control signals. There are several possibilities for this. On the one hand, the [linked](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Linking-Tool) signal can be changed [manually](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Signal-Controller#mode-manual) via the GUI in the controller block, via a [script](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Signal-Controller#mode-scripting) in OpenComputers or with [Redstone](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Signal-Controller#mode-redstone) input.

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/controller_world.png)

## Mode: Manual

In the manual mode, you can adjust the signal by clicking on the controller block. Then a GUI opens and by selecting the individual elements the signal can be adjusted. On the right side you can see a preview of the signal.

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/controller_manual.png)

1. You can change between manual mode and redstone mode. OpenComputers integration is always available.

2. You can adjust the signals aspects.

3. You can see a preview of the signal. You can change preview mode with rightclick.

## Mode: Redstone

In the redstone mode, you can control a signal via sided redstone signal to the controller.

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/controller_redstone.png)



1. You can change between manual mode and redstone mode. OpenComputers integration is always available.

2. You can change the active profile.

The Redstone mode is profile-based. You can define the signal aspect for different profiles.

3. You can adjust the signal for the current profile.

4. Here you can change the active side of controller (down, up, north, south, west and east).

5. Here you can select the profile to be displayed when Redstone is On or Off for the selected side.

6. Here you get a preview of the signal.

This makes it theoretically possible to define 12 profiles and use them simultaneously.

## Mode: [MUX](https://en.wikipedia.org/wiki/Multiplexer)

Currently not availabe

## Mode: Scripting

In order to use the scripting mode, the controller must be connected to a computer. Scripting mode also works when the controller is set to manual.

See more information at [Open Computers Tutorial](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Open-Computers-Tutorial).