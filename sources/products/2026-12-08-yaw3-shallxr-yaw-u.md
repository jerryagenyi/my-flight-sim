---
id: SRC-PRODUCT-YAW3-SHALLXR-2026
type: vendor
title: "YAW3 / Yaw U motion simulator (Yaw VR, now sold by licensee ShallxR)"
url: https://shallxr.com/pages/yaw-u-motion-simulator
captured_at: 2026-12-08
status: captured
bot: ForgeBot
created: 2026-12-08
version: v2
sources:
  - https://shallxr.com/pages/yaw-u-motion-simulator
  - https://shallxr.com/products/yaw-u
  - https://www.yawvr.com/
  - https://shop.yawvr.com/product/yaw3-motion-simulator/
  - https://vrarwiki.com/wiki/Motion_simulator
---

# Product: YAW3 and its successor Yaw U

## The short version

Yaw VR (Hungarian, the original designer) is **temporarily closed and looking for
investors**. Its site now routes all sales to ShallxR, a licensee partner in China
(ShallxR Technology Co., Limited, Hong Kong, warehouse in Shanghai). The product
formerly sold as YAW3 is now sold as **Yaw U** at a higher price.

My interest and my concern: **Yaw U is a closed system, not a modular one.** You buy
the whole machine and you cannot add degrees of freedom later. That is the opposite of
the Qubic approach, where actuators bolt onto a frame you own and you can climb from
2 DoF to 5 DoF.

## Company status (checked 8 Dec 2026)

From yawvr.com, verbatim from the page banner:

> YAW VR IS TEMPORARY CLOSED! WE ARE LOOKING FOR INVESTORS!

The same page states that ShallxR is "a Yaw VR licensee partner, and the simulator was
developed based on Yaw VR design", and points buyers to the ShallxR store. The VR/AR
Wiki entry (reviewed 6 Oct 2026) says the same: as of October 2026 the Yaw VR site says
the company is "temporary closed" and looking for investors, and directs buyers of the
YAW3 to its licensee partner ShallXR in China.

Consequence: support, spares and firmware for the machine come from a company that
has just been restructured, with the actual design now licensed to a separate Chinese
entity. Worth weighing against a European manufacturer with an open upgrade path.

## What the vendor claims (ShallxR and Yaw VR pages)

| Spec | Claim |
|---|---|
| Yaw | Unlimited 360 degrees, up to 360 degrees/second, no mechanical stop, industrial slip ring |
| Pitch | 70 degrees, up to 160 degrees/second |
| Roll | 40 degrees (Yaw VR's own site says 42) |
| Motors | 3, 350W each, 950W combined |
| Drive | Steel gear plus 50:1 planetary, zero belt slippage |
| Payload | 130 kg (287 lb) |
| Platform weight | about 90 kg (198 lb) |
| Control latency | under 10 ms end to end |
| Power | 220V, free step-up transformer for 110 to 120V regions |
| Footprint | 150 x 70 x 66 cm, 1.5 x 1.5 m floor, 2.0 m diameter clearance recommended |
| Software | GameLink v2.75, 60+ native games, 145+ via SRS |
| VR compensation | OXRMC (Pimax/PCVR) and Infuse VR (Quest/Pico) |

Yaw VR's own pitch for the design is that motion range is what matters over time: with
insufficient range the motion becomes "unnatural, jerky, unstable, and unconvincing".

## Prices (checked 8 Dec 2026)

ShallxR quotes in USD, DDP to most countries, so no import duty or VAT on delivery for
UK buyers. Sterling conversion at 0.76957 GBP per USD.

| Item | Price | GBP equivalent |
|---|---|---|
| Yaw U Standard | $5,600 | about £4,310 |
| Yaw U Bundle (adds T-slot central mount and side rails) | $6,400 | about £4,925 |
| Yaw U Business (commercial, 24h burn-in, multi-unit) | $10,000 | about £7,696 |
| YawVR expert video consultation, 1 hour | $100 | about £77 |
| Basic seat for Yaw U/2/3 | $360 | about £277 |
| Central mount system for Yaw U/2 | $360 | about £277 |
| YAW3 at the old Yaw VR shop (still listed) | $3,990 | about £3,071 |

The YAW3 listing at shop.yawvr.com states the price excludes custom fees and local
taxes, and that the VR headset, wheel, pedals and seat are not included.

Note the price step: the same hardware family was $3,990 as YAW3 and is $5,600 as Yaw
U Standard. What you additionally get for the $1,610 is the bundle-grade frame and the
new branding, not more motion range.

## The modularity problem, stated plainly

This is the core issue and it is structural, not a missing accessory.

**What Yaw U is:** a complete platform with its own frame, its own seat option, its own
motors, its own controller and its own software licence. It is a turnkey machine.

**What that rules out:**
- **No upgrade to more DoF.** Three DoF is the ceiling. There is no surge, no sway, no
  heave, and no published path to add them later. DOF Reality sells an H3 to H6 upgrade
  kit for exactly this reason; ShallxR sells no equivalent.
- **No reuse of your existing rig.** You cannot mount it onto a Sim-Lab P1X Pro or any
  other frame you own. The platform is the frame.
- **No reuse of your existing seat.** It is designed around a flat-bottomed gaming chair
  or their own seat at $360. A bucket seat is a separate purchase.
- **Peripheral mounting is an add-on.** HOTAS, yoke and monitor mounts are only in the
  $6,400 Bundle, or bought separately at $360 for the central mount.
- **Software is tied to the vendor.** GameLink v2.75 is licensed per machine. The
  controller app and the VR compensation layer are vendor components too.

**What you get for that:** genuinely unlimited 360 degree yaw at 360 degrees per second,
which no competitor offers and which the actuator approach cannot replicate in a
consumer frame at all. The trade-off is real and it is not close: Yaw U is the only one
of these that rotates continuously.

**The commercial risk on top:** the original company behind the design is closed and
seeking investors, and the product is now made and sold by a licensee in China. A
£4,300 machine whose support path runs through that arrangement is a different kind of
commitment from one you can service yourself.

## Where this sits in the wider market

Prices are USD, converted at 0.76957 GBP per USD for comparison.

| Platform | Type | DoF | Price | Modularity |
|---|---|---|---|---|
| Yaw U Standard | 360 degree platform | 3 (yaw, pitch, roll) | $5,600 / about £4,310 | Closed. No upgrade path |
| Yaw3 (old Yaw VR shop) | 360 degree platform | 3 | $3,990 / about £3,071 | Closed. Same design, older price |
| DOF Reality HERO H3 flight | Full platform, rig included | 3 (pitch, roll, yaw) | $3,299 / about £2,539 (racing H3 $2,999) | Open. H3 to H6 kit $3,750, H3 to H4 $1,675 |
| DOF Reality HERO H2 | Full platform, rig included | 2 (pitch, roll) | $2,699 / about £2,077 | Open. H2 to H3 and H2 to H6 kits |
| DOF Reality HERO H6 | Full platform | 6 | $7,599 / about £5,848 | Terminal |
| Qubic QS-210 2 DoF | Actuators for your own frame | 2 | from £3,750 UK, VAT included | Open. 2 to 2.5 to 3 to 5 DoF |
| Qubic QS-210 3 DoF | Actuators for your own frame | 3 | from £6,250 UK, VAT included | Open |
| Qubic QS-210 5 DoF | Actuators plus QS-CH2 | 5 | from £16,975 UK | Open |

## Notes on the earlier bookmark set

The Raindrop collection already held the Yaw VR shop page (7 Dec 2024), the DOF Reality
HERO H3 in both flight and universal versions, the 2DOF and 6DOF DIY routes
(Departed Reality, MichaelRechtin/MotionSim, Roman Design's 2DOF file package) and the
Yaw U page (added 8 Dec 2026). The interest in unlimited yaw has been there since at
least December 2024.

## Version history

| Version | Date | Change |
|---|---|---|
| v1 | 2026-12-08 | Initial capture: vendor claims, company status, prices, modularity analysis |
| v2 | 2026-12-08 | Corrected the DOF Reality comparison rows: H3 flight is $3,299 and H2 is $2,699, split into their own rows |