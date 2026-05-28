![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/controller.PNG)

The **signal controller** is a block that can be used to control ***one*** signal. You can [link](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Linking-Tool) only one signal to a signal controller, but you can link multiple controllers to one signal.

If you want to implement more complex control of the signals, the [signalbox/interlocking](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Signalbox) is a better solution.

The signal controller provides several modes to control a signal:
* [Manual Mode](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Signal-Controller#mode-manual)
* [Redstone Mode](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Signal-Controller#mode-redstone)
* [Redstone Input Mode](https://github.com/MrTroble/Open-Signals/wiki/Signal-Controller#mode-redstone-input)

The mode can be set in the upper part of the GUI.

---

<details>
<summary> <h2>Mode: Manual</h2> </summary>

With manual mode, you can change signal parts individually directly through the GUI.

![Manual Mode](https://raw.githubusercontent.com/Jeronimo97/OpenSignalsWebAssets/main/assets/signalcontroller.png)

</details>

---

<details>
<summary> <h2>Mode: Redstone</h2> </summary>

In the Redstone mode you have the possibility to enable a more complex control of the signals. You can create different profiles for this purpose. In the respective profile you individually set the signal aspects that are to be shown when the profile is active.

You can load several profiles with one signal controller by leading redstone signals from different directions to the signal controller block.

There are Down, Up, North, South, West and East.

You can then set per side of the block the profile to be loaded when the Redstone is active and the profile to be loaded when the Redstone is inactive.

You select the respective side on the very right side of the GUI next to the preview and at the bottom you can then load the profiles there accordingly.

**<ins>TIP:</ins>** You can also link multiple controllers with one signal.

![](https://raw.githubusercontent.com/Jeronimo97/OpenSignalsWebAssets/main/assets/controller_redstonemode.png)

</details>

---

<details>
<summary> <h2>Mode: Redstone Input (Advanced)</h2> </summary>

With the Redstone Input Mode, a profile can be loaded by an external redstone signal, similar to the [Redstone Mode](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Signal-Controller#mode-redstone). It is given by a linked [Redstone Input Block](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Input) or [Combined Redstone Input Block](https://github.com/MrTroble/Open-Signals/wiki/Combined-Redstone-Input). This external Redstone signal can be used to load one profile. This profile must be configured in the Redstone Mode tab.

**<ins>TIP:</ins>** You can also link multiple controllers with one signal.

**<ins>NOTE:</ins>** The system was intended for self-blocking signals by using two redstone inputs and two controllers. One redstone input at the affected signal, which sets it to stop when the train passes over it and one redstone input at the next signal, which sets the affected signal to drive again when the train passes over it.

</details>