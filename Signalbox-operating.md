# Operating

## Routing

To set a route, first select the start signal and then the destination signal of the desired route. If there is a connection, the route will be set (it will turn green). Then all switches and signals will be set to the defined position. It is not possible to skip signals of the same type. It must be set from signal to signal.

A distinction is made between train routes and shunting routes.
Train routes can be set from main signal to main signal and to buffer stop. All blocking signals in the train route are also set.
Shunting routes can be set from blocking signal to blocking signal or Ra10.

If [blocking and resetting](https://github.com/MrTroble/Open-Signals/wiki/Signalbox-config#redstone-inputs-blocking--resetting) is set, the route blocks as soon as a train occupies it (it turns red) and resets when the train leaves the section.

Routes can also be reset manually. To do this, right-click on the tile in front of the actual route and then reset the route in the Info & Help panel.

## Auto Pathways

If the Auto Pathway has been activated in the settings for the respective route/signal, it is automatically reset after occupation and dissolution.

## Manual Redstone Outputs/manual switch control

Switches can also be controlled manually. To do this, Manual Redstone Output must be selected in the Info & Help Panel. There you can select the desired switch from the list.

## Substitute and Additional Signals (Zs)

If a signal is selected with a right click, substitute and additional signals can also be set for it in the Info & Help Panel.
In the Info & Help Panel there is also an overview of active Zs signals.

***
# Depricated

To adjust a train route, you must be in the default view and select the start box with (main-) signal and then the destination box with (main-) signal. Then a route between these signals should automatically be set and turn green if the two signals are connected by a track line. Then also all parts are automatically set to the correct position. 

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/signalbox_adjusted.PNG)

If you are working with [redstone inputs](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Input) and sensors under the rail. The route goes red, if the train passes the sensor. Now the entire pathway is blocked by the train. When the train leaves the pathway, it reset all parts to default. (It is even possible to reset partial pathways or permanent block a track when a train is parking on it (_Explanation will follow later_)).

![](https://github.com/Jeronimo97/Stuff/blob/main/girsignals/media/signalbox_blocked.PNG)

To reset a pathway, you have to select the grid in front of it by right-clicking and pressing 'Reset'.


To set a route, you have to select two neighboring signals, which are connected with a route. Then all switches (points) and signals between them are automatically set to the correct position. 