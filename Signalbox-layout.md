# Creating signalbox layout

<img alt="signalbox_editor" src="https://github.com/user-attachments/assets/d93e394f-fcd3-41b8-92c3-778d77a9f5b7" />

---

<details>
<summary> <h2>General</h2> </summary>

You can create a signalbox layout by clicking on 'Editor'.

Here, you can draw your signalbox layout in a 100 x 100 tiles field.

At the 'Info tab' on the right side you get more informations. On the bottom scroll bar you can select an element you want to place / remove.

With 'R' you can rotate the element by 90 degree.

With 'left click' you can place or delete the element in the grid.

With a click on 'Operation' you save your layout and return to the operation view.

Now, if you have draw your signalbox layout, the next step is to [link](https://github.com/MrTroble/Open-Signals/wiki/How-to-link) all signals and RedstoneIO and [configure the signalbox](https://github.com/MrTroble/Open-Signals/wiki/Signalbox-config) where you also connect your signals in the world with the signals in your layout and do further adjustments.

</details>

---

<details>
<summary> <h2>Elements</h2> </summary>

Here you can find a full list of available elements you can place.

|**Symbol**|**Element**|**Description**|
|---|---|---|
|<img alt="image" src="https://github.com/user-attachments/assets/f4607ece-fbbf-413f-bb98-68e2e0e5492a" />|straight path|A normal straight path|
|<img alt="image" src="https://github.com/user-attachments/assets/c03f2bc7-0eaf-451d-8dd7-fe6aaadc67cc" />|diagonal path|A diagonal path for curves or switches|
|<img alt="image" src="https://github.com/user-attachments/assets/d7d3a24b-b371-4d8a-990f-61c1a315a9cc" />|track end|An end of track (with buffer stop)|
|<img alt="image" src="https://github.com/user-attachments/assets/68666b1d-ea00-4684-862d-6e73effa5199" />|platforms|A symbol for a platform, have no further use|
|<img alt="image" src="https://github.com/user-attachments/assets/363fa134-6340-4931-a1fe-d11ff5cae0f9" />|railroad crossing|A railroad crossing symbol|
|<img alt="image" src="https://github.com/user-attachments/assets/6fd9ac71-4a12-45fa-8096-1546eb23edbd" />|main signal|A normal main signal. A main signal can also work as a distant signal or a signal with distant function.|
|<img alt="image" src="https://github.com/user-attachments/assets/9f43b64f-2c91-4a5d-9367-e9586e0f748a" />|distant signal|A distant signal|
|<img alt="image" src="https://github.com/user-attachments/assets/17d59e92-9371-4c7f-97d5-b25b0e538381" />|shunting signal|A shunting signal|
|<img alt="image" src="https://github.com/user-attachments/assets/04b89d05-3f60-46b3-9681-c05a27c3ad80" />|shunting holding sign|A sign where shunting paths ended|
|<img alt="image" src="https://github.com/user-attachments/assets/c68d8ce6-3e09-46e8-b292-a373e292e7f1" />|track blocking signal|An addition to prevent that a pathway can be set over this signal|
|<img alt="image" src="https://github.com/user-attachments/assets/65929579-6341-4fd4-9deb-e822c9fceab2" />|incoming connection|An incoming connection from another signalbox|
|<img alt="image" src="https://github.com/user-attachments/assets/faf2ca7d-7a05-40bc-bb7c-652a9d0aa97e" />|outgoing connection|An outgoing connection to another signalbox|
|<img alt="image" src="https://github.com/user-attachments/assets/3a29ce01-8d59-4f50-b765-d06503c109ef" />|dead signal|A dead end works like a track end element. It is an end point of a pathway.|
|<img alt="image" src="https://github.com/user-attachments/assets/e14eed28-a48b-4d7a-b0c3-afe6232da58e" />|Ne1|The Ne1 is like the Ne5 for 'Direct traffic control' operations. It is equal to an entry signal. But you can't link  a signal to this.|
|<img alt="image" src="https://github.com/user-attachments/assets/d6b9d08c-b826-47fe-8e2d-5aa6c4f93eed" />|Ne5|The Ne5 is like the Ne1 for 'Direct traffic control' operations. It is equal to an exit signal. But you can't link  a signal to this.|
|<img alt="image" src="https://github.com/user-attachments/assets/f3666179-fd82-49cf-9ddf-c6353596b6ba" />|Zs3 (speed indicator)|Is for standalone speed indicators.|
|<img alt="image" src="https://github.com/user-attachments/assets/a4908420-4b7a-4030-a43f-f81fbb9b3cad" />|train number field|The train number field can show the train number.|
|<img alt="image" src="https://github.com/user-attachments/assets/cda02075-e200-4924-8133-053d1817b222" />|crossing element|Allows same-level track crossings. If you want different-level crossings, simply place two orthogonal straights|

</details>

---

<details>
<summary> <h2>Features</h2> </summary>

### <ins>Switch</ins>
You can create a switch by placing a straight path and a diagonal path at the same tile.

<img alt="image" src="https://github.com/user-attachments/assets/b0e5cd87-d17c-43e6-ba29-ec1113305a13" />

### <ins>Main signal with shunting possibility</ins>
If you want to create a main signal with shunting possibility, you need to place a main signal and a shunting signal at the same tile. Because the normal pathway and the shunting pathways are separeted systems. (You will also need to associate the 'main signal with shunting possibility' to the main signal and the shunting signal.)

### <ins>Main signal with distant possibility</ins>
If you want to have a multi-section signal, it is sufficient to only place a main signal in the grid. It has also distant funtion.

### <ins>At-grade and grade-separated crossing</ins>
An at-grade crossing can be build with the crossing element. A grade-seperated crossing can be build with two perpendicular straight paths.

---

</details>

> [!NOTE]
> Our system allows you to adapt the signalbox according to individual requirements. We point out that only simpler things are presented and shown here. You can also represent more complex circumstances. However, not everything is possible, because the system can not take into consideration every single case.

> [!TIP]
> Be creative and experiment with your ideas. It is not every edge case possible, but you may can find with redstone logic ways to make them work.

> [!WARNING]
> Because Minecraft has limited storage capacity, it is not recommended to use the entire tiles layout.
