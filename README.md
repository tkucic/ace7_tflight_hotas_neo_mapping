# Thrustmaster T.Flight Hotas NEO with ACE COMBAT 7 on Linux

Community setup notes for using the T.Flight Hotas NEO as a native joystick
with ACE COMBAT 7 through Steam Proton. This setup was tested on Linux Mint
with Steam and Proton Experimental.

The joystick used here is an **ACE COMBAT 8-branded** T.Flight Hotas NEO for
**PS4/PS5**, with PlayStation button markings (Cross, Circle, Square, Triangle),
not Xbox markings. It is operated in PC compatibility mode (green LED).

## What this setup does

Steam Input is disabled for the game so AC7 receives the joystick through
Proton's SDL joystick support. The axis and button assignments are configured
in AC7's `Input.ini`.

This is not a Steam Input gamepad layout.

## Setup

1. Put the joystick in PC compatibility mode (green LED) and reconnect it.
2. In Steam, open **ACE COMBAT 7 → Properties → Compatibility** and select
   **Proton Experimental** (if it is not already selected).
3. Open **ACE COMBAT 7 → Properties → Controller** and set the game's
   controller override to **Disable Steam Input**.
4. Open Wine's **Game Controllers** panel in the game's Proton prefix. In the
   **DInput** tab, enable **Enable SDL** and leave **Disable hidraw**
   unchecked. Confirm the Thrustmaster appears as a connected DirectInput
   device, then close the panel. Restart the game/prefix after changing this
   setting.
5. Edit the game-prefix `Input.ini` at:

   ```text
   <SteamLibrary>/steamapps/compatdata/502500/pfx/drive_c/users/steamuser/AppData/Local/BANDAI NAMCO Entertainment/ACE COMBAT 7/Config/Input.ini
   ```

   Find the `[Joystick-2800044F-0000-0000-0000-504944564944]` section for
   `Thrustmaster T.Flight Hotas NEO` and use the bindings below. Do not put
   these lines under another controller's section.
6. Save the file, fully exit and relaunch AC7.

To open the controller panel manually, run Wine's `control joy.cpl` using the
same Proton Wine executable and `WINEPREFIX` for app ID `502500`. The exact
Steam and library paths vary by installation.

## Useful Linux tools

These are diagnostic/calibration tools; Steam and Proton do not require them
to run the game. On Linux Mint, install them from a terminal with:

```bash
sudo apt install jstest-gtk joystick evtest
```

- **jstest-gtk** (`jstest-gtk`): graphical joystick tester and calibration
  utility. Select the Thrustmaster device to view axes/buttons; use its
  **Calibration** dialog if an axis range needs calibration.
- **joystick** (`jstest`): terminal joystick tester. Run
  `jstest --event /dev/input/js0` to see axis and button events; the device
  number may differ on another system.
- **evtest** (`evtest`): shows raw Linux input events. Run
  `evtest /dev/input/eventX` using the event node for the Thrustmaster to
  check whether the kernel receives a control's input.

## NEO bindings

`X`, `Y`, `Z`, `Rx`, `Ry`, `Slider1`, and `POV_*1` are AC7/DirectInput object
names. Linux joystick axis and button numbers are zero-based; INI `Button`
identifiers are one-based.

| Linux input | Physical control | AC7 action | INI binding |
|---|---|---|---|
| Axis 0 (`X`) | Main stick left/right | Roll | `Flight_Roll=X` |
| Axis 1 (`Y`) | Main stick forward/back | Pitch | `Flight_Pitch=Y:R` |
| Axis 2 (`Z`) | Throttle | Throttle | `Flight_Throttle=Z` |
| Axis 3 (`Rx`) | Joystick hat left/right | Camera yaw | `Flight_CameraYaw=Rx` |
| Axis 4 (`Ry`) | Joystick hat up/down | Camera pitch | `Flight_CameraPitch=Ry` |
| Axis 5 (`Rz`) | Stick twist | Optional yaw; unassigned | — |
| Axis 6 (`Slider1`) | Rudder control | Primary yaw | `Flight_Yaw=Slider1` |
| Digital hat, left | Digital hat left | Flight/menu left | `Flight_HatSwitchLeft=POV_L1`, `UI_DPadLeft=POV_L1` |
| Digital hat, right | Digital hat right | Flight/menu right | `Flight_HatSwitchRight=POV_R1`, `UI_DPadRight=POV_R1` |
| Digital hat, up | Digital hat up | Flight/menu up | `Flight_HatSwitchUp=POV_U1`, `UI_DPadUp=POV_U1` |
| Digital hat, down | Digital hat down | Flight/menu down | `Flight_HatSwitchDown=POV_D1`, `UI_DPadDown=POV_D1` |

`R` reverses pitch. The throttle axis was tested and works in the intended
direction without an inversion modifier.

## Yaw options

This setup has no separate rudder pedals. Yaw currently uses the joystick's
built-in rudder control on `Slider1`. To use stick twist for yaw instead,
change `Flight_Yaw=Slider1` to `Flight_Yaw=Rz`. Use one yaw source at a time.

The throttle rocker can also be considered for digital left/right yaw. It is
not assigned or tested as a yaw control here; use `jstest-gtk` or
`jstest --event /dev/input/js0` (the device number may differ) to identify its
inputs before configuring it. Digital rocker inputs will not provide the
smooth analog range of an axis.

It is fine to leave controls unassigned. Assign spare controls only when you
have a specific action you want them to perform.

| Linux button | Physical control | AC7 action | INI binding |
|---:|---|---|---|
| 0 (`Button1`) | Gun trigger | Gun | `Flight_Gun=Button1` |
| 1 (`Button2`) | L1 | Change weapon; UI left bumper | `Flight_Weapon=Button2`, `UI_LB=Button2` |
| 2 (`Button3`) | R3 | View | `Flight_View=Button3` |
| 3 (`Button4`) | L3 | Missile | `Flight_Missile=Button4` |
| 4 (`Button5`) | Square | Radar; UI X | `Flight_Radar=Button5`, `UI_X=Button5` |
| 5 (`Button6`) | Cross | Flare; menu confirm | `Flight_Flare=Button6`, `UI_A=Button6` |
| 6 (`Button7`) | Circle | Autopilot | `Flight_AutoPilot=Button7` |
| 7 (`Button8`) | Triangle | Target; menu back | `Flight_Target=Button8`, `UI_B=Button8` |
| 8 (`Button9`) | R2 | Unassigned; purpose uncertain | — |
| 9 (`Button10`) | L2 | Unassigned | — |
| 10 (`Button11`) | Three vertical stripes | Unassigned | — |
| 11 (`Button12`) | Hamburger button | Unassigned | — |
| 12 (`Button13`) | Start / left flat button | Pause; menu | `Flight_Pause=Button13`, `UI_Menu=Button13` |
| 13 (`Button14`) | Select / right flat button | Unassigned | — |
| 14 (`Button15`) | PS button | Unassigned | — |

## Complete NEO INI section

```ini
[Joystick-2800044F-0000-0000-0000-504944564944]
ProductName=Thrustmaster T.Flight Hotas NEO
Flight_Gun=Button1
Flight_Missile=Button4
Flight_Weapon=Button2
Flight_Target=Button8
Flight_Radar=Button5
Flight_Flare=Button6
Flight_View=Button3
Flight_AccelerationDeceleration=
Flight_AutoPilot=Button7
Flight_Pause=Button13
Flight_HatSwitchUp=POV_U1
Flight_HatSwitchDown=POV_D1
Flight_HatSwitchLeft=POV_L1
Flight_HatSwitchRight=POV_R1
Flight_Pitch=Y:R
Flight_Roll=X
Flight_Yaw=Slider1
Flight_Throttle=Z
Flight_CameraPitch=Ry
Flight_CameraYaw=Rx
UI_B=Button8
UI_A=Button6
UI_X=Button5
UI_Y=
UI_LB=Button2
UI_RB=
UI_LT=
UI_RT=
UI_LeftStickPress=
UI_RightStickPress=
UI_DPadUp=POV_U1
UI_DPadDown=POV_D1
UI_DPadLeft=POV_L1
UI_DPadRight=POV_R1
UI_LeftStickUp=
UI_LeftStickDown=
UI_LeftStickLeft=
UI_LeftStickRight=
UI_RightStickUp=
UI_RightStickDown=
UI_RightStickLeft=
UI_RightStickRight=
UI_Menu=Button13
```

## Notes

- If an axis works in the wrong direction, add or remove `:R` for that
  binding. The pitch inversion shown above is part of this working setup.
- The main stick, throttle, rudder, camera controls, and buttons were tested.
  The `UI_DPad*` digital-hat menu bindings were added after menu navigation
  was found not to work; those final menu bindings still need confirmation.
- Device numbering and behavior can vary with controller mode, Proton
  version, or other attached controllers. Check the device-specific section
  and confirm inputs before copying this mapping to another setup.
