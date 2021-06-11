## Introduction
Here you can find the integer IDs for the signals.

Because there is no real logic behind the assignment of the IDs, all signal aspects are listed here once.

## Main and Distant signals (HV)

**type** | **type Int** | **type** | **type Int** | **type** | **type Int** | **type** | **type Int** | **type** | **type Int** | **type** | **type Int** | **type** | **type Int** |
--- | --- | --- |--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
Stopsignal (Hp) | 0 | Distantsignal (Vr) | 1 | Vr Light | 2 | Zs2 & Zs3 | 5 | Zs2v & Zs3v | 6 | Zs1 | 7 | Zs7 | 8
 |  |  |  |  |  |  |  |  |  |  |  |  |  |
**state** | **state Int** | **state** | **state Int** | **state** | **state Int** | **state** | **state Int** | **state** | **state Int** | **state** | **state Int** | **state** | **state Int** |
OFF | 0 | OFF | 0 | false | 0 | OFF | 0 | see Zs2 & Zs3 | see Zs2 & Zs3 | false | 0 | false | 0
Hp0 | 1 | Vr0 | 1 | true | 1  | A | 1 |  |  | true | 1 | true | 1
Hp1 | 2 | Vr1 | 2 |  |  | B | 2 |  |  | 
Hp2 | 3 | Vr2 | 3 |  |  | C | 3 |  |  | 
Status light | 4 |  |  |  |  | D | 4 |  |  | 
Shunting | 5 |  |  |  |  | E | 5 |  |  | 
Malfunction | 6 |  |  |  |  | F | 6 |  |  | 
 |  |  |  |  |  |  | G | 7 |  |  | 
 |  |  |  |  |  |  | H | 8 |  |  | 
 |  |  |  |  |  |  | I | 9 |  |  | 
 |  |  |  |  |  |  | J | 10 |  |  | 
 |  |  |  |  |  |  | K | 11 |  |  | 
 |  |  |  |  |  |  | L | 12 |  |  | 
 |  |  |  |  |  |  | M | 13 |  |  | 
 |  |  |  |  |  |  | N | 14 |  |  | 
 |  |  |  |  |  |  | O | 15 |  |  | 
 |  |  |  |  |  |  | P | 16 |  |  | 
 |  |  |  |  |  |  | Q | 17 |  |  | 
 |  |  |  |  |  |  | R | 18 |  |  | 
 |  |  |  |  |  |  | S | 19 |  |  | 
 |  |  |  |  |  |  | T | 20 |  |  | 
 |  |  |  |  |  |  | U | 21 |  |  | 
 |  |  |  |  |  |  | V | 22 |  |  | 
 |  |  |  |  |  |  | W | 23 |  |  | 
 |  |  |  |  |  |  | X | 24 |  |  | 
 |  |  |  |  |  |  | Y | 25 |  |  | 
 |  |  |  |  |  |  | Z | 26 |  |  | 
 |  |  |  |  |  |  | 1 | 27 |  |  | 
 |  |  |  |  |  |  | 2 | 28 |  |  | 
 |  |  |  |  |  |  | 3 | 29 |  |  | 
 |  |  |  |  |  |  | 4 | 30 |  |  | 
 |  |  |  |  |  |  | 5 | 31 |  |  | 
 |  |  |  |  |  |  | 6 | 32 |  |  | 
 |  |  |  |  |  |  | 7 | 33 |  |  | 
 |  |  |  |  |  |  | 8 | 34 |  |  | 
 |  |  |  |  |  |  | 9 | 35 |  |  | 
 |  |  |  |  |  |  | 10 | 36 |  |  | 
 |  |  |  |  |  |  | 11 | 37 |  |  | 
 |  |  |  |  |  |  | 12 | 38 |  |  | 
 |  |  |  |  |  |  | 13 | 39 |  |  | 
 |  |  |  |  |  |  | 14 | 40 |  |  | 
 |  |  |  |  |  |  | 15 | 41 |  |  | 
 |  |  |  |  |  |  | Zs6 | 42 |  |  | 
 |  |  |  |  |  |  | Zs8 | 43 |  |  | 
 |  |  |  |  |  |  | Zs13 | 44 |  |  | 

## Combination signals (Ks)

**type** | **type Int** | **type** | **type Int** | **type** | **type Int** | **type** | **type Int** | **type** | **type Int**
--- | --- | --- |--- | --- | --- | --- | --- | --- | ---
Combination signal (Ks) | 0 | Combination Distantsignal (Ks Vr) | 1 | Zs2 | 5 | Zs3 | 6 | Zs3v | 7
 |  |  |  |  |  |  |  |  | 
**state** | **state Int** | **state** | **state Int** | **state** | **state Int** | **state** | **state Int** | **state** | **state Int** | 
OFF | 0 | OFF | 0 | see HV signal |  | see HV signal |  | see HV signal |  
Hp0 | 1 | Ks1 | 1
Ks1 | 2 | Ks1 (light) | 2
Ks1 (blink) | 3 | Ks1 (repeat) | 3
Ks1 (blink & light) | 4 | Ks1 (blink) | 4
Ks2 | 5 | Ks1 (blink & light) | 5
Ks2 (light) | 6 | Ks1 (blink & repeat) | 6
Zs1 | 7 | Ks2 | 7
Zs7 | 8 | Ks2 (light) | 8
Shunting | 9 | Ks2 (repeat) | 9
Status light | 10
Malfunction | 11

## Main light and distant signals (Hl)

**type** | **type Int** | **type** | **type Int** | **type** | **type Int** | **type** | **type Int**
--- | --- | --- |--- | --- | --- | --- | ---
Mainlightsignal (Hl) | 0 | Distantsignal (Hl Vr) | 1 | Lightbar | 2 | Zs2 | 8
 |  |  |  |  |  |  | 
**state** | **state Int** | **state** | **state Int** | **state** | **state Int** | **state** | **state Int**
OFF | 0 | OFF | 0 | OFF | 0 | see HV signal | 
Hp0 | 1 | Hl1 | 1 | Green | 1
Hp0 (alternate red) | 2 | Hl4 | 2 | Yellow | 2
Hl1 | 3 | Hl7 | 3
Hl2_3 | 4 | Hl10 | 4
Hl 4 | 5 | Status light 5
Hl 5_6 | 6
Hl7 | 7
Hl 8_9 | 8
Hl10 | 9
Hl11_12 | 10
Zs1 | 11
Shunting | 12
Status light | 13
Malfunction | 14

## Shunting signals (RA)

**type** | **type Int** | **type** | **type Int**
--- | --- | --- |---
Sh light (1 high) | 0 | Sh light (3 high) | 1
 |  |  | 
**state** | **state Int** | **state** | **state Int**
OFF | 0 | OFF | 0
Sh0 | 1 | Sh0 | 1
Sh1 | 2 | Sh1 | 2

## Traffic and tram signals

**type** | **type Int** | **type** | **type Int** | **type** | **type Int**
--- | --- | --- |--- | --- |---
Tram | 0 | Car | 1 | Pedestrian | 2
 |  |  |  |  | 
**state** | **state Int** | **state** | **state Int** | **state** | **state Int**
OFF | 0 | OFF | 0 | OFF | 0
F0 | 1 | Red | 1 | Red | 1
F1 | 2 | Yellow | 2 | Green | 2
F2 | 3 | Green | 3
F3 | 4
F4 | 5
F5 | 6

## Crossing signal (Bü)

**type** | **type Int**
--- | ---
Bü | 0
| | |
**state** | **state Int**
OFF | 0
ON | 1