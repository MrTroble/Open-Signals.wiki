# Configure signalbox
Once you have drawn the signalbox layout, you can go back to Usage mode.

First you have to link the signals and redstone IO in the world with the signalbox using the [Linking Tool](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Linking-Tool) or [Multi Linking Tool](https://github.com/MrTroble/Open-Signals/wiki/Multi-Linking-Tool). So that the signalbox knows which blocks are assigned to it. You can find all linked blocks in the 'Linking' list.

Next, all signals and redstone IO already linked in the world must be associated with the corresponding elements in the signalbox. To tell the signalbox where which signal is located.  In addition, further settings like
* [slow-speed]()
* [redstone output (switches etc)]()
* [redstone input (blocking & resetting)]()
* [subsidiary signals (Zs signals)]()

can then be adjusted.

The settings are all stored in so-called nodes. Each tile has such a node and has different settings depending on the elements of the tile.

In general, all settings must always be defined on a route so that they apply to it. A route always contains all the tiles between the start and destination signals, but not the start and destination signals themselves.

## Associate signals
To associate a signal, right-click on the respective signal. Then the sidebar opens on the right. There you select **Configure**. A new window opens.

![Sidebar](https://raw.githubusercontent.com/Jeronimo97/OpenSignalsWebAssets/main/assets/signalbox_config_sidebar.png)

Then go to the signal in the GUI and select the correct signal in the dropdown menu. (There is also a search function there). This is done for all signals.

It is also possible to leave some signals unlinked, especially when it comes to exiting or entering a signalbox area, as so-called auxiliary or dummy signals.

![Config signal](https://raw.githubusercontent.com/Jeronimo97/OpenSignalsWebAssets/main/assets/signalbox_config_signal.png)

## Speed

If you want to indicate a speed (slow speed), you have to right-click on a path element between two signals and select 'Configure' in the sidebar. The route element directly on the signal is not in the pathway and therefore does not work!

There you can set the 'Speed' value that should be displayed by the signals.

![Config speed](https://raw.githubusercontent.com/Jeronimo97/OpenSignalsWebAssets/main/assets/signalbox_config_speed.png)

## Subsidiary signals (Zs signals)

## Redstone Outputs (switches)

## Redstone Inputs (Blocking & Resetting)

***

But it is not enough to simply link the signal or redstone IO to the signalbox block. You have to associate the parts to the desired elements in the signal box overlay in order to work correctly. To link the signals in the world with those in the signal box, you have to right-click on the corresponding box in normal mode. Then a view with all elements in these boxes will open.

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/signalbox_setting_parts.PNG)

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/signalbox_setting_parts1.PNG)


If you have a signal, you have to select the right signal from the list. In the list were all parts which are conncted to the block. It is best to give each signal an individual name (custom name) to be able to distinguish them.

If you want to limit the speed on a route (and this should then be displayed accordingly on the signal), a route element must be selected between the two signals. 

With [redstone output](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Output) it is possible to change switches (points). Or you can place a [redstone output](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Output) right next to a [signal controller](https://github.com/MrTroble/Open-Signals/wiki/Signal-Controller) and use this in redstone mode and load a profile.

With [redstone inputs](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Input) you can connect sensors to the signalbox, if you want to automatically block or unblock/reset a selected pathway.

Now with the middle mouse button you save the settings and return to the default operating view.