# Configure signalbox

<details>
<summary> <h2>Linking</h2> </summary>

Once you have drawn the [signalbox layout](https://github.com/MrTroble/Open-Signals/wiki/Signalbox-layout), you can go back to 'Operation' mode.

First you have to [link](https://github.com/MrTroble/Open-Signals/wiki/How-to-link) the signals, redstone IO and other signalboxes in the world with the signalbox using the [Linking Tool](https://github.com/German-Immersive-Railroading-Community/GIRSignals/wiki/Linking-Tool) or [Multi Linking Tool](https://github.com/MrTroble/Open-Signals/wiki/Multi-Linking-Tool). You can find all linked blocks in the 'Linking' tab.

There you can sort by the type of block element. You can also search for a specific linkage.

With the 'x' button you can remove this linkage.

|Symbol|Type|
|---|---|
|<img alt="image" src="https://github.com/user-attachments/assets/b658b0e0-f227-4a1f-96bd-2f48d6dec32c" />|Signal|
|<img alt="image" src="https://github.com/user-attachments/assets/b6a91095-3970-4a58-a88a-dad770a208bc" />|Redstone Input|
|<img alt="image" src="https://github.com/user-attachments/assets/3da6a31f-7b30-48dd-a48c-051c50fcd83c" />|Redstone Output|
|<img alt="image" src="https://github.com/user-attachments/assets/a3ae4568-0489-4a3f-93a2-f4882c23d1d8" />|Signalbox|

<img alt="image" src="https://github.com/user-attachments/assets/d7a62c18-13fd-4c8d-a5d6-2164b1dbd8b4" />

</details>

---

<details>
<summary> <h2>Connecting</h2> </summary>

Next step, after all blocks are successfully linked, you need to tell which signal in the world is corresponding to which signal in signalbox.

In this step you also adjust further settings like:

* slow-speed
* redstone output (for switches or level crossings, etc.)
* redstone input (for blocking & resetting paths)
* subsidiary signals (Zs signals)
* train number fields
* intersignalbox pathways
* etc.

Therefore, go to 'Operation' mode. You can configure an element by right-clicking it. Then the sidebar should open. Click there on the 'Configure' button. A new window should open.\
With right-click or the 'Back' button you can close the configuration window.

<img alt="image" src="https://github.com/user-attachments/assets/0c64bb0d-541a-4151-ac40-61c0d546c4c8" />


**<ins>NOTE:</ins>** The settings are all stored in so-called nodes. Each tile has such a node and has different settings depending on the elements in the tile.

**<ins>TIP 1:</ins>** It is recommended to give the signals and redstone IO their own names to be able to distinguish them better in the signalbox.

**<ins>TIP 2:</ins>** You can also link single elements first and connect them before you link others. You can also make additions and changes at any time.

---

<details>
<summary> <h2>Main signal</h2> </summary>

<img alt="image" src="https://github.com/user-attachments/assets/15cb4f94-2175-4dc2-aa38-27ba2f83aab1" />

1. **Signal:** Here you can select your associated signal from the dropdown menu (There is also a searchbar).\
**<ins>TIP:</ins>** It is also possible to leave some signals unassociated, especially when they should be signals for exiting or entering a signalbox area, so-called auxiliary or dummy signals.
2. **Define Presignal:** [Optional] Here you can select a related distant signal.\
**<ins>TIP:</ins>** If there is an active pathway over a distant signal, the distant signal also get changed. So you don't need to define always a distant signal. 
3. **Overlap:** [Advanced] With overlap you can define the point until the overlap should go behind the main signal. The overlap is the yellow path behind the destination signal, for safety purposes.
4. **Overlap reset:** [Advanced] Select a redstone input which triggers the reset of the overlap.
5. **Delay-overlap-reset:** [Advanced] Is time in seconds until the overlap reset should be executed.
6. **Can be skipped:** [Advanced] Says, if the signal should be skippable.

</details>

---

<details>
<summary> <h2>Distant signal</h2> </summary>

<img alt="image" src="https://github.com/user-attachments/assets/450f7685-d72a-4710-8f12-1c326e48479f" />

1. **Signal:** Here you can select your associated (distant) signal from the dropdown menu (There is also a searchbar).\
2. **Signal repeater:** Says, if the distant signal should be a distant repeater signal.

</details>

---

<details>
<summary> <h2>Shunting signal</h2> </summary>

<img alt="image" src="https://github.com/user-attachments/assets/42efac21-8018-491f-ac9a-6182f91591a7" />

1. **Signal:** Here you can select your associated (distant) signal from the dropdown menu (There is also a searchbar).\
2. **Can be skipped:** [Advanced] Says, if the signal should be skippable.

</details>

---

<details>
<summary> <h2>Track</h2> </summary>

<img alt="image" src="https://github.com/user-attachments/assets/f4cbe6d6-4ae7-4d92-b2a9-7c9ae2686f2d" />

1. **Redstone Output:** This gives out a redstone signal at the associated [redstone output](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Output) as soon as it is activated, through an active pathway. E.g. for switches. The redstone output can also control other things, there are no limits to your creativity.
2. **Blocking & Resetting:** This 'reads' a redstone signal from [Redstone inputs](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Input), which are used for blocking and resetting pathways. A pathway can have several states:
    * Either it is not set, then it and the contained elements are not active and the signals show stop.
    * The route is set, but not occupied by a train (**free**). Then it and the contained elements are active and the signals show drive.
    * The route is set and occupied with a train (**blocked**). Then it and the contained elements are active, but the start signal shows stop.
4. **Zs Signals:** [Advanced] The subsidiary (additional) signals function in a similar way to speed and can contain 'additional information' like direction indicator that is to be shown at the signals. (We will not discuss them at this point.)
5. **Speed:** There you can set the speed value that should be displayed by the signals, e.g. for switches. The speed is the entered number x10 (5 means 50 km/h)\
**<ins>NOTE:</ins>** If several speed elements are located in a pathway, the lowest value is always assumed.
6. **Additional pathway costs:** [Advanced] With additional pathway costs you can manipulate the path algorithm to manual control a prefer path. Lower costs will favor a path and higher costs will prevent a path.
7. **Zs6:** [Advanced] This indicates if the track leads into the wrong side of tracks.

**<ins>IMPORTANT:</ins>** The path element at the same location with the signal isn't part of the pathway and will not work for this signal!

</details>

---

<details>
<summary> <h2>Level crossing</h2> </summary>

<img alt="image" src="https://github.com/user-attachments/assets/95cc567e-d5eb-4252-8c38-fe193bf2284c" />

1. **Delay time:** Here you can set a delay time in seconds, how delayed the pathway should be setted. In this time your level crossing redstone logic can work.

For activating level crossings barriers and lights use in addition a [redstone output](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Output) on a track element.

If there are several level crossings with different times in a route, the longest time is assumed.

</details>

---

<details>
<summary> <h2>Standalone speed indicator</h2> </summary>

<img alt="image" src="https://github.com/user-attachments/assets/4be67117-e4cf-46f5-b9b0-90f6ed6d05aa" />

1. **Signal:** [Advanced] Here you can select your standalone associated subsidiary (additional) signals from the dropdown menu (There is also a searchbar.) (We will not discuss them at this point.)

</details>

---

<details>
<summary> <h2>Train number</h2> </summary>

<img alt="image" src="https://github.com/user-attachments/assets/d67a8600-b397-42f2-a364-2b0569762145" />

1. **Connect trainnumber:** Select a track from which the given trainnumber should be displayed.

</details>

---

<details>
<summary> <h2>Intersignalbox incoming connection</h2> </summary>

<img alt="image" src="https://github.com/user-attachments/assets/b4552991-c39d-42c0-8550-d56804353ddf" />

<img alt="image" src="https://github.com/user-attachments/assets/6ba29b33-8af2-47c6-8f41-0748a388694e" />

1. **Incoming connection:** Select the destination signal from the incoming pathways. (Close with the back button at top.)

Inter-Signalbox-Pathways are for pathways between signalboxes. There can exist several connections between signalboxes and several signalboxes can be linked together. This requires an outcoming connection in one signalbox (yellow arrow for outgoing) and an incoming connection in another signalbox (yellow arrow for incoming).

</details>

---

<details>
<summary> <h2>Intersignalbox outgoing connection</h2> </summary>

<img alt="image" src="https://github.com/user-attachments/assets/99a06791-9eab-4d64-88f3-fe0266463f2b" />

1. **Signalbox:** Select the linked signalbox to which the outgoing pathway should leads.
2. **Incoming connection:** Select the entry point coordinates for the corresponding connection. Therefore:
    * Go to the other signalbox and right-click on the corresponding incoming connection. In the info panel at the right are the coordinates displayed. You need these.

<img alt="image" src="https://github.com/user-attachments/assets/b5232bf4-1efc-4dff-97fa-371e4368cadc" />

Inter-Signalbox-Pathways are for pathways between signalboxes. There can exist several connections between signalboxes and several signalboxes can be linked together. This requires an outcoming connection in one signalbox (yellow arrow for outgoing) and an incoming connection in another signalbox (yellow arrow for incoming).

</details>

---

<details>
<summary> <h2>Others</h2> </summary>

* Track end
* Plattform
* Shunting holding sign
* Track blocking sign
* Dead signal
* Ne1
* Ne5

have no further settings.

</details>

---

</details>

---

<details>
<summary> <h2>Features</h2> </summary>

Here are some features of the signalbox explained.

<details>
<summary> <h2>Blocking & Resetting path (simple)</h2> </summary>

The core element of the signalbox is the ability to block and reset a pathway.

To do that, you will need a [Redstone Input block](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Input) or [Combined Redstone Input block](https://github.com/MrTroble/Open-Signals/wiki/Combined-Redstone-Input). The [Redstone Input block](https://github.com/MrTroble/Open-Signals/wiki/Redstone-Input) is a simple variant, it will block or reset as soon as the train drive on it. The [Combined Redstone Input block](https://github.com/MrTroble/Open-Signals/wiki/Combined-Redstone-Input) is more advanced. It will block as soon as the train drives on it and will reset as soon as the train has leaved it.\
**<ins>TIP:</ins>** We recommend to use the [Combined Redstone Input](https://github.com/MrTroble/Open-Signals/wiki/Combined-Redstone-Input).

In our test setup we have the main signal 1, 2 and 3 as well as the 'end' of our signalbox.
* At **1** we want to block the first pathway from signal 1 to 2.
* At **2** we want to reset the first pathway and block the second pathway from signal 2 to 3.
* At **3** we want to reset the second pathway and block the third pathway from signal 3 to End.
* At **End** we want to reset the third pathway.

So we placed a Combined Redstone Input shortly after each signal and at the end.

Next we need to link each signal and Combined Redstone Input to the signalbox.

<img alt="image" src="https://github.com/user-attachments/assets/0ec5d8bb-f7cb-4bb9-8f7d-d59b900bf282" />

There we draw our layout. With tracks and signal 1, 2 and 3 as well as the black arrow as our 'end of signalbox'. So we can set a pathway from signal 1 to 2, a pathway from signal 2 to 3 and a pathway from signal 3 to end.

The best way to block a pathway is behind the current starting signal and to reset it is before the desired destination signal. In the example is **'B'** for blocking a pathway and **'R'** for resetting it. In our signalbox we have **'B'** and **'R'** separated, but the Combined Redstone Input in the world combines the **'B'** and **'R'** to one block.

<img alt="image" src="https://github.com/user-attachments/assets/a3c04662-1f96-40ed-bc9e-0652545cb385" />

 If we have all signals, blocking and resetting configured, we can set the pathway and drive with our train. When we pass a signal, the next pathway will be blocked and the current signal changed to stop light. When we fully passes the signal the previous pathway will be reset.

<img alt="image" src="https://github.com/user-attachments/assets/deee0da3-5f0a-4d70-b2e2-7ad43ea88f1b" />

<img alt="image" src="https://github.com/user-attachments/assets/3fd98b11-9dbe-4301-90a2-af56c120efc6" />

<img alt="image" src="https://github.com/user-attachments/assets/4a0a4ddb-dfd4-4297-87a1-7d61b4cba965" />

<img alt="image" src="https://github.com/user-attachments/assets/59a45cf6-e8a0-4938-ae97-bbfc59cddd7d" />

<img alt="image" src="https://github.com/user-attachments/assets/444c5a8c-b816-449f-8f0b-7b30eef81a15" />


</details>

---

<details>
<summary> <h2>Blocking & Resetting path (advanced)</h2> </summary>

You are also be able to create more complex situations with blocking and resetting, like the following station.

There are some rules about blocking and resetting:
1. A blocking point blocks the full free pathway between two (main) signals in same direction.
2. A resetting point resets the previous path up to that point. So if there were resetting points in the middle of the pathway (like from signals of the opposite direction), they will partial-reset the pathway up to that point.
3. A blocking point where a train 'is parking overhead' (so the blocking point is permanently triggered) ensurses that the (partial-)pathway can not be resetted. This is helpful for shunting and some rolling stock have been left on the track, so the track is still blocked.
4. Only a shunting pathway can always be set on (partially) blocked tracks but not a normal pathway.

<img alt="image" src="https://github.com/user-attachments/assets/321e4642-1123-4dce-92c3-7aebd77179da" />

</details>

---

<details>
<summary> <h2>Signalling Block System (Inter-Signalbox-Pathways)</h2> </summary>

Inter-Signalbox-Pathways are for pathways between signalboxes. There can exist several connections between signalboxes and several signalboxes can be linked together. This requires an outcoming connection in one signal box (yellow arrow for outgoing) and an incoming connection in another signalbox (yellow arrow for incoming).

The following section describes how to set this.

* The signalboxes must then be linked with each other using the Linking Tool. To do this, use SHIFT+click to save the target signalbox to the tool and then link it normally to the start signalbox.
* In the incoming signalbox, a target signal must be selected for the incoming connection for the pathway to where it goes. To do this, the position x,y of the signal is selected in the signalbox. The position of the signal can be obtained by clicking on a signal in the signal box on the right and the position is displayed at the top of the Info&Help panel.

<img alt="image" src="https://github.com/user-attachments/assets/b4552991-c39d-42c0-8550-d56804353ddf" />

<img alt="image" src="https://github.com/user-attachments/assets/6ba29b33-8af2-47c6-8f41-0748a388694e" />



* In the outgoing signalbox, the correct destination signalbox must be selected for the outgoing connection. Then you have to go out and open the configuration again and then select the appropriate input connection (position) of the destination signal box.

<img alt="image" src="https://github.com/user-attachments/assets/b5232bf4-1efc-4dff-97fa-371e4368cadc" />

<img alt="image" src="https://github.com/user-attachments/assets/99a06791-9eab-4d64-88f3-fe0266463f2b" />

</details>

---

<details>
<summary> <h2>Pathway Requester</h2> </summary>

See [Pathway Requester](https://github.com/MrTroble/Open-Signals/wiki/Pathway-Requester) for more informations.

</details>

</details>
