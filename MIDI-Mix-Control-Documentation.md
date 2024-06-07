## Introduction

### 1.1 Purpose

MIDI Mix Control is an Unreal Engine 5 plugin that leverages the [Editor Utility Widget](https://dev.epicgames.com/documentation/en-us/unreal-engine/editor-utility-widgets-in-unreal-engine?application_version=5.3) system. It allows a user to control their audio modulation mixes with their MIDI controllers while also providing a user-friendly interface that provides real-time feedback.

## System Overview

### 2.1 Architecture

MIDI Mix Control serves the user by easily creating a bridge between Unreal Engine's [MIDI Device Support](https://dev.epicgames.com/documentation/en-us/unreal-engine/midi-in-unreal-engine?application_version=5.3) and a user's MIDI control devices. It currently only supports Unreal Engine's [Audio Modulation](https://dev.epicgames.com/documentation/en-us/unreal-engine/audio-modulation-in-unreal-engine?application_version=5.3) system as a means to control the overall volume of different elements in a project's soundscape. 

### 2.2 Dependencies

Required plugins: MIDI Mix Control depends on Unreal Engine's official Audio Modulation, MIDI Device, Editor Scripting Utilities, and Sound Utilities plugins. As these dependencies are already embedded into the plugin descriptor, they are installed and enabled automatically during the installation of MIDI Mix Control. 

MIDI Control Surfaces: While MIDI Mix Control is made to work with external MIDI controllers, it has a user-friendly interface to control and observe real-time changes in Control Bus Mix profiles the user selects. For this reason, theoretically it is possible to use this plugin without any MIDI controllers as well, but this approach is not recommended as there might be unpredictable bugs and behaviors occurring. 

## Installation Guide

### 3.1 Prerequisites

Unreal Engine versions: 5.3.2 or 5.4.2 (please make sure to download the correct version of the plugin to install into your engine)

### 3.2 Installation Steps

#### 3.2.1 Itch.io

1. Unzip the plugin file you downloaded to a place of your choosing. 
2. Go to the relevant engine plugin folder, depending on your engine version this will be `[Your Install Directory]\Epic Games\[Engine Version]\Engine\Plugins`

 - For example, if my Unreal Engine version 5.3 is installed on my D drive, under Program Files, the correct directory would be `D:\Program Files\Epic Games\UE_5.3\Engine\Plugins`

Once you are inside the Plugins folder, if you already have a Marketplace folder, navigate into that, and if you don't have one, please create one and open it. 
 
 - Current directory would be `D:\Program Files\Epic Games\UE_5.3\Engine\Plugins\Marketplace`

Now please copy and paste the unzipped plugin folder inside the Marketplace directory. Make sure the unzipped plugin has the structure of MIDIMixControl\[All Plugin Contents] and not another structure due to unzipping to a specific directory.

 - Now the final directory structure should be `D:\Program Files\Epic Games\UE_5.3\Engine\Plugins\Marketplace\MIDIMixControl`

As MIDI Mix Control is made and structured as an engine plugin, now you can easily enable/disable it for your projects by using the Plugins window under Edit/Plugins from the toolbar. 

![image](https://github.com/Pure-Poetry-Studio/Midi-Mix-Control/assets/6593585/a9eb50cd-2a34-4902-be39-b4476e443b71)

 _make sure to restart the editor after you enable the plugin_

![image](https://github.com/Pure-Poetry-Studio/Midi-Mix-Control/assets/6593585/1e35201b-25f4-49cc-8d9a-68b16d3c3e25)



#### 3.2.2 Epic Marketplace 
After download, just press the "Install to Engine" button and choose the right version matching your installed Unreal Engine 5 version. The plugin will be installed, and you can easily enable/disable it from the Plugins window under Edit/Plugins from the toolbar.


## Usage Guide

 - **_If you would like a sample project you can test the plugin on to experience the steps outlined below, please [download the correct version of MIDI Mix Playground sample project here](https://drive.google.com/drive/folders/1XPoJcuZaC_ce81pPnAVX-dO0jBvkcc34) and open it in Unreal Engine._**

### 4.1 User Interface Overview

![image](https://github.com/Pure-Poetry-Studio/Midi-Mix-Control/assets/6593585/27944325-98ac-4273-8fb8-70b8dc21bec5)


MIDI Mix Control has three main sections, 

- On top left, you can find dedicated buttons to save/reset plugin settings, deactivating solo/all mixes, selecting different mixes to control, or change your midi controller and/or it's knob/fader assignment as necessary.
- On top middle, you can see a grid of Control Bus Mix profiles, you can easily save/load profiles up to 10 (11, including the default profile) to test different gameplay/audio scenarios with click of a button. 
- On bottom, you will see a dedicated row of channel strips, these channels are automatically populated from the selected Control Bus Mix during first load (if you have saved plugin data) or when a Control Bus Mix is selected from the dropdown. These channel strips react in real-time to the movements of your midi controller fader/knobs and can also be controlled via mouse pointer.





### 5.2 User Authentication

### 5.3 Core Functionality

### 5.4 Advanced Features

### 5.5 Troubleshooting



## Release Notes

### 9.1 Release Notes

### 9.2 Known Issues and Limitations


## Support and Maintenance

### 10.1 Troubleshooting Guide

### 10.2 Frequently Asked Questions (FAQs)

### 10.3 Contact Information


## Change Log

### 11.1 Version History

### 11.2 Change Summary



## Glossary

### 12.1 Terms and Definitions
