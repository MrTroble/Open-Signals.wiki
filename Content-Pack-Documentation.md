# Content Pack Documentation

A german version of this documentation you can find [here](https://github.com/Jeronimo97/OpenSignalsWebAssets/blob/main/assets/ContentPackTutorial.pdf).
Here you can find a template pack: [Template Pack](https://github.com/Jeronimo97/OpenSignalsWebAssets/raw/refs/heads/main/assets/TemplatePack.zip).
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
    * [Signal bridges](https://github.com/MrTroble/Open-Signals/wiki/Content-Pack-Documentation/signalbridges)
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

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

### Relations

In the following, we present important methods and briefly explain our operators used for the propositional logic. In general, it is a good idea to get more information about this on the Internet.

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

### Functions

* <u> **config() method**</u> The config method can be used to set signal properties (PROPERTY) as a condition for something, e.g. for other signal properties or signal settings. In the sense that something must be given for something else to work. Used in the [signal systems](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#register-signal-system). Several signal properties can also be logically linked. See [propositional logic](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#propositional-logic).
```json
"config(PROPERTY.ENUM)"
```

* <u> **with() method**</u> The with method can be used to set signal properties (PROPERTY) and the associated setting options (ENUM) as conditions for submodels. In the sense that something must be given for something else to work. Used in the [model definition](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#creating-a-model-definition). Several signal properties can also be logically linked to each other. logically. See [propositional logic](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#propositional-logic).
```json
"with(PROPERTY.ENUM)"
```

* <u> **hasandis() method**</u> The hasandis() method can be used to set truth value properties (BOOLEAN-PROPERTY) as conditions for partial models. A Boolean property is a signal property whose enumClass is BOOLEAN. More about this in [signal systems](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#register-signal-system). The method queries whether the respective BOOLEAN-PROPERTY is given or not and, in contrast to the has() method, refers only to the own model part. In the sense that something must be given, so that something else works. Used in the [model definition](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#creating-a-model-definition). Multiple signal properties can also be logically linked. See [propositional logic](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#propositional-logic).
```json
"hasandis(BOOLEAN-PROPERTY)"
```

* <u> **has() method**</u> The has() method can be used to set truth value properties (BOOLEAN-PROPERTY) as conditions for partial models. The method queries whether the respective BOOLEAN-PROPERTY is given or not and refers in contrast to the hasandis() method only to another model part. In the sense that something must be given for something else to work. Used in the [model definition](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#creating-a-model-definition). Several signal properties can also be can be logically connected. See [propositional logic](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#propositional-logic).
```json
"has(BOOLEAN-PROPERTY)"
```

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

### Propositional logic

* && (AND link)
* || (OR link)
* ( ) (brackets)
* ! (negation)

|A|B|A && B||A|B|A \|\| B|
|---|---|---|---|---|---|---|
|t|t|t||t|t|t|
|t|f|f||t|f|t|
|f|t|f||f|t|t|
|f|f|f||f|f|f|


|A|B|C|(A \|\| B) && C||A|B|C|(A && B) \|\| C|
|---|---|---|---|---|---|---|---|---|
|t|t|t|t||t|t|t|t|
|t|t|f|f||t|t|f|t|
|t|f|t|t||t|f|t|t|
|t|f|f|f||t|f|f|f|
|f|t|t|t||f|t|t|t|
|f|t|f|f||f|t|f|f|
|f|f|t|f||f|f|t|t|
|f|f|f|f||f|f|f|f|

|A|!A|
|---|---|
|t|f|
|f|t|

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
* Add a damage value to the item and configuring it individually.
* Configure new signals as you like
* Render and adjust individual texts on signals, such as size, color, and positioning.
* Add sounds to signals
* Define a redstone output
* Make signals compatible with the signal box
* Use your creativity with the signals
* Add your own signal bridges (blocks)

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

## Structure of the Content Pack

A CP is generally structured like a normal resource pack for Minecraft. Only we have additional folders for our systems. The exact explanation, what is responsible for what, follows in the next chapter. You can download a CP template [here](https://cdn.discordapp.com/attachments/873898817173483520/1108003899706712085/TemplateCPV2.zip).

* assets/
    * opensignals/
        * enumdefinition/
        * lang/
        * modeldefinitions/
        * models/
            * block/contentpackname/
            * item/contentpackname/
        * signalbridge/
        * signalconfigs/
            * change/
            * default/
            * reset/
            * shunting/
            * subsidiary/
            * subsidiaryenums/
        * signalsystems/
        * sounds/contentpackname/
        * textures/
            * blocks/contentpackname/
            * items/contentpackname/
        * tools/

**Explanations**
* <u> **assets**</u> is the base folder. Must exist.
* <u> **opensignals**</u> identifies that the CP belongs to the Opensignals mod. Must exist.
* <u> **enumdefinition**</u> contains one or more files that add new setting options. Should exist.
* <u> **lang**</u> contains the translation files to your settings and signals. Should exist.
* <u> **modeldefinitions**</u> contains the files that control the behavior of your models. Should exist.
* <u> **models**</u> contains all the models for the items and the signal parts that make up the overall model. Should exist.
* <u> **signalbridge**</u> contains one or more files to register signal bridge blocks.
* <u> **signalconfigs**</u> contains possible configuration files for the signal boxes. Can exist.
* <u> **change**</u> contains configurations that are used when setting a route. Can exist.
* <u> **default**</u> contains configurations that are used when setting to an end block. Can exist.
* <u> **reset**</u> contains configurations that are used when resolving routes. Can exist.
* <u> **shunting**</u> contains configurations that are used when setting shunting routes. Can exist.
* <u> **subsidiary**</u> includes configurations for adding additional signals or signals with special instructions. Can exist.
* <u> **subsidiaryenums**</u> here can new additional signals or signals with special instructions be defined in one or more files. Can exist.
* <u> **signalsystems**</u> contains all definitions for the signal systems. Should exist.
* <u> **sounds**</u> contains all sounds and their configurations. Can exist.
* <u> **textures**</u> contains all textures that your block or item models need. Should exist.
* <u> **tools**</u> contains all definitions for self-defined selection items. Can exist.

In order to increase compatibility with other CPs and our own models and textures you should make a subfolder with your contentpackname in the folders **models/block/**, **models/item/**, **textures/blocks/** and **textures/items/**, like it is done in the structure above. Note that you have to specify this for your models as well.

Note: Except for the specified folders, no other folder should have a subfolder with your CP name, because the files in these subfolders cannot be used by our system.

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

## How do I create a CP?

In this chapter we describe how to create a CP. Thereby we explain the registration of signal systems, the setting options and the selection item. We only briefly go into the models and textures and explain how the model definition is structured. In addition, we present how to add sounds to the signals, make signals compatible with the signalbox and finally how the language files work.

The most sensible approach, in our opinion, is to first think about what signals you want to what signals you want to add. After that you should create the model and the corresponding textures including textures that should be replaced, e.g. for lamps. for lamps. If you use sounds, they can be added in the first steps, if possible, so that you can first steps, so that you have all the 'assets' you will need later. available. For the signals themselves you have to register your then selection-item and register the signal system with all its settings. After that the individual model parts must be put together and defined, how they behave, depending on the settings. behave, depending on the settings. Optionally, the signal system can then be made compatible with the signalbox and last but not least, language files must be written so that the display names in Minecraft are correct.

First of all as <u>important</u> information:
To avoid overlapping with other CPs, it is advisable to name your signal systems uniquely, e.g. 'jeronimo_hvsignal'. Therefore it is also advisable to create subfolders with your individual content pack name for the models and textures. Also, in many other places, it should be noted that the names and values should be chosen uniquely to avoid overlaps with the main mod or other customizations. Please note that these names are only internal names and may not necessarily be the display names. The display names are created through language keys and language files.

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

### Register signal system

If you want to create a new signal system, you have to register it. For this you have to create a json file with your signal system name in the **signalsystems/** folder. This file contains important information about the settings of the system, as well as the properties (PROPERTY) of the signals.

```json
{
   "systemProperties": {
        "placementToolName": "NAME",
        "canLink": "BOOLEAN",
        "isBridgeSignal": "BOOLEAN",
        "defaultItemDamage": "INT",
        "defaultHeight": "INT",
        "customNameRenderHeight": "FLOAT",
        "offsetX": "FLOAT",
        "offsetY": "FLOAT",
        "signScale": "FLOAT",
        "signWidth": "FLOAT",
        "autoscale": "BOOLEAN",
        "textColor": "INT",
        "doubleSidedText": {
            "RELATION...": "BOOLEAN"
        },
        "colors": [
            "COLOR..."
        ],
        "renderHeights": {
            "RELATION...": "FLOAT"
        },
        "signalHeights": {
            "RELATION...": "FLOAT"
        },
        "sounds": {
            "RELATION...": {
                "name": "SOUND",
                "length": "INT"
            }
        },
        "redstoneOutputs": {
            "RELATION..." : "PROPERTY"
        },
        "remoteRedstoneOutputs": {
            "RELATION..." : "PROPERTY"
        }
    },
    "seProperties": [
        {
            "name": "PROPERTY",
            "enumClass": "ENUM-LIST",
            "defaultState": "STATE",
            "changeableStage": "STAGE",
            "autoname": "BOOLEAN",
            "dependencies": "RELATION..."
        },
        {
            "name": "PROPERTY",
            "defaultState": "BOOLEAN",
            "changeableStage": "STAGE",
            "autoname": "BOOLEAN",
            "itemDamage": "INT",
            "dependencies": "RELATION..."
        }
    ]
}
```

**Explanations**

* <u> **systemProperties**</u> specifies the basic signal system settings. Must be present.
* <u> **placementToolName**</u> specifies in which selection item the signal system is registered. Must be present and is specified as a string. Here the internal name of the item must be used. Ex:
```json
"placementToolName": "signalplacer"
```
If you create your own placementtools, please note that the names are stored in lowercase, without spaces and without underscores.
* <u> **canLink**</u> specifies if you can link the signal to a controller or interlocking. Can be present. By default it is turned on (true), but can be turned off (false).
```json
"canLink": false
```
* <u> **isBridgeSignal**</u> specifies whether the signal is for signal bridge available. May be present. Default is false.
```json
"isBridgeSignal": true
```
* <u> **defaultItemDamage**</u> specifies the default amount of damage the item takes when signals are placed. This value is added to the damage value of the selected signal properties. An item has 100 damage points. It can exist and has a default value of 1. Only integers ≥ 0 are allowed.
```json
"defaultItemDamage": 1
```
* <u> **defaultHeight**</u> specifies how big the signal is. Should be present. The default value is 1. It only integers ≥ 0 are allowed. Where 0 corresponds to a height of 1 block.
```json
"defaultHeight": 1
```
* <u> **customNameRenderHeight**</u> Displacement of the rendered text on the vertical axis. Can be present. Activates the rendered text if it is present. Decimal numbers are allowed.
```json
"customNameRenderHeights": 1.4
```
* <u> **offsetX**</u> Shifts the rendered text to left-right. Can be present. Is bound to the customNameRenderHeight. The default value is 0. Decimal numbers are allowed.
```json
"offsetX": -0.3
```
* <u> **offsetY**</u> Displacement of the rendered text back and forth. Can be present. Is bound to the customNameRenderHeight. The default value is 0. Decimal numbers are allowed.
```json
"offsetY": 0.15
```
* <u> **signScale**</u> specifies the magnification factor of the text size. Can be present. Is bound to the customNameRenderHeight. The default value is 1. Decimal numbers are allowed.
```json
"signScale": 3.5
```
* <u> **signWidth**</u> specifies the width of the text field in font pixels. Can be present. Is bound to the customNameRenderHeight. The default value is 22. Decimal numbers are allowed.
```json
"signWidth": 22
```
* <u> **autoScale**</u> determines whether the size of the rendered text should be automatically scaled. It can exist and has a default value of false, meaning it is turned off. However, it can also be enabled by setting it to true.
```json
"autoScale": false
```
* <u> **textColor**</u> represents the color of the rendered text. It can exist and only decimal numbers for colors are allowed. You can find the corresponding decimal value for a color on websites such as [Hexadecial / Decimal Colors](https://www.mathsisfun.com/hexadecimal-decimal-colors.html).
For example, if you want to use the color white, you would set a decimal value of 16777215 or black has the value 0.
```json
"textColor": 16777215
```
* <u> **doubleSidedText**</u> specifies whether the text should be displayed on the other side of the specified signal. It can exist. You can make multiple entries for different signals if needed.
```json
"doubleSidedText": {"config(SH_HIGH.HIGH)": true}
```
* <u> **colors**</u> is the color for tint indices in models. Can be present. The first number in the list is index 0, the second number is index 1, etc. The decimal numbers (16777215 - white) of the colors are allowed. The value of the color can be found on the website [Hexadecial / Decimal Colors](https://www.mathsisfun.com/hexadecimal-decimal-colors.html). We will discuss the tint index in more detail in [Models and textures](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#models-and-textures).
```json
"colors": [16777215, 0]
```
* <u> **renderHeights**</u> specifies under which conditions (RELATION) the default height (FLOAT) of the rendered text should be overwritten. Can be present. Several entries can be made. Decimal numbers are allowed.
```json
"renderHeights": {"config(SH_HIGH.HIGH)": 2.373}
```
* <u> **signalHeights**</u> defines under which conditions (RELATION) the defaultHeight of the signals is overwritten. Can be used. Several entries can be made. Integers ≥ 0 are allowed.
```json
"signalHeights": {"config(SH_HIGH.HIGH)": 2}
```
* <u> **sounds**</u> specifies the conditions (RELATION) under which a sound (SOUND) should be played and should be repeated (INT). Can be present. Several entries can be made. SOUND is the internal sound name. INT specifies the time length of the sound in ticks. Where 20 ticks correspond to one second. The value must only be specified if the sound should repeat after the specified time. The value should be the exact length of the sound.
```json
  {
        "sounds": {
            "config(ac_blink_light.TRUE)": {
                "name": "andreas_cross",
                "length": 84
            }
        }
    }  
```
* <u> **redstoneOutputs**</u> specifies under which conditions (RELATION) and which signal properties (PROPERTY) is bound. redstoneOutputs is when you interact with the signal directly, by right-clicking, to toggle a redstone output. Can be present. Several entries can be made.
```json
"redstoneOutput": {"config(manual.TRUE)": "powered"}
```
* <u> **remoteRedstoneOutputs**</u> specifies under which conditions (RELATION) and which signal properties (PROPERTY) is bound. remoteRedstoneOutputs is when you interact with the signal via a signal controller to toggle a redstone output. Can be present. Several entries can be made.
```json
"remoteRedstoneOutput": {"config(manual.FALSE)": "powered"}
```
* <u> **seProperties**</u> lists the individual signal properties (PROPERTY). Signal properties are the individual components on a signal that you should be able to set. Must be present. But can contain an empty list [ ] or several entries.

* <u> **name**</u> is the internal name of the respective signal property (PROPERTY). Must be present.
```json
"name": "combisignal_distant"
```
* <u> **enumClass**</u> specifies the list of setting options for this property. Should be present, if you have multiple setting options. If a signal property can only be switched on or off, Boolean can also be used, then enumClass is not specified.
```json
"enumClass": "KSDistant"
```
* <u> **defaultState**</u> specifies the default setting of the property. Must be present. If an enumClass is specified, a valid value from the settings list must be specified. The structure and function is explained in more detail in [Enum Definition/Setting Options](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#enum-definitionsetting-options). If it is a Boolean, 'true' or 'false' must be specified.
```json
"defaultState": "OFF"
```
or
```json
"defaultState": true
```
* <u> **changeableStage**</u> specifies where to change this signal property. Should be present. Default setting is APISTAGE. Possible stages are:
    * **APISTAGE**: Is in both the selection item and the signal controller.
    * **GUISTAGE**: Is only in the selection item.
    * **APISTAGE_NONE_CONFIG**: Is only in the signal controller.
```json
"changeableStage": "GUISTAGE"
```
* <u> **autoname**</u> specifies whether to name the settings as specified in the game or whether to change them manually in the language file. Can be specified. Default value is 'false' so off.
```json
"autoname": true
```
* <u> **itemDamage**</u> specifies the default amount of damage the item takes when placing signals. It considers the damage value of the signal system and other signal properties. An item has 100 damage points. It can exist and has a default value of 1. Only integers ≥ 0 are allowed.
```json
"itemDamage": 1
```
* <u> **dependencies**</u> specifies to which conditions (RELATION) the signal property is bound. Can be present. The method is explained in more detail in [funtions](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#functions).
```json
"dependencies": "config(KOMBITYPE.DISTANT)"
```

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

### Enum Definition/Setting Options

With the setting options it is possible to accept several values for a signal property, e.g. for signal aspects. For this you have to create an enums.json file in the **enumdefinition/** folder where lists of setting options are created.

The name of the list must be unique to avoid overlapping with other CPs.
```json
{
    "KSDistant": [
        "OFF", "KS1", "KS1_BLINK", "KS2"
    ],
    "HP": [
        "OFF", "HP0", "HP1", "HP2", "SHUNTING"
    ]
}
```

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

### Creating a placement tool

You can create your own selection item that can be used to place your signal systems. To do this, you need to create a tools.json in the **tools/** folder that contains a list of selection items. When you register a new selection item, you need an item model and an item texture.
```json
{
    "placementtools": ["PLACEMENT_TOOL"]
}
```

This tool would now be stored internally as 'placementtool'. Normally you only need one selection item. You may access already existing ones, but for the sake of clarity we recommend to create a separate placement tool for your signal systems for each CP. Your tool should have a unique name, so that it does not overlap with other CPs. overlaps with other CPs.

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

### Models and textures

At the current time, our system only supports valid Json block models. Therefore we recommend to work with Blockbench for modeling. Textures can also be created and edited with Blockbench or with other image editors like GIMP. Due to the fact that there are plenty of tutorials on the internet on how the programs work, we will not go into detail on how to create models and textures. Only we will explain a few peculiarities that exist with the Json files in more detail.

It is best that you do not model the signal as a whole. All parts that are later switchable, replaceable or have other functions must each be made as an extra model. These will then be combined in the model definition to a signal with the signal with the respective setting options.

The textures should be stored in **textures/blocks/yourcontentpack/** and the models in **models/block/yourcontentpack/** to avoid overlaps with other CPs.
There are still 2 special features for models. On the one hand a tintindex can be defined for a texture and on the other hand the texture variable in the [models definition](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#creating-a-model-definition) can be used for exchange textures.
```json
{
    "textures": {
        "1": "opensignals:blocks/default/shield_black",
        "15": "opensignals:blocks/zs3/off",
        "overlay": "opensignals:blocks/zs3/z10",
        "particle": "opensignals:blocks/default/shield_black"
    },
    "elements": [
        {
            "name": "overlay",
            "from": [5.5, 1, 3.9],
            "to": [10.5, 8, 3.9],
            "faces": {
                 "north": {"uv": [0, 0, 5, 7], "textures": "#overlay", "tintindex": 1}
            }
        },
        {
            "..."
        }
    ]
} 
```
**Tintindex**

The tint index is a "coloring index" that can be used to recolor textures afterwards. The number indicates the respective entry in the colors list in the [signal system](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#register-signal-system). The first entry has the index 0.

Usually this feature is only used for special cases and is not used regularly.

**Texture variables**

The texture variables can be used to overwrite the textures for various settings. This is done in [model definition](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#creating-a-model-definition) by defining a new texture for the given texture variable. Of course, the texture variable can also be renamed in order to better assign it to itself.

**Luminous textures**

If OptiFine is installed, textures can be used which have a glow effect ('emissive'). For this, the corresponding textures must be duplicated in the same folder and a file must contain '_e' at the end of the name. Example: **texture.png** and **texture_e.png**. Also 'Emissive-Texture' must be activated in the OptiFine settings. must be activated.

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

### Creating a Model Definition

In the model definition, the individual models are combined to form a signal system. Conditions can also be specified for when individual models are displayed. Furthermore, exchange textures can be specified.
```json
{
    "textures": {
        "VAR...": "TEXTUREFILE"
    },
    "models": {
        "MODELFILE...": {
            "textures": [
                 {
                      "loadOFFstate": "BOOLEAN"
                      "blockstate": "RELATION",
                      "retexture": {
                          "VARIABLE...": "VAR || TEXTUREFILE"
                      },
                      "extentions": {
                          "EXTENTION.json...": {
                              "PROPERTY": "VARIABLE"
                          }
                      },
                      "x": "INT",
                      "y": "INT",
                      "z": "INT"
                 },
                 {
                     "..."
                 }
            ],
            "x": "INT",
            "y": "INT",
            "z": "INT"
        }
    }
}
```

**Explanations**
* <u> **textures**</u> Here texture files (TEXTUREFILE) can be stored temporarily in internal variables (VAR), so that the texture file does not have to be specified everywhere. The texture file is the path + filename. Can be present. May contain multiple entries.
```json
"texture1": "opensignals:blocks/path/texture1"
```
* <u> **models**</u> The individual models (MODELFILE) for the signal system are listed here. Conditions for block states and exchange textures can be defined for the models. Must be present. The MODELFILE consists of "folder"/"file "starting from "models/blocks/".
```json
"models": {"ks/ks_ne2": {"..."}}
```
* <u> **textures**</u> is a list of elements. Must be present, can contain multiple elements as well as an empty list.
```json
"textures": [{"..."}]
```
* <u> **loadOFFstate**</u> indicates whether a specified off/off state should be loaded. Can be present. Default value is true so on.
```json
"loadOFFstate": true
```
It is important that if you set loadOFFState to false, that you also have a value in your EnumClass that is OFF, otherwise this will not work.
* <u> **blockstate**</u> contains conditions (RELATION) when this model or block state should be loaded. Must be present. Can be left empty. The methods are explained in more detail in [funtions](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#functions).
```json
"blockstate": "with(COMBISIGNAL.OFF)",
"blockstate": "has(KOMBITYPE)",
"blockstate": "hasandis(NE2)"
```
* <u> **retexture**</u> allows to exchange single textures in a model. This allows, for example, partial models for different signal terms to be reduced to one partial model. Can be present. VARIABLE is the texture variable from the model. VAR is the internal texture variable defined under "textures", alternatively the texture file (TEXTUREFILE) can be specified directly.
```json
"retexture": {"1": "texture1"}
```
* <u> **extentions**</u> is an extension. It allows certain things that are common to multiple signal systems to be swapped out to their own files. The extension file (EXTENTION) is in the **modeldefinitions/** folder and must be named as follows: **test.extention.json** VARIABLE is the texture variable from the model. PROPERTY specifies the associated signal property. Can be present. May contain multiple elements.
```json
"extentions": {"test.json": {"TEST_PROPERTY": "3"}}
```
* <u> **x**</u> Left-right shift of partial model or block state. Can be present. The default value is 0. Decimal numbers are allowed.
```json
"x": 0
```
* <u> **y**</u> Vetical displacement of the partial model or block state. Should be present. The default value is 0. Decimal numbers are allowed.
```json
"y": 0
```
* <u> **z**</u> Shift the partial model or block state back and forth. Can be present. The default value is 0. Decimal numbers are allowed.
```json
"z": 0
```

***

In the following the extention file is presented.
```json
{
    "extention": {
        "ENUM...": "TEXTUREFILE"
    }
}
```
**Explanations**
* <u> **extention**</u> is an extension for the model definition. With it, certain things can be separated from the model definition, which are the same in several signal systems and thus do not have to be listed several times. TEXTUREFILE is the path to the texture file. ENUM is the setting from the setting list enum/enums.json for which the respective texture is valid. Can contain several entries. Does not have to exist.
```json
"extention": {"WRW": "opensignals:blocks/mast_sign/wrw"}
```
We use this feature e.g. for the mast signs, since this is present at each light signal system. However, this is usually not required and can be omitted for the sake of simplicity.

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

### Adding sounds

To add sounds to the signals, they must be placed in the **sounds/** folder.

It is recommended to create a subfolder with the contentpack name to increase the compatibility to other CPs.

The respective sound must still be registered in the **sounds.json**, which is located in the **opensignals/** main folder.
```json
{
    "SOUND": {"category": "block", "sounds": [{"name": "opensignals:CONTENTPACKNAME/FILE"}]},
    "andreas_cross": {"category": "block", "sounds": [{"name": "opensignals:andreas_cross"}]}
}
```


*** 

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

### Signal Configs for the Signalbox

To make the signals compatible with the signal box, it needs to be informed which signal aspects should be shown in which situations. First, the folder structure will be presented, and then we'll delve into the individual systems. For each signal system, a separate file needs to be created.

#### Folder structure

The files for the signal boxes are located in the following subfolders.

* signalconfigs/
    * change/
    * default/
    * reset/
    * shunting/
    * subsidiary/
    * subsidiaryenums/

* <u> **change/**</u> contains information on what the signal should display based on the aspect of the next signal.
* <u> **default/**</u> contains information on what the signal should display when the next signal is a dummy signal.
* <u> **reset/**</u>  contains information on what the signal should display when the route is being resetted.
* <u> **shunting/**</u> contains information on what the signal should display when a shunting route is being set.
* <u> **subsidiary/**</u> contains information for signals with special tasks or additional signals.
* <u> **subsidiaryenums/**</u> is where new additional signals or signals with special tasks can be added if they haven't been defined elsewhere already.

#### reset config

The "reset" setting is the configuration that is loaded when the route of the signal is withdrawn. Therefore, it is recommended to always display a "Stop" aspect in this setting.

```json
{
    "currentSignal": "SIGNALSYSTEM",
    "values": {
        "RELATION...": ["PROPERTY.ENUM..."],
        "..."
    }
}
```

* <u> **currentSignal**</u> is the name of the current signal system.
* <u> **values**</u> is an assignment of interlocking settings and a list of signal properties (PROPERTY) and their corresponding value (ENUM). "true" is always active.
<u>important:</u>
It is also recommended to set all other parts of the signal to an "OFFState". See the following example.

```json
{
    "currentSignal": "hvsignal",
    "values": {
        "true": ["stopsignal.HP0", "hphome.HP0", "hpblock.HP0", "distantsignal.VR0",
        "zs3.OFF", "zs3v.OFF", "zs1.FALSE", "zs7.FALSE"],
        "!config(HPTYPE.OFF)": ["distantsignal.OFF"]
    }
}
```

#### default config

The "default" setting is loaded when the next signal does not exist or is a dummy signal, meaning it does not provide any additional information. 

```json
{
    "currentSignal": "hvsignal",
    "values": {
        "speed(<.1) || speed(>.15)": ["stopsignal.HP1", "hphome.HP1", "hpblock.HP1"],
        "speed(==.1)": ["zs3.Z1", "stopsignal.HP2", "hphome.HP2", "hpblock.HP1"],
        "speed(==.2)": ["zs3.Z2", "stopsignal.HP2", "hphome.HP2", "hpblock.HP1"],
        "speed(==.3)": ["zs3.Z3", "stopsignal.HP2", "hphome.HP2", "hpblock.HP1"],
        "speed(==.4)": ["stopsignal.HP2", "hphome.HP2", "hpblock.HP1"],
        "speed(==.5)": ["zs3.Z5", "stopsignal.HP2", "hphome.HP2", "hpblock.HP1"],
        "speed(==.6)": ["zs3.Z6", "stopsignal.HP2", "hphome.HP2", "hpblock.HP1"],
        "speed(==.7)": ["zs3.Z7", "stopsignal.HP1", "hphome.HP1", "hpblock.HP1"],
        "speed(==.8)": ["zs3.Z8", "stopsignal.HP1", "hphome.HP1", "hpblock.HP1"],
        "speed(==.9)": ["zs3.Z9", "stopsignal.HP1", "hphome.HP1", "hpblock.HP1"],
        "speed(==.10)": ["zs3.Z10", "stopsignal.HP1", "hphome.HP1", "hpblock.HP1"],
        "speed(==.11)": ["zs3.Z11", "stopsignal.HP1", "hphome.HP1", "hpblock.HP1"],
        "speed(==.12)": ["zs3.Z12", "stopsignal.HP1", "hphome.HP1", "hpblock.HP1"],
        "speed(==.13)": ["zs3.Z13", "stopsignal.HP1", "hphome.HP1", "hpblock.HP1"],
        "speed(==.14)": ["zs3.Z14", "stopsignal.HP1", "hphome.HP1", "hpblock.HP1"],
        "speed(==.15)": ["zs3.Z15", "stopsignal.HP1", "hphome.HP1", "hpblock.HP1"],
        "true": ["distantsignal.VR0", "zs3v.OFF"],

        "zs2value(A)": ["zs3.A"],
        "zs2value(B)": ["zs3.B"],
        "zs2value(C)": ["zs3.C"],
        "...": ["..."],
        "zs2value(ZS6)" : ["zs3.ZS6"],
        "zs2value(ZS13)": ["zs3.ZS13"]
    }
}
```

* <u> **currentSignal**</u> is the name of the current signal system.
* <u> **values**</u> is an assignment of signal box settings to a list of signal properties (PROPERTY) and their corresponding values (ENUM).
<u>info:</u>
In this case, the signal aspects should always be filtered based on the set speed in the route. If the speed is ≤ 0 or > 15, it means there is no speed restriction. The value "true" is always enabled. Additionally, the values for the additional signals will be set.

#### change config
The "change" setting is loaded when a target signal exists, providing information about its state, and the current signal reacts accordingly. Depending on the information received, the current signal needs to be configured on how it should respond.
<u>info:</u>
The ideal filename should include the names of both the current and target signals to distinguish them accordingly. Files can also be created for the merging of signal systems, such as from HV (current) to KS (next) signals.

```json
{
    "currentSignal": "SIGNALSYSTEM",
    "nextSignal": "SIGNALSYSTEM",
    "savedPredicates": {
        "VARIABLE...": "RELATION..."
    },
    "values": {
        "map(VARIABLE)...": ["PROPPERTY.ENUM..."],

        "signalRepeater(true)": ["PROPPERTY.ENUM..."],
        
        "RELATION": ["PROPPERTY.ENUM..."],

        "speed(XYZ)": ["PROPPERTY.ENUM..."],

        "zs2value(XYZ)": ["PROPPERTY.ENUM..."]
    }
}
```

* <u> **currentSignal**</u> is the name of the current signal system.
* <u> **nextSignal**</u> is the name of the next signal system.
* <u> **savedPredicates**</u> can store conditions (RELATION) using the config() method in user-defined variables when there are code snippets that occur repeatedly but you don't want to rewrite them every time. This feature can be utilized to simplify the code and make it more efficient by reusing the saved conditions whenever needed. Can be exist.
* <u> **values**</u> is an assignment of signal box settings to a list of signal properties (PROPERTY) and their corresponding values (ENUM).
    * <u> **map(VARIABLE)**</u> retrieves the stored values (RELATION) for the respective variable, taking the information from the next signal. It allows you to access and use the saved values for further processing or decision-making based on the information provided by the next signal.
    * <u> **signalRepeater(true)**</u> if the distant signal is a repeater, this can be set in the signal box. To ensure that the signal images are shown correctly, you must specify here what should be shown. signalRepeater(true) can be combined with map(VARIABLE).
    * <u> **RELATION**</u> specifies the condition directly using the config() method, taking the information from the next signal. 
    * <u> **speed(XYZ)**</u> represents the set speed in the current route, taking the information from the current route.
    * <u> **zs2value(XYZ)**</u> sets the subsidiary signal values for the current route. It takes the information from the current route.

```json
{
    "currentSignal": "hvsignal",
    "nextSignal": "hvsignal",
    "savedPredicates": {
        "stop": "config(stopsignal.HP0) || config(stopsignal.SHUNTING) || config(hphome.HP0) || config(hphome.HP0_ALTERNATE_RED) || config(hpblock.HP0)",
        "drive": "config(stopsignal.HP1) || config(hphome.HP1) || config(hpblock.HP1)",
        "slow": "config(stopsignal.HP2) || config(hphome.HP2)"
    },
    "values": {
        "map(stop)": ["distantsignal.VR0", "zs3v.OFF"],
        "map(drive)": ["distantsignal.VR1"],
        "map(slow) && signalRepeater(true)": ["distantsignal.VR2"],
        
        "(config(zs3.Z1) || config(zs3plate.Z1))": ["zs3v.Z1"],
        "(config(zs3.Z2) || config(zs3plate.Z2))": ["zs3v.Z2"],
        "...": ["..."],
        "(config(zs3.Z15) || config(zs3plate.Z15))": ["zs3v.Z15"],

        "speed(<.1) || speed(>.15)": ["stopsignal.HP1", "hphome.HP1", "hpblock.HP1"],
        "speed(==.1)": ["zs3.Z1", "stopsignal.HP2", "hphome.HP2", "hpblock.HP1"],
        "speed(==.2)": ["zs3.Z2", "stopsignal.HP2", "hphome.HP2", "hpblock.HP1"],
        "...": ["..."],
        "speed(==.15)": ["zs3.Z15", "stopsignal.HP1", "hphome.HP1", "hpblock.HP1"],

        "zs2value(A)": ["zs3.A"],
        "zs2value(B)": ["zs3.B"],
        "zs2value(C)": ["zs3.C"],
        "...": ["..."],
        "zs2value(ZS6)" : ["zs3.ZS6"],
        "zs2value(ZS13)": ["zs3.ZS13"],

        "config(zs3.A)": ["zs3v.A"],
        "config(zs3.B)": ["zs3v.B"],
        "config(zs3.C)": ["zs3v.C"],
        "...": ["..."]
    }
}
```

#### shunting config

The "shunting" setting is used for shunting signals and main signals with shunting functions to indicate shunting movements.

```json
{
    "currentSignal": "hvsignal",
    "values": [
        "stopsignal.SHUNTING"
    ]
}
```

* <u> **currentSignal**</u> is the name of the current signal system.
* <u> **values**</u> is an assignment of signal box settings to a list of signal properties (PROPERTY) and their corresponding values (ENUM).

#### subsidiary config

The "subsidiary" setting specifies which subsidiary signals should be displayed when they are enabled. This setting is specifically used for the additional signals that can be directly activated by right-clicking on the signal.

```json
{
    "currentSignal": "hvsignal",
    "allStates": {
        "ZS1": ["zs1.TRUE"],
        "ZS7": ["zs7.TRUE"],
        "ZS8": ["zs3.ZS8"],
        "ZP9": ["zs3.ZP9"]
    } 
}
```

* <u> **currentSignal**</u> is the name of the current signal system.
* <u> **allStates**</u> specifies the signal properties (PROPERTY) along with their corresponding values (ENUM) to be loaded for different subsidiary signals.

In the "subsidiaryenums" section, you can also add your own additional signals in a separate file, which can be activated manually and defined in the Subsidiary Config for the respective signal systems. The standard entries are always available. Several entries can be made.

```json
{
    "subsidiaryStates": [
        {
            "name": "NAME",
            "showSubsidiaryAtSignal": "SIGNALASPECT",
            "isCountable": "BOOLEAN"
        },
        {
        "..."
        }
    ]
}
```

* <u> **name**</u> specifies the name of the subsidiary signal.
* <u> **showSubsidiaryAtSignal**</u> specifies what the signal in the signal box should look like when the subsidiary signal is active. The following values can be entered: _SIGNAL_RED_, _SIGNAL\_GREEN_, _SIGNAL\_OFF_
* <u> **isCountable**</u> specifies whether the counter should count the operation of this signal or not.

```json
{
    "subsidiaryStates": [
        {
            "name": "Zs1",
            "showSubsidiaryAtSignal": "SIGNAL_RED",
            "isCountable": true
        }
    ]
}
```

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

### Signalbridges

To create your own signal bridge with your own blocks, these must be registered, as described below.

Note: If you want to create your own signals or signal systems for signal bridges, the entry '"isBridgeSignal": true' must be added to the signal system file in the SystemProperties.

The file can have any name and is structured as follows:

Register signal bridge blocks
```json
{
    "BLOCKNAME": {
        "type": "TYPE"
    },
    "...": {
    }
}
```

* <u> **blockname**</u> specifies the name of the block. The name must be unique.
* <u> **type**</u> specifies the type of signal bridge block. The following values can following values can be entered: BASE, MAST, MAST_HEAD, CANTILEVER, CANTILEVER_END

Register signal bridge blocks example
```json
{
    "signalbridge_mast": {
        "type": "MAST"
    },
    "signalbridge_cantilever": {
        "type: "CANTILEVER"
    }
}
```

Blockstate files must be created for the signal bridge blocks with the variants
* facing = east,
* facing = north,
* facing = south,
* facing = west.
We will not go into blockstate files in detail here. You can find more information on the Internet if you look at how a standard Minecraft resource pack is structured. Or take a look at existing blockstate files in the signal mod. The following example is given:

Example of a blockstate file for signal bridges
```json
{
    "variants": {
        "facing=east": {
            "model": "opensignals:block/signalbridge/default/signalbridge_base",
            "y": 90
        },
        "facing=north": {
            "model": "opensignals:block/signalbridge/default/signalbridge_base"
        },
        "facing=south": {
            "model": "opensignals:block/signalbridge/default/signalbridge_base",
            "y": 180
        },
        "facing=west": {
            "model": "opensignals:block/signalbridge/default/signalbridge_base",
            "y": 270
        }
    }
}
```

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)

### Creating language files

For the translations and display names in the game, the internal language keys with translation must be specified in the language file. There should always be the English (**en_us**) file, because this is the default of Minecraft. In addition, you can specify other translations, such as German (**de_de**).

Note: For Minecraft version 1.12 and earlier, the language files are stored in the custom **.lang** format. From Minecraft version 1.13 onwards then in **.json** format.

The best way to find out the language keys is to start the game without these files and take a close look at your signals in the selection item as well as in the signal controller and note the 'keys'.

Language file in json format.
```json
{
    "block.opensignals.kssignal": "Ks - Combination signal"
}
```
Language file in Lang format.
```
tile.kssignal.name=Ks Signal
```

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

We'll announce a recommendation for release later. But what we can already recommend is to upload the CP as a resource pack on CurseForge. It would be desirable for you to share your CP with the community, as we also share our mod with the community and have an open-source approach. If you let us know, we will [link](https://github.com/MrTroble/Open-Signals/wiki/Content-Packs) your pack to us as well, as long as it adheres to our conventions.

***

[To Top](https://github.com/MrTroble/Open-Signals/wiki/content-pack-documentation#content-pack-documentation)