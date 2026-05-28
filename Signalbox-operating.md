# Operating

Here you will find, how you can operate with the signalbox after you have [drawn your layout](https://github.com/MrTroble/Open-Signals/wiki/Signalbox-layout) and [configured your tracks and signals](https://github.com/MrTroble/Open-Signals/wiki/Signalbox-config).

**<ins>INFO:</ins>** You can close any window with right-click!

<details>
<summary> <h2>Routing</h2> </summary>

To set a route, first select the start signal and then the destination signal of the desired route with left click. If there is a connection, the route will be set (it will turn green). Then all switches and signals will be set to the defined position. It is not possible to skip signals of the same type. It must be set from signal to signal.

A distinction is made between train routes and shunting routes.
Train routes can be set from main signal to main signal and to buffer stop. All blocking signals in the train route are also set.
Shunting routes can be set from blocking signal to blocking signal or Ra10.

If [blocking and resetting](https://github.com/MrTroble/Open-Signals/wiki/Signalbox-config#blocking--resetting-path-simple) is set, the route blocks as soon as a train occupies it (it turns red) and resets when the train leaves the section.

Routes can also be reset manually. To do this, right-click on the tile in front of the actual route and then reset the route in the Info & Help panel.

![Info and help panel](https://raw.githubusercontent.com/Jeronimo97/OpenSignalsWebAssets/main/assets/Counter.png)

</details>

---

<details>
<summary> <h2>Info&Help Panel</h2> </summary>

At the 'Info&Help Panel' at the right, you will find more possibilities, like emergency stop, redstone outputs, saved pathways, a counter for auxiliary operations and additional options depending on the selected tile.

<details>
<summary> 
<img height="30" alt="image" src="https://github.com/user-attachments/assets/10c49b3b-a137-44ee-b899-f19d0d839f7e" /> <h2>Emergency</h2> </summary>

With the emergency button all signals fall back to stop and pathways stay active.

</details>

---

<details>
<summary> 
<img height="30" alt="image" src="https://github.com/user-attachments/assets/167ef2ab-14c5-4538-b008-aa456059dbbe" /> <h2>RS Output (Manual switch control)</h2> </summary>

Here you can see all available redstone outputs, like switches. You can also select them and control the output manually.

<img alt="image" src="https://github.com/user-attachments/assets/069b7447-e91e-411a-8d0a-168788f0e7bf" />

<img alt="image" src="https://github.com/user-attachments/assets/67ea0438-fb0a-44ef-a5e9-15b5697c0755" />

</details>

---

<details>
<summary> 
<img height="30" alt="image" src="https://github.com/user-attachments/assets/0a3077d9-b512-42ca-98d5-192df31dee9c" /> <h2>Saved path</h2> </summary>

A pathway can be set once and then you can save another pathway from the starting signal to the same or a other destination signal.

Here you can find a list of all saved pathways. You can delete them or show them up.

<img alt="image" src="https://github.com/user-attachments/assets/e8dd0a38-a1f6-47c5-af53-84daef7f5283" />

</details>

---

<details>
<summary> <h2>Counter</h2> </summary>

<img alt="image" src="https://github.com/user-attachments/assets/9b942267-1547-456b-a152-3d05e95a9e73" />

The counter counts auxiliary operations of the signalbox. These include manual route reset or the use of subsidiary signals. The counter goes up to 9999 and then starts from the beginning.

</details>

---

<details>
<summary> <h2>Auto pathway</h2> </summary>

If the auto pathway has been activated at the current signal, this signal is automatically re-set after it was occupied and dissolved.

</details>

---

<details>
<summary> <h2>Reset path</h2> </summary>

You can also manually reset any pathway. Therefore right-click at the first tile **before** the pathway starts.

Example:

<img alt="image" src="https://github.com/user-attachments/assets/75064a1b-e6af-4868-a810-1e504dae607c" />

If the pathway starts at the left 'B', you have to select the tile before that (which is marked blue here) and then select 'Reset path'.

**<ins>INFO:</ins>** It will also work with occupied paths (red ones) and partially pathways which starts not at a signal.

</details>

---

<details>
<summary> <h2>Subsidiary</h2> </summary>

If a signal is selected with a right-click, you can change subsidiary (substitute and additional signals), like drive on sight.

<img alt="image" src="https://github.com/user-attachments/assets/51b5d656-531c-44f1-a55c-2f64f1116b89" />

</details>

---

<details>
<summary> <h2>Train number</h2> </summary>

Train numbers can be entered on green or red path elements. Train numbers can be shown at connected train number fields. The train number will also follow the train through the signalbox.

You can also delete there the train numbers by using the X button.

<img alt="image" src="https://github.com/user-attachments/assets/9acb4a14-bbbe-4051-8720-734d15d2f47a" />

</details>

---

<details>
<summary> <h2>RS Output</h2> </summary>

if you select a tile with a configurated redstone output, you can select, see and change here the status of the given redstone output.

<img alt="image" src="https://github.com/user-attachments/assets/05dbaa54-2598-41e4-8ce7-a0bc82e5df12" />

</details>

---

<details>
<summary> <h2>Configure</h2> </summary>

Here you can [configure](https://github.com/MrTroble/Open-Signals/wiki/Signalbox-config) the selected tile.

</details>

---

<details>
<summary> <h2>Active subsidiary</h2> </summary>

If you have active subsidiary signals, you will see them all at the bottom of the Info&Help panel. There you can select them and turn them off.

<img alt="image" src="https://github.com/user-attachments/assets/85306541-6ef2-433e-a70f-bf5a409f630e" />

</details>

</details>