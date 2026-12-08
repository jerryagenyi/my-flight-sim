---
id: SRC-DIY-MOTION-PLATFORMS-2026
type: guide
title: "DIY motion platforms: Roman Design 2DOF and 6DOF, MotionSim, Departed Reality"
url: https://flightsimulation.romandesign.ca/product/motion-simulator-diy-file-package/
captured_at: 2026-12-08
status: captured
bot: ForgeBot
created: 2026-12-08
version: v1
sources:
  - https://flightsimulation.romandesign.ca/product/motion-simulator-diy-file-package/
  - https://flightsimulation.romandesign.ca/product/6dof-motion-simulator-design-build-plans/
  - https://github.com/MichaelRechtin/MotionSim
  - https://departedreality.com/
  - https://departedreality.com/products/dr-6dof-base
  - https://forum.il2sturmovik.com/topic/76625-motion-simulators-the-choices/
  - https://www.pjrc.com/diy-motion-simulator/
---

# DIY motion platforms

Four routes, in ascending order of effort and cost. All figures checked 8 Dec 2026.

This note exists because the commercial options all fail one test: they are one-piece
machines you cannot take apart when the tenancy ends. DIY is the only route where you
own every part and can dismantle, store or sell it.

## 1. Roman Design 2DOF file package

**Cost:** free download with optional donation. The build itself is budgeted "under $500".

**What it is:** a home-built 2 DoF VR cockpit (pitch and roll) in a compact form factor,
designed to fly GA aircraft, turboprops, airliners and helicopters in VR.

**What you get:** original Blender motion rig 3D design, Blender files for 3D printed
parts, STL models, build process photos, the SMC3 Arduino sketch, wiring diagram for
motors, rotation sensors and an Arduino Uno R3, part list images, finished photos, and
example configs for FlyPT Mover, MobiFlight and VoiceAttack.

**Honest caveat from the author himself:** "this is not a commercial product... nor is it
in a state comparable to a commercial DIY kit plan. Be prepared for the files not making
sense at first, and needing modifications and adjustments. I tried to name and organize
the files logically, but there is no proper documentation." No technical support.

**Safety:** works with AC mains and high-powered motors. The author's warning is blunt:
serious injury, electrical shock, fire or death if handled improperly.

## 2. Roman Design 6DOF design and build plans

**Cost:** CAD $279 for the plans. Budget target "under $1,000" for the build.

**What it is:** a Stewart hexapod, six degrees of freedom (pitch, roll, yaw, heave,
surge, sway), wood frame "easily substituted by a full or partial metal construction if
desired". Modular design with pendular yoke, joystick/HOTAS and wheel/pedals
configurations.

**Hardware spec:** 6 x 250W 24V motors, 6 x 13A motor driver modules, 1500W 24V power
train, 3 x Arduino Uno R3 running a custom mod of SMC3 firmware, original 3D printed
frictionless Hall angle sensors, temperature monitoring with sound alert.

**What you get:** 24-page illustrated build guide, full schematics for the electronic
control box, BOM with budget calculation, prices, source links and photos, lumber BOM
with cutting lengths, Blender models, STL/CAD for the motor arms, all 3D printable parts,
custom SMC3 firmware, Arduino code for the peripheral boxes, FlyPT Mover presets, and 92
build photos.

**Software:** tested with FlyPT Mover v3.5.3. Tested with MSFS 2020 and 2024, X-Plane,
DCS, Elite Dangerous, American Truck Simulator, Euro Truck Simulator, Dirt Rally 2.0.

**Skills required (their own list):** basic power tools, basic soldering, installing
software and flashing Arduino sketches. No coding.

**Honest caveat:** experimental project, no guarantee it works, no technical support, all
sales final, no refunds. "The budget is under $1000" assumes careful sourcing, including
AliExpress for some parts.

## 3. MichaelRechtin MotionSim (open source)

**Cost:** free. Open source, CAD on OnShape, BOM and documentation on GitHub. A PCB is
sold on Amazon for the wiring.

**What it is:** a motion chair, 2 DoF (pitch and roll), that also works with real RC
aircraft and drones.

**Electronics:** Raspberry Pi 4B coordinates, a Teensy 4.0 controls the stepper motors
through closed-loop drivers, off-the-shelf USB flight controls connect to the Pi. For RC
use, an MPU6050 IMU on the aircraft transmits orientation back over a normal RC link.
For sim use, connect the controls and Teensy to the PC directly.

**Key design point for a rented flat:** the README describes it as a "modular design for
portability, using a universal joint for base and chair connection". It is two pieces,
base and chair, joined by a universal joint.

**Games:** MSFS 2020 and 2024, WarThunder, plus ArduPilot and MAVLINK for real RC planes.

**Skills:** woodworking and mechatronics. Saws, drill, soldering iron, 3D printer.

## 4. Departed Reality (parts and plans, not a complete kit)

**Cost, parts only:** linear hexapod base frame from $380, cockpit motion upgrade kit
$350, DIY linear actuator plans free, DR Sim Manager licence $120.

**Realistic all-in cost from an actual builder** (IL-2 forum, CDRSEABEE): actuators fully
assembled about $3,500 to $4,000 including hardware and a 3D printer for parts, upper
frame steel $250 plus $200 welding, base in 2x4 and MDF, seat $140 second-hand. So around
$4,500 before any peripherals.

**Warning on fit:** the cockpit upgrade kit lists compatibility with TrakRacer TR160, Rig
Metal Flagship and Sim-Lab P1-X, and states explicitly it is **not compatible with the
P1-X Pro**. Several supporting products (end pivots, timing belt pulleys) are
discontinued and marked "will not be restocked", so this route is winding down.

## Cost and effort compared

| Route | Buy-in | Realistic build cost | Time | Skills | Support |
|---|---|---|---|---|---|
| Roman Design 2DOF | Free (donation) | under $500 | Weeks | Power tools, soldering, 3D print | None |
| Roman Design 6DOF | CAD $279 | under $1,000 target | Months | Power tools, soldering, 3D print | None |
| MichaelRechtin MotionSim | Free | Varies, steppers and Pi | Weeks to months | Woodwork, mechatronics | Community |
| Departed Reality hexapod | Plans free, parts from $380 | about $4,500 | Months | Fabrication, welding | Community |

## What DIY actually buys you

**Against the commercial options:** you own every part, you can dismantle it into boxes
when you move, spares are standard components you can rebuy, and the software is open
(FlyPT Mover, SimTools, SMC3) rather than tied to a vendor that may close.

**Against your own time:** a 6 DoF hexapod in a shared flat is a bad idea on three
counts. It is loud (stepper and servo drives, and a wooden frame resonates), it is large
(roughly the footprint of a small desk plus clearance on all sides), and it is a
months-long build that competes directly with a PhD. The 2 DoF routes are the ones that
fit a rented room: smaller, cheaper, and rebuildable.

## Version history

| Version | Date | Change |
|---|---|---|
| v1 | 2026-12-08 | Initial capture of the four DIY routes with costs and caveats |
