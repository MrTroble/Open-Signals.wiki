# Content Pack Documentation

A german version of this documentation you can find [here](https://cdn.discordapp.com/attachments/873898817173483520/1078299975076810862/ContentPackTutorial-1.0.pdf).

## Table of contents

* [Introduction](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#introduction)
* [Definitions](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#definitions)
    * [Relations](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#relations)
    * [Functions](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#functions)
    * [Propositional logic](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#propositional-logic)
* [Features](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#features)
* [Structure of the Content Pack](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#structure-of-the-content-pack)
* [How do I create a CP?](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#how-do-i-create-a-cp)
    * [Register signal system](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#register-signal-system)
    * [Enum Definition/Setting Options](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#enum-definitionsetting-options)
    * [Creating a placement tool](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#creating-a-placement-tool)
    * [Models and textures](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#models-and-textures)
    * [Creating a Model Definition](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#creating-a-model-definition)
    * [Adding sounds](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#adding-sounds)
    * [Signal Configs for the Signalbox](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#signal-configs-for-the-signalbox)
    * [Creating language files](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#creating-language-files)
* [Bringing the content pack into the game](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#bringing-the-content-pack-into-the-game)
* [Bugs and errors](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#bugs-and-errors)
* [Publishing the content pack](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#publishing-the-content-pack)

## Introduction

In the following documentation we will explain how to build a ContentPack, short CP. In addition, we will briefly introduce the features that you can use for your own signals. Then we will explain the structure of the CP and introduce the single elements. At the end we will briefly explain how to get the CP into the game, how to deal with bugs and errors and how to publish the publish the finished CP.

For the creation of CPs we recommend to use the following programs as aids, of course you can also use other programs.
* [BlockBench](https://www.blockbench.net/downloads) - modeling and texturing
* [GIMP](https://www.gimp.org/downloads/) - image editing, creating textures
* [Visual Studio Code](https://code.visualstudio.com/Download) - edit json files
* [7-zip](https://www.7-zip.de/download.html) - create and manage zip files
* [Audacity](https://www.audacityteam.org/download/) - editing sound files and saving them in .ogg format.

Our mod is based on the fact that the signals are not modeled as a whole, but are divided into small parts that are either always there or can be optionally selected. These parts are then assembled into a signal by the system in the game. This makes it possible to configure signals as you wish. Another basic structure of our mod is that we can swap textures to show different signal terms (for example, the lamps, code letters on the Zs2 or code numbers on Zs3, or the texture of the mast signs).

Another part of our mod is the interlocking, which allows you to control signals and other elements via routes. To make CP signals work with the interlocking, you have to tell the interlocking which signal terms should be shown for which situation, of course.

Because of this individuality, it is not always easy for the layman to get into the system, even though we have tried to make it relatively simple. If you have any questions, you can always contact us. Theoretically we are also planning to create an editor that helps you to generate the json files, but this is still in the distant future, since our capacities are are limited and the current priority is the signal mod.

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

## Definitions
* <u> **must**</u> is defined in the following as something that has to be done to guarantee proper functionality.
* <u> **should**</u> is defined in the following as something that is likely to be done by most users in order to use basic functions.
* <u> **can**</u> is defined in the following as something that can be done optionally, but it is not necessary.

* <u> **STRING**</u> refers to a string of characters that is marked with '' at the beginning and end. So: <u> **''Text''**</u>
* <u> **INT**</u> refers to an integer without limitation of storage capacity. So: <u> **120**</u>
* <u> **FLOAT**</u> refers to a floating-point number without limitation of storage capacity. So: <u> **1.2**</u>
* <u> **BOOLEAN**</u> refers to a truth value (1 bit): either <u> **true**</u> or <u> **false**</u>
* <u> **RELATION**</u> refers to a special STRING that forms a propositional formula. These are treated separately in [Relation](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#relations).
* <u> **PROPERTIES**</u> refers to a special STRING that contains a certain property name. These are treated separately in [register signal system](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#register-signal-system).

 If a **...** comes after one of these types in the documentation, it means that it is a list. So, multiple different entries, also with value pairs, can be made. Example: For
```json
"VARIABLE...": "VAR"
```
any number of pairs can be included:
```json
"variable1": "value1",
"variable2": "value2",
"variable3": "value3",
...
```

***

### Relations

***

### Functions

***

### Propositional logic

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

## Features

For the sake of simplicity, we will not go into the general features of the Open-Signals Mod here in the manual, but only highlight the features that are relevant for the CPs.
You have the following options:

* Add new models
* Add new textures
* Use tint indices
* Add and set changeable textures for e.g. lamps
* Add new placement tools
* Configure new signals as you like
* Render individual texts on signals
* Add sounds to signals
* Define a redstone output
* Make signals compatible with the signal box
* Use your creativity with the signals

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

## Structure of the Content Pack

A CP is generally structured like a normal resource pack for Minecraft. Only we have additional folders for our systems. The exact explanation, what is responsible for what, follows in the next chapter. You can download a CP template [here](https://cdn.discordapp.com/attachments/873898817173483520/1078299466320322570/TemplateCP-1.0.zip).

* assets/
    * opensignals/
        * enumdefinition/
        * lang/
        * modeldefinitions/
        * models/
            * block/contentpackname/
            * item/contentpackname/
        * signalconfigs/
            * change/
            * default/
            * reset/
            * shunting/
        * signalsystems/
        * sounds/contentpackname/
        * textures/
            * blocks/contentpackname/
            * items/contentpackname/
        * tools/

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

## How do I create a CP?

***

### Register signal system

***

### Enum Definition/Setting Options

***

### Creating a placement tool

***

### Models and textures

***

### Creating a Model Definition

***

### Adding sounds

*** 

### Signal Configs for the Signalbox

***

### Creating language files
 
***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

## Bringing the content pack into the game

The CP must be available as compressed zip file in **minecraft/contentpacks/opensignals/** to be loaded into the be loaded into the game.

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

## Bugs and errors

When bugs and errors occur, it is helpful to first look into the log file yourself to find out where the problem comes from. Mostly there are some brackets or " " missing in a json file. If you get stuck or have any questions, you can contact us on our Discord in the support forum. Please try to describe your error exactly, and attach the log file and error message as well as the faulty CP.

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

## Publishing the content pack

We'll announce a recommendation for release later. But what we can already recommend is to upload the CP as a resource pack on CurseForge. If you let us know, we will [link](https://github.com/MrTroble/Open-Signals/wiki/Content-Packs) your pack to us as well.

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)