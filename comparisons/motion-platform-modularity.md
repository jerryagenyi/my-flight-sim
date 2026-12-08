---
id: COMPARE-MOTION-MODULARITY-2026
type: comparison
title: "Motion platform modularity: Yaw U vs Qubic vs DOF Reality vs DIY"
created: 2026-12-08
captured_at: 2026-12-08
status: v2
bot: ForgeBot
version: v2
sources:
  - sources/products/2026-12-08-yaw3-shallxr-yaw-u.md
  - sources/videos/2026-12-08-dcs-full-motion-flight-sim-rig.md
  - sources/diy/2026-12-08-diy-motion-platforms.md
  - https://dofreality.com/product/flight/motion-flight-sim-3-axis-hero-h3/
  - https://dofreality.com/upgrade/
  - https://qubicsystem.com/product/qs-210/
---

# Motion platform modularity

Decision note: which motion platform route to take, and what "modular" should mean when
judging one. Prices checked 8 Dec 2026.

## The constraint that decides this

Not money, and not degrees of freedom. **Tenancy.**

Right now: a shared flat, a PhD in progress, no permanent home. Anything bought has to
survive a move, and anything built has to come apart without a skip. That single fact
reorders every option below, and it is the reason the cheapest and least glamorous routes
move up rather than down.

Three tests follow from it:

1. **Can it be dismantled into car-sized pieces?** Not "can it be wheeled to another
   room", but "can two people carry it downstairs".
2. **How loud is it?** Shared walls, and a wooden hexapod frame resonates. Stepper and
   servo drives are not quiet.
3. **How much floor does it own outright?** A platform that needs clearance on all sides
   is a room, not a rig.

## The three ways to buy motion

**1. Actuators onto a frame you own.** Linear actuators bolt to the corners of an
aluminium extrusion rig and lift it. Qubic System is the clearest example: the QS-210
sells in 2, 2.5, 3 and 5 DoF configurations, and you climb the ladder later because the
original hardware stays in the chain. You keep the frame, so it works for driving, for
flight, and for whatever you build next.

**2. A complete platform.** You buy a machine: frame, motors, controller, software
licence. DOF Reality's HERO line is the best of this type because it publishes upgrade
kits (H3 to H4 $1,675, H3 to H6 $3,750, H4 to H6 $2,875). Yaw U is the same type of
product without the published upgrade path.

**3. DIY.** Roman Design's 2 DoF (free plans, under $500 build) and 6 DoF (CAD $279
plans, under $1,000 target build), MichaelRechtin's MotionSim (open source 2 DoF chair),
Departed Reality (hexapod parts, about $4,500 all in). Full detail in
[sources/diy/2026-12-08-diy-motion-platforms.md](../sources/diy/2026-12-08-diy-motion-platforms.md).

## Price correction from v1

The v1 of this note said "DOF Reality (Poland, $2,699 for 3 DoF)". That was wrong and the
confusion is worth recording so it does not recur: **$2,699 is the H2, which is 2 DoF.**
The actual figures at the manufacturer, checked 8 Dec 2026:

| Model | DoF | Price | Upgradeable |
|---|---|---|---|
| H2 | 2 (pitch, roll) | $2,699 | to H3, H6 |
| H3 racing | 3 (pitch, roll, yaw/rear traction) | $2,999 | to H6 |
| H3 flight | 3, with smoother gearboxes | $3,299 | to H6 |
| H4 | 4 (adds heave) | $4,399 | to H6 |
| H6 | 6 | $7,599 | terminal |

So the honest answer to "can I get motion for under $3,000": **yes, but 2 DoF, and only
just.** The H2 at $2,699 is real motion, pitch and roll, whole cockpit moving. The catch
is that nothing else is included: seat, flight controls, VR and PC are all extra, and
shipping is roughly $795 from Warsaw. A working 2 DoF setup lands nearer $4,000 to
$4,500 once a seat and shipping are added. And DOF Reality's own upgrade pricing means
reaching 3 DoF later costs an H3 or the H6 kit, not a small delta.

## What each buys, with the tenancy lens

| | Yaw U | DOF Reality H3 flight | Qubic QS-210 3 DoF | Roman Design DIY 2 DoF | MichaelRechtin MotionSim |
|---|---|---|---|---|---|
| Type | 360 degree platform | Full platform | Actuators on your frame | DIY 2 DoF cockpit | DIY 2 DoF chair |
| DoF | 3, fixed | 3, to 6 | 3, to 5 | 2 | 2 |
| Price | $5,600 (about £4,310) | $3,299 plus about $795 shipping | from £6,250 UK | free plans, under $500 build | free plans, parts cost |
| Weight | about 90 kg platform | about 79 kg in 2 boxes | actuators, plus your frame | light timber | light timber |
| Floor | 1.5 x 1.5 m, 2.0 m clearance | 3 x 5 ft | frame footprint | compact | compact |
| Dismantles for a move | No. One machine | Partly, 2 boxes from new | Yes. Extrusion comes apart | Yes, it is timber you built | Yes, base and chair separate |
| Noise | Motorised platform | Motorised platform | Actuators and frame | Steppers, wooden frame | Steppers, wooden frame |
| Vendor risk | Yaw VR closed, licensee in China | DOF Reality, Poland, 1 year warranty | Qubic, EU | none, you built it | none, you built it |

## The finding that still holds

**Unlimited 360 degree yaw and modularity are mutually exclusive at consumer prices.**

Yaw U rotates you continuously, which the actuator approach cannot do in a home rig at
all. That is architectural, not marketing: rotation needs a rotating platform, a platform
is a machine, and a machine cannot bolt onto a frame you already own. Yaw U is also the
one option that fails all three tenancy tests at once: 90 kg, one piece, and a 2.0 metre
clearance circle.

## Where I would actually start, given a shared flat

**Build the Roman Design 2 DoF.** Not because it is the best motion experience, but
because it is the only option where the downside is small: under $500 of materials, a
timber frame you can take apart in an afternoon, plans you can read before committing
anything, and every skill you learn transfers directly to the 6 DoF plans later. It also
answers the real question cheaply, which is whether motion in VR is worth this much
trouble to you.

Then, once the tenancy is permanent:

- If you want to grow a rig over years and keep it dual purpose, **Qubic actuators on an
  aluminium frame** (P1X Pro, £666 to £928) is the most modular commercial route. Start
  at 2 DoF (£3,750), add the pivot beam for 2.5, add the second pair for 3 (£6,250), then
  QS-CH2 for 5.
- If you want one machine that does flight and driving and upgrades to 6 DoF without a
  build, **DOF Reality H3 flight at $3,299**, then the H6 kit at $3,750 when you want it.
- If you want the yaw, **and only then**, Yaw U at $5,600. Buy it knowing the design owner
  is closed and seeking investors, that the support path runs through a Chinese licensee,
  and that it will not come apart for a move.

**Rule out for now:** the Roman Design 6 DoF and the Departed Reality hexapod. Both are
months of work and both are large, loud and awkward in a shared flat. They are the right
answer in a house, not in a rented room during a PhD.

## Open questions to settle before buying anything

1. Is sustained yaw actually needed for the flying you intend, or is it the idea of it?
   This is the only question that makes Yaw U the right answer.
2. Will you fly fixed wing, rotary, or both, and do you want the same rig for driving?
   A fixed-seat platform and a frame-based rig suit different answers.
3. What is the realistic session length? Motion plus VR gets uncomfortable fast, and that
   argues for a better built platform, not a cheaper one.
4. What is the next address? If a permanent home is more than a year away, delaying a
   major purchase is not a compromise, it is the correct answer.

## Version history

| Version | Date | Change |
|---|---|---|
| v1 | 2026-12-08 | Initial comparison and recommendation |
| v2 | 2026-12-08 | Corrected the DOF Reality pricing (H2 is $2,699, H3 flight is $3,299). Added the tenancy constraint, the tenancy comparison table, and the DIY starting recommendation |
