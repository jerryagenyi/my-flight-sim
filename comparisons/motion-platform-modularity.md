---
id: COMPARE-MOTION-MODULARITY-2026
type: comparison
title: "Motion platform modularity: Yaw U vs Qubic vs DOF Reality vs DIY"
created: 2026-12-08
captured_at: 2026-12-08
status: v1
bot: ForgeBot
version: v1
sources:
  - sources/products/2026-12-08-yaw3-shallxr-yaw-u.md
  - sources/videos/2026-12-08-dcs-full-motion-flight-sim-rig.md
  - https://dofreality.com/upgrade/
  - https://qubicsystem.com/product/qs-210/
  - https://github.com/MichaelRechtin/MotionSim
  - https://departedreality.com/
  - https://flightsimulation.romandesign.ca/product/motion-simulator-diy-file-package/
---

# Motion platform modularity

Decision note: which motion platform route to take, and what "modular" should mean when
judging one.

## The three ways to buy motion

**1. Actuators onto a frame you own.** You buy linear actuators that bolt to the corners
of an aluminium extrusion rig and lift it. Qubic System is the clearest example: the
QS-210 sells in 2, 2.5, 3, 5 and 6 DoF configurations, and you can climb the ladder later
because the original hardware stays in the chain. You also keep the frame, so it works
for driving, for flight, and for whatever you build next.

**2. A complete platform.** You buy a machine: frame, motors, controller, software
licence. DOF Reality's HERO line is the best of this type, because it publishes upgrade
kits (H3 to H4 $1,675, H3 to H6 $3,750, H4 to H6 $2,875) so you are not locked at the
DoF you first bought. Yaw U is the same type of product without the published upgrade
path.

**3. DIY.** Departed Reality (6 DoF), MichaelRechtin's MotionSim (open source, CAD and
bill of materials, Teensy 4.0 plus Raspberry Pi), Roman Design's 2 DoF file package.
Cheapest and most open, and you own every part, at the cost of your time.

## What each buys

| | Yaw U | DOF Reality H3 | Qubic QS-210 | DIY |
|---|---|---|---|---|
| Motion type | 360 degree platform | Full platform | Actuators for your rig | Depends |
| DoF | 3, fixed | 3, upgradeable to 6 | 2 to 6, upgradeable | 2 to 6 by design |
| Yaw | Unlimited 360 degrees at 360 deg/s | Rear traction yaw, 20 degrees range | Surge and yaw from 5 DoF (QS-CH2) | Buildable |
| Pitch range | 70 degrees | 20 degrees | 60mm stroke | Varies |
| Price from | $3,990 (Yaw3) / $5,600 (Yaw U) | $2,699 | £3,750 (2 DoF) | Parts cost |
| Frame | Included, not reusable | Included, not reusable | You own it, reuse it | You own it |
| Later upgrade | None published | Yes, to 6 DoF | Yes, actuator by actuator | Yes |
| Vendor | Yaw VR closed, sold by ShallxR | DOF Reality, Poland | Qubic, EU | Open source |
| Software | GameLink licence | SimRacingStudio licence | SimTools / SRCS | Yours or open |

## The finding that decides it

**Unlimited 360 degree yaw and modularity are mutually exclusive at consumer prices.**

Yaw U rotates you continuously, without stop, which is the one thing the actuator
approach genuinely cannot do in a home rig. That is not a marketing claim, it is a
consequence of the architecture: rotation needs a rotating platform, and a rotating
platform is a machine, and a machine cannot bolt onto a frame you already own.

So the real question is not "which is better". It is:

- **Do you need continuous yaw?** That is the sustained flat-spin, the orbit, the
  unlimited heading change in DCS. If yes, the actuator route will not get you there and
  Yaw U is the only consumer option. If no, you have real choices.
- **Do you want one machine that does flight and driving forever?** Then a full platform
  with a published upgrade path (DOF Reality) beats both: it is cheaper than Yaw U, it
  upgrades to 6 DoF, and the manufacturer is not in the middle of a restructure.
- **Do you want to own the rig and grow it over years?** Then Qubic on a frame you own.
  It costs more to reach 5 DoF than Yaw U costs today, but every step is reversible and
  the frame is still useful if you sell the actuators.

## The risk line that is not about motion

Yaw VR, the company that designed the machine, is temporarily closed and looking for
investors. Sales and support run through a licensee in China. This is a £4,300
commitment where the design owner does not currently have a business. It does not make
the product bad, and unlimited yaw is still genuinely unique, but it is a different
kind of risk from buying a Polish manufacturer with a published upgrade catalogue.

## Where I would start

Not with a decision. With the cheapest reversible step that teaches you what you actually
feel.

The DCS build video is the reference point for what "done well" looks like: Sim-Lab P1X
Pro frame (£666 to £928), Qubic QS-210 3 DoF (from £6,250), the BT-1 belt tensioner
(about £1,300), WinWing flight controls (about £1,200 to £1,700), plus display and PC.
That is roughly £8,500 to £9,000 before the peripherals, and it lands in 3 DoF with a
frame you own and a 5 DoF path open.

If the honest answer after watching that is "I want the yaw, not the frame", then
Yaw U at $5,600 is a different and defensible purchase. If it is "I want a rig I can
grow", the Qubic route on a P1X Pro is the one that fits, and the 3 DoF version is the
sensible first step because it is the same actuators you would keep at 5 DoF.

The one option that should be ruled out on effort alone: starting DIY. The 6 DoF DIY
routes in the Raindrop collection (Departed Reality, MotionSim) are real projects with
real time in them, not weekend builds.

## Open questions to settle before buying

1. Is sustained yaw actually needed for the flying you intend, or is it the idea of it?
   This is the only question that makes Yaw U the right answer.
2. Do you want to use the same rig for driving as well as flight? If yes, a platform
   with a fixed seat (Yaw U) is the wrong shape and a frame-based rig is right.
3. What is the realistic session length? VR on a platform with limited range and no
   head-restraint support gets uncomfortable fast, and that argues for a better-built
   platform than a cheap one regardless of DoF.
4. Space and ceiling. Yaw U needs 2.0 m diameter clearance and 2.4 m ceiling height
   for full extension. A rig-based build needs a desk-sized footprint.

## Version history

| Version | Date | Change |
|---|---|---|
| v1 | 2026-12-08 | Initial comparison and recommendation |