## Inspection - Yearly, Boring, but VERY First Tasks

A note before moving forward.   This is a living document.   What this means is it’s not perfect and will continue to grow as we learn new things.    Technology changes so rapidly, what worked one time might have changed causing a step or the whole set of instructions to change.    With that in mind, don’t just wipe out instructions since we have various versions of different hardware and software.   Always try to add new instructions for new versions or update instructions if the current instructions don’t work for the version of the hardware.

Also, this is not intended to be your only source of information.   While this is a good starting point, it does not know everything.   Search, ask questions, read, research, etc.   You’ll have limitations in software, but that doesn’t mean you find a way to do something.   Usually, the more limits and rules you have against you allows you to be more creative in the way you use what you can use.
Batteries - The Robot Powerhouse
Owners: Navigation, possibly Electrical

When robotics season starts:
* Setup the battery cart
* Start charging the robot batteries.
* Plug in navigation laptops
* D.H.D (Dial Home Device)
* S.H.E.L.L.D.O.N
* Watch Tower
* Any others we have

## Windows Updates
**Owners**: Navigation

Start each FRC laptop and if it doesn’t prompt for Windows Update, then do the following:

Select the Start  button, and then go to Settings  > Update & Security  > Windows Update.

Make sure to update Windows before doing any other software updates.   If you do it after, there’s a chance you’ll have to redo the software installs and updates for the newest version of Windows patches.

## Test Boards
**Owners**: Electrical, Navigation

Before updating, things we need or have the hardware connected per the FIRST wiring diagram found here: [https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-1/intro-to-frc-robot-wiring.html](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-1/intro-to-frc-robot-wiring.html).   

Things that should be setup are:
* roboRIO
* Radio
* Power Distribution Panel (PDP)
* Voltage Regulator Module (VRM)
* Pneumatics Control Module (PCM)
* Power Light
* Power Switch
* Battery Connector
* CAN connection

If one is set up, then ask the wiring lead to review the connections to make sure they are stable and connected.

Most of the hardware updates require or are easier when things are connected and powered by a battery.

## WPILib Software
Visual Studio Code (VSCode)
**Owners**: Navigation

Follow the directions on the FIRST WPILib documentation site located here: [https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/offline-installation-preparations.html#java-c-teams](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/offline-installation-preparations.html#java-c-teams)

You can, also, grab the current release from here (https://github.com/wpilibsuite/allwpilib/releases) if the documentation link above isn’t updated for the current year yet.   This does happen, but the directions on the FIRST WPILib documentation page are the same every year.   

## FRC Game Tools
**Owners**: Navigation

Then install FRC Game Tools following these steps: https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/frc-game-tools.html 

## VSCode Vendor Library Updates
**Owners**: Navigation

Here are the steps for updating vendor libraries for CTRE, REV, and NavX: https://docs.wpilib.org/en/stable/docs/software/vscode-overview/3rd-party-libraries.html#installing-libraries.   There are others here, but we, currently, don’t use these other items.   We could though.

Libraries to use are located further down on the steps page, but here’s a direct link: https://docs.wpilib.org/en/stable/docs/software/vscode-overview/3rd-party-libraries.html#libraries 
CTRE Phoenix Framework (I believe the Phoenix (Pro and v5) URL)
Kauai Labs (NavX)
Rev Robotics REVLib

Here is a previous year’s instructions if the ones above aren’t clear
* Find the vendor library on the hardware’s website or on the FRC WPILib website.   This library will be a link or URL to the JSON file (*.json).   Highlight the URL and right-click.   Then click on Copy from the menu that appears or press Ctrl-C.
* Open Visual Studio Code (VS Code), if it’s not already open.
* Press Ctrl-Shift-P on the keyboard.
* Type in the search box: Manage Vendor Libraries.   Select the Manage Vendor Libraries when it appears.
* Select “Install new libraries (online)”
* Select the text box and press Ctrl-V or right-click and select Paste.
* Press Enter/Return to install the library.   It will suggest you build the project after the library is installed.    Say OK/Yes.
* The build will be successful as long as there are not actual errors in the code before the library is added or if there is a problem installing the library.   Most of the time if it fails here it’s because there’s pre-existing errors in the code.
* Repeat these steps for each library that needs to be updated above.

## Update RoboRIOs
### roboRIO v1
**Owners**: Navigation

Directions on how to update a v1 RoboRIO are located here: https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/imaging-your-roborio.html.  Updates are done through a USB 2.0 Type-B (trapezoid-square shape) to USB-A (standard looking USB shape).

Remember you have to:
* Run the roboRIO Imaging Tool as an Administrator by right-clicking on the icon and select Run as Administrator
* You have to disable all other network adapters following these steps: https://docs.wpilib.org/en/stable/docs/networking/networking-introduction/roborio-network-troubleshooting.html#disabling-network-adapters
* Pretty sure firewall is disabled on all of our current laptops, but in case: https://docs.wpilib.org/en/stable/docs/networking/networking-introduction/windows-firewall-configuration.html 
* Here are some handwritten instructions we made:
> * Connect roboRIO to be updated to the test board.
> * Connect a robot battery to the test board and turn the test board on.
> * Connect the roboRio to the computer/PC with a USB-A to USB cable.  
> * Disable all network devices on the computer/PC.
> * Right-click on the roboRIO and select “Run as administrator”
* The tool should find the roboRIO, but there are a few things that can cause problems:
* Anti-virus
* Firewall
* Network devices not disabled
* The update tool is not being run as administrator
* Select the roboRIO.
* Select this year’s image to update the roboRIO to.   The version is usually the year.
* Press the Reformat button.
* Retry these steps if it errors out or if there’s a new update.    

_**NOTE**_: In order to update to an update after the start of the season, you need to re-download and re-install the FRC Game Tools.   Otherwise you don’t get the new firmware.

## roboRIO v2
**Owners**: Navigation

Directions on how to update a v2 roboRIO are located here: https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/roborio2-imaging.html.  Updates are done through a microSD card.   

There is a USB dongle that allows you to connect the microSD card to the computer for installing the roboRIO v2 image.   I believe the ZIP image file used is in a folder created by the Radio software installed as part of the FRC Game Tools step above.

## Update Radios
**Owners**: Navigation

**IMPORTANT**: These steps seem to work from DHD assuming you use the USB to Ethernet adapter and make sure to disable all network interfaces except the adapter.  Watchtower doesn’t always work.   Not sure about SHELLDON.

The official directions are here: https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/radio-programming.html.  

We’ve struggled with updating the radios in the past just based on the above directions, so we’ve written our own steps to help clarify the issues we’ve had.   The following are the directions we wrote:

**IMPORTANT**: Do not plug in the radio’s AC adapter until told too.

Plug the ethernet cable into the radio's left ethernet port (the one between the AC adaptor port and the second ethernet port).

Plug the other end of the ethernet cable into the ethernet switch.

_**NOTE**_: It has to be an ethernet switch and not an ethernet hub as a switch manages IPs where a hub just forwards it.

Plug another ethernet cable into the computer/PC.

_**NOTE**_: You might need a USB-to-Ethernet adapter to do this step

Plug the ethernet cable from the computer/PC to the ethernet switch.   Try to use the middle ports.   One of the end ports usually is the WAN connection and that won’t help us.

On the computer/PC, right-click on the FRC Radio Configuration Tool.   Click on “Run as administrator”.

Enter the team number, 3291, into the “Team Number” textbox.

Enter the year we received the radio in the “Robot Name” textbox.

Press the “Load Firmware” button.

Plug in the radio’s AC adapter now!!

The firmware should start to update.

When the firmware has finished, then press the “Load Configuration” button.

You’ve successfully updated the radio.

_**NOTE**_: This might need to be done a couple of times a season as there are usually updates.

_**NOTE**_: If you get: “bridge configuration failed NPF” or something to that effect try the following:
* Make sure network adaptors are disabled.
* Disabling Wifi, Bluetooth and then every Network Adapter in Windows Device Manager (including the ~8 WAN Miniports) finally worked for Radio Firmware flash and config. Thanks for the advice.
* Try different ethernet cables.
* Try a different computer, making sure you disable adaptors and other steps.
* Make sure the lights appear on the network switch.
* Not sure if we have another switch somewhere.
* https://www.chiefdelphi.com/t/error-in-frc-radio-configuration-utility/423627
* https://www.chiefdelphi.com/t/frc-radio-not-working/423628/2
* https://www.chiefdelphi.com/t/frc-radio-not-working/423628
* https://www.chiefdelphi.com/t/frc-radio-configuration-application-bug-error-finding-npf-device-name-for-adapter-solved/339143
* https://www.reddit.com/r/FRC/comments/5r2c8e/anyone_else_having_problems_with_the_radio/
* https://www.chiefdelphi.com/t/bridge-configuration-failed-on-om5p-an-radio/147051/5
* https://www.chiefdelphi.com/t/radio-config-tool-errors/154450/4 

## Update SparkMax Motor Controllers
**Owners**: Navigation

To update the Spark Max motor controllers, do the following:
Make sure the REV Hardware Client is installed.  It can be found here if it’s not installed: https://docs.revrobotics.com/sparkmax/rev-hardware-client/getting-started-with-the-rev-hardware-client 

Plug in the USB C cable to the computer and the Spark Max motor controller.

Open the REV Hardware Client

If the motor controller doesn’t appear, then press the Rescan button.

Select the Spark Max motor controller.

Press the Load Firmware button.

Find the newest Spark Max firmware.

When asked if you want to update the device, press “Yes”.

Once it’s done, rescan and make sure the motor controller displays the new firmware version.

Repeat this process for each Spark Max motor controller.

NOTE: The official documentation is usually here: https://docs.revrobotics.com/sparkmax/spark-max-client/getting-started-with-the-spark-max-client/updating-device-firmware

## Update CTRE Motor Controllers
**Owners**: Navigation

Download page for CTRE is located here: https://store.ctr-electronics.com/software/
CANCoders, Talon FX, Talon SRX, Victor SPX
If these are all connected to a test board and through CAN connections, I believe you can update them all at once.   All connected devices should show up in the Phoenix Tuner.   Rough directions are here:
https://docs.ctre-phoenix.com/en/stable/ch05_PrepWorkstation.html?highlight=crf#device-firmware-files-crf

We should document this process this year.   There might be some documentation from previous years, but I haven’t found it yet.


## Update Limelight(s)
**Owners**: Navigation

Updating Limelight documentation is here: https://docs.limelightvision.io/docs/docs-limelight/getting-started/imaging

I believe we have Limelight 2/2+.    Downloads are located here: https://limelightvision.io/pages/downloads

Download and install the following:
Limelight Finder Tool
Flash Tool, For Windows
Limelight OS

To update the Limelight, do the following:

Go to Limelight’s Downloads page.
Download Limelight Finder Tool, USB Drivers, Flash Tool and newest image
Install Limelight Finder Tool and USB Drivers
Restart the PC
Connect the Limelight with a USB to micro-USB cable
Run the Flash Tool
Press Select Image
Navigate to where you downloaded the newest image and select it.
Press the Select Device button
It might take a little but it should recognize the Limelight as Computer Module
Once it’s available select the Limelight.
Press Flash and wait for the Limelight to be flashed and validated.   

NOTE: When I did this the first time, it failed to validate.    Not sure if I bumped the cable or did something else to interrupt it, but following those steps again worked perfectly.

Follow the wiring and calibration directions on the Limelight site

We also need to make sure the limelight is configured for our team.   See the documentation here: https://docs.limelightvision.io/docs/docs-limelight/getting-started/networking  


## Recommended, but Not Required
**Owners**: Navigation

There are changes to the software and documentation every year.    Read through the following to be aware of what’s changed and what’s available.   You do not need to memorize these things.   You just want to know that they exist in case you need to look up further details.   If you haven’t read these things completely before then I, HIGHLY, suggest doing that at least once.

Read or skim through the FRC WPILib documentation: https://docs.wpilib.org/en/stable/index.html
Read the FRC Game Information including the Game Manual and any other documentation: https://www.firstinspires.org/resource-library/frc/competition-manual-qa-system
If you have access to the previous years Engineering Notebooks, read or skim through them.


