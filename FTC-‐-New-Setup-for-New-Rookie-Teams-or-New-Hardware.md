# First connection: FTC hardware for a new team

This is the first session for a team that has never powered a FIRST Tech Challenge Control Hub and has never connected a computer to one. The goal is one motor, one gamepad, and a program that runs on the hub.

The hardware here is the current REV set: a Control Hub (REV-31-1595) and a Driver Hub (REV-31-1596). The programming path is OnBot Java, which runs in a browser on the Control Hub. Blocks uses the same wires, the same Wi-Fi, and the same configuration. Android Studio comes after a motor already spins.

Checked against FIRST documentation in November 2026. Menu names move. Each step links to the matching page on [ftc-docs](https://ftc-docs.firstinspires.org/en/latest/).

## The two brains

The Control Hub is the robot. It holds the battery, the motor ports, and the program. It makes its own Wi-Fi network. It has no screen.

The Driver Hub is the driver's box. It joins that Wi-Fi network, shows battery voltage, and has the Init and Play buttons. The gamepad plugs into the Driver Hub, not the Control Hub.

A laptop joins the same Wi-Fi network when someone is writing code. The laptop talks to a page hosted by the Control Hub. While the laptop is on that network, the laptop has no internet.

## On the table

- Control Hub
- Driver Hub, charged
- 12V slim battery (REV-31-1302), and the power switch if the kit has one
- One motor with its power cable. A Core Hex or HD Hex is fine
- An approved gamepad
- USB-A to USB-C cable that came with the Control Hub
- A laptop with Chrome
- Expansion Hub (REV-31-1153)
- XT30 extension cable
- 3-pin RS485 cable (JST PH)
- The motor sitting so the shaft can spin in the air

## Power

Docs: [Connecting 12V power to the hub](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/connecting_devices/connecting_power/connecting-power.html).

The battery plugs into the XT30 port labeled BATTERY. If the kit has a switch, put the switch between the battery and the hub, and leave the switch off while hands are on the connectors.

The hub is ready when its LED turns green. That takes a bit. A hub still on an old Robot Controller app may blink blue about every five seconds after boot. That hub needs a software update before this session goes any further.

Unplug the battery, or open the switch, before plugging or unplugging a motor.

## Update the hubs before the first program

Docs: [REV Hardware Client 2](https://ftc-docs.firstinspires.org/en/latest/tech_tips/tech-tips/tech-tip-rev-hardware-client-2/tech-tip-rev-hardware-client-2.html).

Install REV Hardware Client 2. It runs on Windows 10 and 11, macOS 15 or newer, and Ubuntu 24.04 or Debian 12 or newer. It is a separate app from the older Windows-only REV Hardware Client. Run one of them at a time.

1. Power the Control Hub and wait for the green LED.
2. Plug the USB-C cable from the computer into the Control Hub.
3. Open REV Hardware Client 2. The hub shows up under Hardware. Select it.
4. Open the Update tab and install the Control Hub firmware it offers.
5. When it says to power cycle, switch the hub off, wait a few seconds, and switch it back on.
6. Charge the Driver Hub over USB-C, plug it into the computer the same way, and update it too.

If the client lists the device as an outdated REV device, stop and follow Recovery Mode in the [REV Hardware Client 2 install guide](https://docs.revrobotics.com/rev-hardware-client-2). FIRST's tech tip describes the app. The recovery clicks live on that REV page. A hub on 2025 firmware or older has to be recovered to 2026 firmware before Hardware Client 2 will manage it.

A school network sometimes blocks the Driver Hub's own update. A personal hotspot is a fair way through that, then return to the Control Hub network afterward.

The Driver Hub can update the Control Hub after the two are paired. Docs: [updating hub firmware](https://ftc-docs.firstinspires.org/en/latest/ftc_sdk/updating/hub_firmware/Updating-Hub-Firmware.html) and [updating the Robot Controller app](https://ftc-docs.firstinspires.org/en/latest/ftc_sdk/updating/rc_app/Updating-the-RC-App.html).

Hub firmware is the software on the board that drives the motors. On the Driver Station, tap the three dots, then Settings, then Advanced Settings under Robot Controller Settings, then REV Hub Firmware Update. Choose the newest version in the list and tap Update Hub Firmware. Leave the battery connected until the Driver Station says the update is finished.

If that list is missing the version you need, open Program & Manage on the Driver Station, tap the three bars, and choose Manage. Scroll to Update REV Hub Firmware and use the version the page already offers.

The Robot Controller app can be updated from that same Manage page, under Update Robot Controller App. The app file has to already be in the Driver Hub's Downloads folder. When a laptop can see the Control Hub over USB-C, REV Hardware Client 2 is the shorter path for that app.

The Control Hub operating system is the piece the Driver Station does not install. REV Hardware Client 2 does it over USB-C. A laptop on the hub's Wi-Fi can also do it from the Manage page: Select Update File, then Update & Reboot. Docs: [updating the Control Hub OS](https://ftc-docs.firstinspires.org/en/latest/ftc_sdk/updating/controlhub_os/Updating-the-Control-Hub-OS.html). The Driver Station About screen shows the OS version that is already installed.

Plug the Control Hub into the computer on its USB-C port. The Mini USB port on a Control Hub is not the update port. An Expansion Hub uses its Mini USB port, and only while it is plugged straight into the computer. Firmware does not travel across the RS485 cable, so update the Expansion Hub before it is daisy-chained, then switch it off before those cables go on.

## Bring up the Driver Hub

Docs: [The Driver Hub is the Driver Station](https://ftc-docs.firstinspires.org/en/latest/tech_tips/tech-tips/tech-tip-driver-station-choice/tech-tip-driver-station-choice.html). The first-power wizard is on [Getting started with the Driver Hub](https://docs.revrobotics.com/duo-control/menu/driver-hub-gs).

The first time a Driver Hub powers on, it wants a normal Wi-Fi network with internet. Join one, confirm the time, and finish setup. The Software Manager app then offers Update All. Let that finish while the Driver Hub is plugged in.

That internet network is only for this first setup. The Driver Hub's working network is the Control Hub.

## Pair the Driver Hub to the Control Hub

Docs: [Driver Hub](https://ftc-docs.firstinspires.org/en/latest/tech_tips/tech-tips/tech-tip-driver-station-choice/tech-tip-driver-station-choice.html). The taps below match [pairing a Driver Hub to a Control Hub](https://docs.revrobotics.com/duo-control/menu/control-hub-gs/driver-station-pairing-to-control-hub).

Pairing is once per pair of devices. A replaced hub means pairing again.

1. Power the Control Hub and wait for green.
2. On the Driver Hub, open the Driver Station app.
3. Tap the three dots in the upper right, then Settings.
4. Tap Pair with Robot Controller, then Wi-Fi Settings.
5. Choose the network whose name starts with `FTC-` or `FIRST-`.
6. The default password is `password`. Tap Connect.
7. Use the back arrow until the main Driver Station screen is back.

A few seconds later that screen shows the network name, a ping time, and the battery voltage. That is the paired state. The Driver Hub is the Driver Station for this session.

## Connect the Expansion Hub

Docs: [Adding an Expansion Hub](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/configuring_dual_hubs/configuring-dual-hubs.html).

The Expansion Hub adds four more motor ports and six more servo ports. It has no Wi-Fi. The Control Hub talks to it over a 3-pin RS485 cable, and the same battery feeds it through an XT30 cable.

Both hubs are off before these cables go on. Update the Expansion Hub firmware first, from its Mini USB port, as described in the update section.

1. Run the XT30 extension from a battery port on the Control Hub to a battery port on the Expansion Hub.
2. Run the 3-pin cable from either RS485 port on the Control Hub to either RS485 port on the Expansion Hub. The port number on each end does not matter.
3. Connect the battery to the Control Hub and switch it on. Wait until the Control Hub LED is green.

The Expansion Hub does not get its own USB cable to the Control Hub. After a restart, both hubs should show a solid green LED, and the Expansion Hub blinks blue about every five seconds.

## Wire one motor

Docs: [Connecting a motor to the hub](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/connecting_devices/connecting_motor/connecting-motor.html).

Motor ports are the four larger sockets on the hub, numbered 0 through 3. Each number has a power socket and a smaller encoder socket beside it.

Plug the motor power cable into motor port 0. The plug is keyed. It seats firmly. A light tug should not pull it out.

The encoder cable can wait. If it is plugged in now, it goes in encoder port 0, the same number as the power cable.

The scan in the next section finds the hub. It does not find the motor. The motor exists in software only after someone names it.

## Create the configuration

Docs: [Creating a configuration](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/getting_started/getting-started.html), [configuring a DC motor](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/configuring_dc_motor/configuring-dc-motor.html), and [saving the configuration](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/saving_config/saving-config.html).

The configuration is a file that lives on the Control Hub. It says which physical port has which part, and the name the program will use. Code never guesses the port. Code asks for the name.

1. On the Driver Station, tap the three dots, then Configure Robot.
2. Tap New.
3. The scan lists a Control Hub Portal. Tap it.
4. Both hubs are listed under that portal. Tap the Control Hub. The Expansion Hub is there so the scan can see it. Open it only if the motor is plugged into the Expansion Hub.
5. Open Motors, choose port 0, and pick the motor type printed on the motor.
6. Name it `testMotor`. Capitalization matters. `testMotor` and `TestMotor` are different names. Press Done.
7. Press Done again to reach the top configuration screen, then Save. Name the file and press OK.
8. Use the back arrow to return to the main Driver Station screen. Confirm the file you just saved is the active configuration.

The main Driver Station screen shows the active configuration. An empty configuration line means the program cannot see the motor.

A configuration saved before the Expansion Hub was cabled can be edited. Open it and press Scan. The Expansion Hub should appear beside the Control Hub. Save again. A motor on the Expansion Hub gets its own name on that hub's port. The same name cannot be used on both hubs.

Servos, sensors, and the built-in IMU stay out of this file until a later session. Extra names in the file make the first program ask for hardware that is not plugged in.

## Connect the laptop

Docs: [Connecting a laptop to Program & Manage](https://ftc-docs.firstinspires.org/en/latest/programming_resources/shared/program_and_manage_network/Connecting-a-Laptop-to-the-Program-%26-Manage-Network.html).

The laptop and the Driver Hub can both be on the Control Hub's Wi-Fi.

1. On the Driver Station, tap the three dots, then Program & Manage.
2. Read the network name and the passphrase on that screen. Use those, even if this guide still says the default.
3. On the laptop, join that Wi-Fi network. The passphrase is case sensitive.
4. Open Chrome and go to `http://192.168.43.1:8080`.

That address is the Control Hub. If Program & Manage shows a different address, use the one on the screen.

The page that loads is the Robot Controller Console. The laptop will not load normal websites until it leaves this Wi-Fi network.

## Write the first OpMode

Docs: [Creating and running an OnBot Java OpMode](https://ftc-docs.firstinspires.org/en/latest/programming_resources/tutorial_specific/onbot_java/creating_op_modes/Creating-and-Running-an-Op-Mode-%28OnBot-Java%29.html).

An OpMode is a program the Driver Station can start. TeleOp is the kind a driver runs with a gamepad.

1. In the console, open OnBot Java.
2. In the file list, click the plus sign.
3. File name: `TestMotor`.
4. Sample: BlankLinearOpMode.
5. Check TeleOp.
6. Check Setup Code for Configured Hardware if `testMotor` is the only device in the active configuration. That option writes the `hardwareMap` line for you.
7. Click OK.

Replace the contents with this program if the generated file does not already set motor power from the gamepad. The name in `hardwareMap.get` has to be the name saved in the configuration.

```java
package org.firstinspires.ftc.teamcode;

import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;
import com.qualcomm.robotcore.hardware.DcMotor;

@TeleOp(name = "Test Motor")
public class TestMotor extends LinearOpMode {
    private DcMotor testMotor;

    @Override
    public void runOpMode() {
        testMotor = hardwareMap.get(DcMotor.class, "testMotor");
        testMotor.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);

        telemetry.addData("Status", "Ready");
        telemetry.update();

        waitForStart();

        while (opModeIsActive()) {
            // Stick up is negative on these gamepads. The minus sign
            // makes stick-up a positive motor speed.
            testMotor.setPower(-gamepad1.left_stick_y);
            telemetry.addData("Power", testMotor.getPower());
            telemetry.update();
        }
    }
}
```

OnBot Java saves while the laptop is connected. Click Build and wait until the bottom pane reports a successful build. A failed build names the line.

Students who are not ready for Java take the same path through Program & Manage and open Blocks instead of OnBot Java. The configuration file is the same one. Docs: [Blocks tutorial](https://ftc-docs.firstinspires.org/en/latest/programming_resources/blocks/Blocks-Tutorial.html) and [writing an OpMode with Blocks](https://ftc-docs.firstinspires.org/en/latest/programming_resources/tutorial_specific/blocks/creating_op_modes/Writing-an-Op-Mode-with-FTC-Blocks.html). Blocks does not save by itself. Press Save Op Mode before leaving the page.

## Run it

Docs: the running half of [Creating and running an OnBot Java OpMode](https://ftc-docs.firstinspires.org/en/latest/programming_resources/tutorial_specific/onbot_java/creating_op_modes/Creating-and-Running-an-Op-Mode-%28OnBot-Java%29.html).

1. Plug the gamepad into the Driver Hub. The main screen shows a gamepad icon.
2. Keep the motor shaft clear of fingers, hair, and the table.
3. In the TeleOp dropdown, choose Test Motor.
4. Tap Init. The screen should say Ready. `waitForStart()` is holding there on purpose.
5. Tap the play button.
6. Push the left stick up and down. The shaft follows the stick. Release the stick and the shaft stops.

Direction can be backward from what a robot will want later. For a bare motor, spinning is the win. On a chassis, either swap the sign in `setPower` or call `setDirection` before `setPower`.

Tap Stop when the test is over. Switch the hub off before unplugging the motor.

## What just got connected

Three different links have to exist at the same time.

| Link | What it is |
| --- | --- |
| Wire | Motor power cable in port 0 |
| Configuration | Port 0 named `testMotor`, and that file set active |
| Code | `hardwareMap.get(DcMotor.class, "testMotor")` |

`hardwareMap` is provided by `LinearOpMode`. The program does not open a port number. It asks the hub for the device that was given that name. A typo in the name stops the OpMode at Init with a missing-device error.

Older team samples often use `BNO055IMU` for the hub gyro. The current Robot Controller uses the `IMU` class for that sensor. Leave the gyro until the team is past a single motor.

## After the shaft spins

Docs: [Managing a Control Hub](https://ftc-docs.firstinspires.org/en/latest/programming_resources/shared/managing_control_hub/Managing-a-Control-Hub.html).

Rename the Control Hub from the Manage page in the console, while the laptop is still on its Wi-Fi. Use the team number. Changing the name changes the Wi-Fi name. The Driver Hub and the laptop both have to join the new network. Write the new password down before changing it. A forgotten password is reset from that same page, by holding the Control Hub button through a power-on until the LED blinks purple, yellow, blue, and red.

Then, one device at a time:

- A second motor on port 1, with its own name. [Configuring a DC motor](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/configuring_dc_motor/configuring-dc-motor.html)
- A servo on servo port 0. The ground pin is on the left. [Connecting a servo](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/connecting_devices/connecting_servo/connecting-servo.html) and [configuring a servo](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/configuring_servo/configuring-servo.html)
- The built-in IMU, on I2C bus 0 of the Control Hub. The current class is `IMU`. [Universal IMU interface](https://ftc-docs.firstinspires.org/en/latest/programming_resources/imu/imu.html)

Android Studio is the path once the team wants those OpModes in a git repository. The program above is already the shape of an Android Studio TeleOp. The hub has to be pairing and running OnBot Java before that install is worth the afternoon. Docs: [Android Studio tutorial](https://ftc-docs.firstinspires.org/en/latest/programming_resources/android_studio_java/Android-Studio-Tutorial.html).

## When it fails

| What you see | What to check | Docs |
| --- | --- | --- |
| LED never goes green | Battery charged, XT30 in BATTERY, switch on. Then the Hardware Client update | [12V power](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/connecting_devices/connecting_power/connecting-power.html) |
| Driver Station has no ping and no voltage | Driver Hub is on the hub's Wi-Fi, not the school Wi-Fi. Password matches Program & Manage | [Driver Hub pairing](https://docs.revrobotics.com/duo-control/menu/control-hub-gs/driver-station-pairing-to-control-hub) |
| Laptop cannot open the console | Laptop is on that same Wi-Fi. Address is `192.168.43.1:8080`. Try the address printed on Program & Manage | [Program & Manage](https://ftc-docs.firstinspires.org/en/latest/programming_resources/shared/program_and_manage_network/Connecting-a-Laptop-to-the-Program-%26-Manage-Network.html) |
| OpMode missing from the dropdown | Build succeeded, the file is marked TeleOp, and someone restarted the robot from the Driver Station menu | [Create and run](https://ftc-docs.firstinspires.org/en/latest/programming_resources/tutorial_specific/onbot_java/creating_op_modes/Creating-and-Running-an-Op-Mode-%28OnBot-Java%29.html) |
| Init says it cannot find `testMotor` | Active configuration contains that exact name. The OpMode was built after that configuration was saved | [Save the configuration](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/saving_config/saving-config.html) |
| Init works, stick does nothing | Gamepad is on the Driver Hub and shows as gamepad 1. Power cable is in the port that was configured. Shaft is free | [Connect the motor](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/connecting_devices/connecting_motor/connecting-motor.html) |
| Motor spins, robot will not | Right behavior on the bench. Direction is a one-line change once it is on a chassis | [OnBot Java tutorial](https://ftc-docs.firstinspires.org/en/latest/programming_resources/onbot_java/OnBot-Java-Tutorial.html) |
| Hardware Client calls the hub outdated | Recovery Mode before another programming attempt | [Hardware Client 2](https://ftc-docs.firstinspires.org/en/latest/tech_tips/tech-tips/tech-tip-rev-hardware-client-2/tech-tip-rev-hardware-client-2.html), recovery steps on [REV's install page](https://docs.revrobotics.com/rev-hardware-client-2) |
| Scan shows only the Control Hub | Both hubs were off when the XT30 and RS485 cables went on. RS485 is seated at both ends. Edit the configuration and press Scan | [Adding an Expansion Hub](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/configuring_dual_hubs/configuring-dual-hubs.html) |

## Pages by step

- Power: [Connecting 12V power](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/connecting_devices/connecting_power/connecting-power.html)
- Update: [REV Hardware Client 2](https://ftc-docs.firstinspires.org/en/latest/tech_tips/tech-tips/tech-tip-rev-hardware-client-2/tech-tip-rev-hardware-client-2.html), [hub firmware from the Driver Station](https://ftc-docs.firstinspires.org/en/latest/ftc_sdk/updating/hub_firmware/Updating-Hub-Firmware.html), [Robot Controller app](https://ftc-docs.firstinspires.org/en/latest/ftc_sdk/updating/rc_app/Updating-the-RC-App.html), [Control Hub OS](https://ftc-docs.firstinspires.org/en/latest/ftc_sdk/updating/controlhub_os/Updating-the-Control-Hub-OS.html)
- Driver Hub and pairing: [Driver Hub](https://ftc-docs.firstinspires.org/en/latest/tech_tips/tech-tips/tech-tip-driver-station-choice/tech-tip-driver-station-choice.html), [pairing steps](https://docs.revrobotics.com/duo-control/menu/control-hub-gs/driver-station-pairing-to-control-hub)
- Motor wire: [Connecting a motor](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/connecting_devices/connecting_motor/connecting-motor.html)
- Configuration: [Getting started](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/getting_started/getting-started.html), [DC motor](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/configuring_dc_motor/configuring-dc-motor.html), [saving](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/saving_config/saving-config.html)
- Laptop: [Program & Manage](https://ftc-docs.firstinspires.org/en/latest/programming_resources/shared/program_and_manage_network/Connecting-a-Laptop-to-the-Program-%26-Manage-Network.html)
- First program: [OnBot Java tutorial](https://ftc-docs.firstinspires.org/en/latest/programming_resources/onbot_java/OnBot-Java-Tutorial.html), [creating and running the OpMode](https://ftc-docs.firstinspires.org/en/latest/programming_resources/tutorial_specific/onbot_java/creating_op_modes/Creating-and-Running-an-Op-Mode-%28OnBot-Java%29.html)
- Blocks: [Blocks tutorial](https://ftc-docs.firstinspires.org/en/latest/programming_resources/blocks/Blocks-Tutorial.html)
- Rename and a forgotten password: [Managing a Control Hub](https://ftc-docs.firstinspires.org/en/latest/programming_resources/shared/managing_control_hub/Managing-a-Control-Hub.html)
- Expansion Hub: [Adding an Expansion Hub](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/configuring_dual_hubs/configuring-dual-hubs.html)
- Later devices: [servo wire](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/connecting_devices/connecting_servo/connecting-servo.html), [servo configuration](https://ftc-docs.firstinspires.org/en/latest/hardware_and_software_configuration/configuring/configuring_servo/configuring-servo.html), [IMU](https://ftc-docs.firstinspires.org/en/latest/programming_resources/imu/imu.html)
- Android Studio: [Android Studio tutorial](https://ftc-docs.firstinspires.org/en/latest/programming_resources/android_studio_java/Android-Studio-Tutorial.html)
