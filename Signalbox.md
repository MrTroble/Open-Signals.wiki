## Work in progress feature!

This update is an alpha version and does not contain fully functional signal boxes. We ask you to test the system and give us feedback on functionality, bugs and features.

## Functionality

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/signalbox.PNG)

The **signalbox** is a block where you can create an interlocking (signalling control). The technical apparatus used to control switches (points), signals and block systems. To set a route, you have to select two neighboring signals, which are connected with a route. Then all switches (points) and signals between them are automatically set to the correct position. 


![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/signalbox_world.PNG)

## Editor

You can create a signal box layout by clicking 'Editor'.

With the right mouse button you can select the element you want to place. There are straights, slopes, ends, platforms, railroad crossings, main (and distant) signals, distant signals, shunting signals and shunting stop boards. With 'R' you can rotate the element by 90 degree. With these elements you can create your individual look of your tracks.

If you have a distant and main signal at the same signal, it is sufficient to only place a main signal in the grid. But if you want to shunt from the main signal, you must (ideally) place an additional shunting signal on the position of the main signal because the normal pathway and the shunting pathways are separeted systems.

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/signalbox_editor.PNG)

With left click you can place or delete the element in the grid. With a click on 'Use' you save your layout and return to the normal view.

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/signalbox_layout.PNG)

## Settings

In the settings view you have an overview of the connected signals. You can link signals, [redstone inputs](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Input) and [redstone outputs](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Output) with the [Linking Tool](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Linking-Tool) to the signalbox. Here you can also unlink chosen signals.

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/signalbox_settings.PNG)

## Edit

But it is not enough to simply link the signal or redstone IO to the signalbox block. You have to associate the parts to the desired elements in the signal box overlay in order to work correctly. To link the signals in the world with those in the signal box, you have to right-click on the corresponding box in normal mode. Then a view with all elements in these boxes will open.

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/signalbox_setting_parts.PNG)

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/signalbox_setting_parts1.PNG)


If you have a signal, you have to select the right signal from the list. In the list were all parts which are conncted to the block. It is best to give each signal an individual name (custom name) to be able to distinguish them.

If you want to limit the speed on a route (and this should then be displayed accordingly on the signal), a route element must be selected between the two signals. The route element directly on the signal is not in the pathway and therefore does not work!

With [redstone output](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Output) it is possible to change switches (points). Or you can place a [redstone output](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Output) right next to a [signal controller](https://github.com/MrTroble/Open-Signals/wiki/Signal-Controller) and use this in redstone mode and load a profile.

With [redstone inputs](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Input) you can connect sensors to the signalbox, if you want to automatically block or unblock/reset a selected pathway.

Now with the middle mouse button you save the settings and return to the default operating view.

## Operating

To adjust a train route, you must be in the default view and select the start box with (main-) signal and then the destination box with (main-) signal. Then a route between these signals should automatically be set and turn green if the two signals are connected by a track line. Then also all parts are automatically set to the correct position. 

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/signalbox_adjusted.PNG)

If you are working with [redstone inputs](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Input) and sensors under the rail. The route goes red, if the train passes the sensor. Now the entire pathway is blocked by the train. When the train leaves the pathway, it reset all parts to default. (It is even possible to reset partial pathways or permanent block a track when a train is parking on it (_Explanation will follow later_)).

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/signalbox_blocked.PNG)

To reset a pathway, you have to select the grid in front of it by right-clicking and pressing 'Reset'.

## Tips and Tricks

Because the interlockings are not yet completely bug-free, it is advisable to make copies of the working interlocking block. This can be done with SHIFT + middle mouse click. If something is broken, the defective block can be replaced by the working one.