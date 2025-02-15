# Operating

## Routing

To set a route, first select the start signal and then the destination signal of the desired route with left click. If there is a connection, the route will be set (it will turn green). Then all switches and signals will be set to the defined position. It is not possible to skip signals of the same type. It must be set from signal to signal.

A distinction is made between train routes and shunting routes.
Train routes can be set from main signal to main signal and to buffer stop. All blocking signals in the train route are also set.
Shunting routes can be set from blocking signal to blocking signal or Ra10.

If [blocking and resetting](https://github.com/MrTroble/Open-Signals/wiki/Signalbox-config#redstone-inputs-blocking--resetting) is set, the route blocks as soon as a train occupies it (it turns red) and resets when the train leaves the section.

Routes can also be reset manually. To do this, right-click on the tile in front of the actual route and then reset the route in the Info & Help panel.

![Info and help panel](https://raw.githubusercontent.com/Jeronimo97/OpenSignalsWebAssets/main/assets/Counter.png)

## Emergency
With the emergency button all signals fall back to stop.

## Redstone Outputs (Manual switch control)

Switches can also be controlled manually. There you can select the desired switch from the list.

## Saved Pathways

Here is a list of all pathways that are being saved. You can delete them or show them up.

## Counter

The counter counts auxiliary operations of the signal box. These include manual route resolutions or the use of additional signals. The counter goes up to 1000 and then starts from the beginning.

## Auto Pathways

If the Auto Pathway has been activated in the settings for the respective route/signal, it is automatically reset after occupation and dissolution.

## Substitute and Additional Signals (Zs)

If a signal is selected with a right click, substitute and additional signals can also be set for it in the Info & Help Panel.
In the Info & Help Panel there is also an overview of active Zs signals.

## Train-Number-System

Train numbers can be entered on green or red path elements. These then also follow the train through the signalbox.

![Train Numbers](https://raw.githubusercontent.com/Jeronimo97/OpenSignalsWebAssets/main/assets/trainnumber.png)

Train numbers can be entered manually by right-clicking on an occupied (red) path element and selecting "trainnumber". There is an input field for train numbers. Train numbers can also be deleted there using the X.

![Train Number Config](https://raw.githubusercontent.com/Jeronimo97/OpenSignalsWebAssets/main/assets/trainnumber_config.png)


