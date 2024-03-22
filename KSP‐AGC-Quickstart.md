# KSP-AGC Installation guide

Welcome to the Wiki of the KSP-AGC addon for Kerbal Space Program Version 1.12.x

In the quick start guide we will cover a few things


1. Requirements and Prerequisites 
2. Installation
3. First start

# Installing KSP-AGC

## Dependencies/Requirements/Prerequisites

In order to use KSP-AGC you need

Kerbal Space Program version 1.12 or above
ModuleManager
the kOS mod

## Installing to the KSP folder

Ways to install KSP-AGC

This can be do in one of two ways, the first way involves going to the Releases of the KSP-AGC project at
https://github.com/Evie-dev/KSP-AGC/releases

The second way is by downloading the master branch of the project from
https://github.com/Evie-dev/KSP-AGC

### From releases

Download the file named "kOS-AGC.zip" from the latest release or pre-release whichever you may prefer, then unpack the zip file using a program of your choice, I would recommend using 7zip the program i used to create the zip files.


<img width="528" alt="image" src="https://github.com/Evie-dev/KSP-AGC/assets/153245595/313ec61d-5b9c-4ceb-8853-ffcefc0e5800">

Inside, you will see a few files, to install you want to open the kOS-AGC file in the archived zip.

After doing so, navigate to your KSP installation directory, and copy the folders "GameData" and "Ships" into it.
If you are prompted to overwrite files, you should do so.

### From Master branch

The Master branch installation is relatively the same as the above described release installation method, to do this, press on green button with "<> Code" and then "Download ZIP"

After downloading the ZIP, copy the files named "GameData" and "Ships" into your KSP directory, once again replacing files if prompted to do so.

You have installed KSP-AGC and can now start KSP

# First start

With KSP-AGC Installed you are ready to start using the Apollo Guidance Computer.  Go into the VAB and create a craft, ensure that this craft has a kOS CPU, you can check this through the part action window

<img width="165" alt="image" src="https://github.com/Evie-dev/KSP-AGC/assets/153245595/a3897793-fbf4-4140-9443-42352a0519f8">

Here we see the kOS CPU in the VAB.  If you wish for the AGC to start up at launch or when you load the craft, change the "boot file" parameter to display this

<img width="164" alt="image" src="https://github.com/Evie-dev/KSP-AGC/assets/153245595/333b47e9-be5c-4bf7-9309-a285a04c47dc">

Launch the vessel and press the "1" key on your keyboard, this should bring up a window which looks like this:

<img width="210" alt="image" src="https://github.com/Evie-dev/KSP-AGC/assets/153245595/b0d12123-3475-47a6-b40b-51acd947fc4c">

Alternatively you can click on the Apollo CSM Capsule and you should find this toggle:

<img width="162" alt="image" src="https://github.com/Evie-dev/KSP-AGC/assets/153245595/689d123b-2ee8-499a-b9c5-97b74008dbf0">


For the sake of this quick start, we will display the time since first boot up.

to do this, press the VERB key on the GUI keyboard, then 16.  It should show "16" under the green "VERB" bar.  Next, press "NOUN" and 36.  Then you can press the "ENTR" key

You will now see the entire display section show something similar to this

<img width="206" alt="image" src="https://github.com/Evie-dev/KSP-AGC/assets/153245595/26442560-2e64-4a8e-92cc-75744a819f04">

In a more readable format, this displays

0 Hours

3 Minutes

29.94 seconds

Another thing we can do is perform a test of the display, to do this, press VERB, when you press verb you will observe that the "KEY REL" indicator is flashing.  You may Ignore that, but essentially if you were to press the "KEY REL" button it will return to displaying Verb 16, Noun 36.

<img width="199" alt="image" src="https://github.com/Evie-dev/KSP-AGC/assets/153245595/3e3a619e-2fa2-48a8-9872-60f6444a5c1a">

After the "VERB" display has been blanked, you can enter "35" and then press "ENTR".  Notice how All the registers start displaying 8s in them, and that the indicator panel lights up.  After about 8 seconds, the indicator panels will go blank.