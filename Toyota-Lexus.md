![toyota lexus](https://user-images.githubusercontent.com/37757984/81997758-90689f80-9605-11ea-98c5-cbdf92f49e30.jpeg)

[◄ Home](../wiki)

Table of Contents
=================

   * [Supported Toyota/Lexus Vehicles](#supported-toyotalexus-vehicles)
      * [Toyota Camry Support](#toyota-camry-support)
      * [2021+ Toyota ECU Security Key Support (new `STEERING_LKA` + More)](#2021-toyota-ecu-security-key-support-new-steering_lka--more)
   * [Toyota/Lexus Terms](#toyotalexus-terms)
      * [Toyota Safety Sense (TSS) Versions](#toyota-safety-sense-tss-versions)
      * [Terms and Abbreviations](#terms-and-abbreviations)
   * [openpilot Capabilities](#openpilot-capabilities)
      * [Lateral Control](#lateral-control)
         * [Torque](#torque)
         * [Steering Sensor](#steering-sensor)
         * [openpilot Replaces LDA LTA](#openpilot-replaces-lda-lta)
      * [Longitudinal Control](#longitudinal-control)
         * [TSS2 Vehicles](#tss2-vehicles)
         * [TSSP Vehicles](#tssp-vehicles)
         * [Stock vs openpilot Longitudinal Control Differences](#stock-vs-openpilot-longitudinal-control-differences)
   * [Community Features](#community-features)
      * [comma pedal](#comma-pedal)
      * [SDSU (SmartDSU/SmartenedDSU)](#sdsu-smartdsusmarteneddsu)
      * [Zorro Steering Sensor (ZSS)](#zorro-steering-sensor-zss)
      * [Manual Transmission (6MT)](#manual-transmission-6MT)
   * [Common Toyota/Lexus Questions:](#common-toyotalexus-questions)
      * [How can I find out what version of Toyota Safety Sense (TSS) or other features my car has?](#how-can-i-find-out-what-version-of-toyota-safety-sense-tss-or-other-features-my-car-has)

# Supported Toyota/Lexus Vehicles

The most up-to-date list of supported vehicles is on the [openpilot main page](https://github.com/commaai/openpilot#supported-cars).  Please take careful note of the following columns and **pay attention to and read any footnotes**:
* <u>Supported Package</u> - Mandatory trim levels or options required for openpilot to work, if any.  All means all versions of this model work.
* <u>ACC</u> - What is in charge of [longitudinal control](https://github.com/commaai/openpilot/wiki/Toyota-Lexus#longitudinal-control). This can be either Stock (your vehicle's cruise control system) or openpilot. 
  * Footnote 3 applies to a number of Toyota vehicles.  See discussion of [Disconnecting DSU](#).
* <u>No ACC accel below</u> - Cruise control will not work below these speeds.  0 mph means that the vehicle is capable of stop-and-go driving.
  * Footnote 1, see the [comma pedal](https://github.com/commaai/openpilot/wiki/Toyota-Lexus#comma-pedal).
  * For footnote 4 see [openpilot Camry Support](https://github.com/commaai/openpilot/wiki/Toyota-Lexus#toyota-camry-support).
* <u>No ALC below</u> - No [lateral control](https://github.com/commaai/openpilot/wiki/Toyota-Lexus#lateral-control), this doesn't apply to any supported Toyota/Lexus vehicles currently.

## Toyota Camry Support
Toyota Camry / Camry Hybrid 2018-20 can only use Stock adaptive cruise control due to having the radar directly control gas and brakes, with no external DSU to unplug. (unplugging the radar = no radar tracks and no ACC)

For 2018-2020 Camry models which don't have Full-Speed Range Dynamic Radar Cruise Control <u>openpilot will not function below 25mph</u> this includes the 4CYL L, 4CYL LE and 4CYL SE non-hybrid models.  There is no current solution for this, these vehicles **cannot** use a comma pedal to solve this issue.  This is because these models use a Continental radar not used on other vehicles and messages from the radar cut out completely below 25mph.

This limitation does not apply to Camry models with Full-Speed Range Dynamic Radar Cruise Control including the (2018-2020 XLE, XSE, LE HV, XLE HV, and SE HV)

## 2021+ Toyota ECU Security Key Support (new `STEERING_LKA` + More)

[![](https://shields.io/endpoint?url=https%3A%2F%2Fcellshield.info%2Fgs%3FspreadSheetId%3D1MKS78_utvbAe74Xv7zszgEnn6JrtBgpgYlVOfoIvLEw%26cellRange%3DNumberOfBountyContributors)](https://docs.google.com/spreadsheets/d/1MKS78_utvbAe74Xv7zszgEnn6JrtBgpgYlVOfoIvLEw/edit#gid=0&range=NumberOfBountyContributors) 
[![Current Bounty Amount](https://shields.io/endpoint?url=https%3A%2F%2Fcellshield.info%2Fgs%3FspreadSheetId%3D1MKS78_utvbAe74Xv7zszgEnn6JrtBgpgYlVOfoIvLEw%26cellRange%3DTotalBountyAmount&label=Current%20Bounty%20Amount)](https://docs.google.com/spreadsheets/d/1MKS78_utvbAe74Xv7zszgEnn6JrtBgpgYlVOfoIvLEw/edit#gid=0&range=TotalBountyAmount) 

There is a new `STEERING_LKA` message and more in some new Toyotas that currently has an unknown "authentication code" scheme appended to the end. The algorithm and security system for this "authentication code" is currently unknown and OP is unable to control latitude.

Known vehicles with Toyota ECU Security Key on the Forward Recognition Camera which OP does not currently support:

* 2021+ RAV4 Prime
  * Known as RAV4 PHEV in non-North American markets
* 2021+ Venza
* 2021+ Sienna
* (EUDM/JDM/MXDM) 2021+ Yaris GR
  * While OP will never support manuals officially, users have hacked OP on forks to work on manual Toyotas without ECU Security Key such as the manual Corolla. 
* (USDM) 2022+ Corolla Cross (Speculated from TechInfo lookup)  
  * Not applicable to Thailand or Brazil.
* (EUDM/JDM/MXDM) 2021+ Yaris Cross Hybrid
* (EUDM/JDM/MXDM) 2020+ Yaris Hybrid (Speculated from TechInfo lookup)
* 2022+ Lexus NX (Speculated from TechInfo lookup)
* 2022+ Tundra (Speculated from TechInfo lookup)
* 2023+ Sequoia (Speculated from Being a Tundra With a SUV Body)
* 2023+ bz4x (Speculated from TechInfo lookup, also probably the same for sister rebranded Subaru Solterra, also probably applies to whatever they will rename this model's stupid name to in future model years)

TechInfo lookup is looking at Toyota's Techinfo site (payment required, minimum $20) and seeing if replacing the "Object recognition camera" / "Forward recognition camera" requires an ECU Security Key update. https://discord.com/channels/469524606043160576/524327905937850394/894262224552624228 

The absence of a model on this list doesn't mean that the vehicle is unaffected. It may mean it wasn't looked up yet.

Vehicles that have been looked up to not have ECU Security Key, but support hasn't been added yet:

* <none> 

Follow the discussion below for more info such as a timeline of events so far, or visit the Discord and search "ECU Security":

https://github.com/commaai/openpilot/discussions/19932

There is also an open bounty for support. Please see the discussion above and the linked spreadsheet in there for more information:

Note: Some may also refer to this as "TSS2.1" before it was later discovered that there are vehicles with TSS2.5 that do not have ECU Security Key such as the 2021 Toyota Camry and the 2021 Toyota Highlander later. "TSS2.1" was a misnomer in retrospect. All to say, a reasonable guess is that ECU Security Key may be rolled out to more models including revisions of or future TSS2.5 models.

# Toyota/Lexus Terms

The following terms are specific to Toyota and Lexus vehicles and are often used in discussions. 

For general terms, [go here](../wiki/General-Terms).

## Toyota Safety Sense (TSS) Versions

Term | Abbreviation | Definition
--- | --- | ---
Toyota Safety Sense 2.0 | TSS2 TSS 2.0| TSS2 builds on the previous TSS-C and TSS-P suites, and consists of six active safety and driver assistance systems: PCS, DRCC, LDA, AHB, RSA, and LTA. It has a better angle sensor, and supports full range ACC on all openpilot compatible models.
Toyota Safety Sense P | TSSP TSS-P| An advanced active safety package for mid-size and large vehicles, and consists of six active safety and driver assistance systems: PCS, LDA, and AHB. Includes a DSU which does ACC and AEB.
Toyota Safety Sense C | TSSC TSS-C| An advanced active safety package for compact vehicles, and consists of six active safety and driver assistance systems: PCS, DRCC, LDA, and AHB. It does not feature lane keep assist, thus is not compatible with openpilot.

## Terms and Abbreviations
Term | Abbreviation | Definition
--- | --- | ---
Driver Support Unit | DSU | This embedded system implements cruise control and Automatic Emergency Braking in some Toyota cars.
Pre-Collision System | PCS | May also include pedestrian detection and be written as PCS w/PD.  This is the main AEB feature.
Dynamic Radar Cruise Control | DRCC | This is ACC, and may be full speed depending on the model
Lane Departure Alert | LDA | The audible alert when leaving a lane.  May also include Steering Assist and be listed as LDA w/SA
Auto High Beams | AHB | Pretty straight forward.
Road Sign Assist | RSA* | The thing that displays speed limit and stop signs on your dash.
Lane Tracing Assist | LTA | The stock feature that enables lane centering or lane keeping while using DRCC

* RSA Is not available on Canadian sold TSS2.0 or TSS2.5+ Models.

# openpilot Capabilities

## Lateral Control

Control over the steering wheel.  openpilot handles lateral control for all supported Toyota/Lexus vehicles.  However, some TSSP vehicles may have jerky non-precise steering as noted in [Steering Sensor](https://github.com/commaai/openpilot/wiki/Toyota-Lexus#steering-sensor).

### Torque

Toyotas have very good torque, and work well on local and highway roads.

### Steering Sensor

TSS2 Toyotas have a great angle sensor, as well as select 2019+ TSSP Toyotas.
Most TSSP Toyotas have a bad angle sensor. This results in jerky, non-precise steering. The worst culprit of this is the Prius. This can be fixed on some models with a ZSS.

### openpilot Replaces LDA LTA

As noted in the [comma.ai FAQ](https://comma.ai/faq), openpilot replaces the LDA and LTA features on Toyota and Lexus vehicles when openpilot is enabled.  LDA alerts will originate from openpilot when openpilot is enabled, even when the cruise control feature is not enabled.  You can disable LDA warnings inside the openpilot settings.  Sadly, if your vehicle is equiped with LDA w/SA, openpilot does not currently emulate the Steering Assist function when the cruise control is disabled.  

## Longitudinal Control

Control over the gas and brakes.

### TSS2 Vehicles

openpilot handles longitudinal control for these vehicles without any additional modifications.  AEB and blindspot warning will continue to function as they did on the original vehicle.  There is no option on these vehicles to use Stock ACC while using openpilot.

### TSSP Vehicles

The Driver Support Unit is what controls AEB and longitudinal on TSSP cars. This unit must be unplugged to give openpilot control, although this removes AEB.  Users are strongly discouraged from disconnecting their DSU and abandoning AEB.  Instead, a [SDSU](https://github.com/commaai/openpilot/wiki/Toyota-Lexus#sdsu-smartdsusmarteneddsu) solves this problem, by passing through the correct AEB messages while allowing openpilot to control longitudinal.

TSSP vehicle owners have the benefit of choosing to use openpilot or stock ACC, this is not an option for TSS2 vehicle owners.  SmartenedDSU owners may also have the option to switch between stock and openpilot for each drive.

It is possible to enable OP stop-and-go in TSSP vehicles with a non-zero value for "no ACC accel below" on the [official supported cars list](https://github.com/commaai/openpilot#supported-cars) with an SDSU and [comma pedal](../wiki/comma-pedal). Some models may have luck with only an SDSU and the 2-line "SnG hack". See the discord for more information.

### Stock vs openpilot Longitudinal Control Differences

Both systems work well and there are numerous people who prefer one system over the other.  Generally, the stock ACC is slower to accelerate from a stop and will keep a larger following distance as low speed.  openpilot on the other hand accelerates more aggressively and maintains a closer distance at low speeds but a larger distance as high (freeway) speeds.  Some hybrid owners prefer the stock system because its gentler acceleration profile means less use of the internal combustion engine in traffic.

# Community Features

## comma pedal

A [comma pedal](../wiki/comma-pedal) allows Toyotas without full-range cruise control to gain stop-and-go using openpilot with a device plugged into the gas pedal.

## SDSU (SmartDSU/SmartenedDSU)

Upgrades the Driver Support Unit to passthrough AEB and enable openpilot longitudinal control.  [SDSU](https://github.com/wocsor/panda/tree/smart_dsu) was first sold as an external, harness-style contraption, and later the [SmartenedDSU](https://discord.com/channels/469524606043160576/532179801474203649/687669433145229385) (DSU modified by forwarding a severed CAN connection back into the network by way of an onboard, stripped down, reflashed Panda) and became preferred, with quick creation/installation.

* [Smart DSU](https://github.com/commaai/openpilot/wiki/Smart-DSU)

## Zorro Steering Sensor (ZSS)

Upgrades TSSP cars with a [better angle sensor](https://github.com/zorrobyte/betterToyotaAngleSensorForOP) which allows more accurate steering with openpilot.

## Manual Transmission (6MT)

Although **not officially supported**, a very small change is required to get openpilot functioning with a Toyota manual transmission. All that is necessary (other than [fingerprinting](https://github.com/commaai/openpilot/wiki/Fingerprinting)) is to change `LOW_SPEED_LOCKOUT` in `/selfdrive/car/toyota/carstate.py` from `2` to `False`, like in [this commit](https://github.com/bscholer/openpilot/commit/aa9f513cd31fdc92104e4a75e9e851e4416a3c85).

This [video](https://youtu.be/ITxknEpp9R8) describes how it operates. TL;DR in gears > 1st, and at > ~18mph. Below that, everything disengages (unless using sunnypilot, only ACC disengages).

This has been tested in TSS2 Corolla Hatchbacks from 2019 to 2022.

# Common Toyota/Lexus Questions:

## How can I find out what version of Toyota Safety Sense (TSS) or other features my car has?
> A couple of helpful links.  You can lookup you vehicle details using your VIN on the [Toyota Vehicle Information Lookup](https://www.toyota.com/owners/my-vehicle/vehicle-specification).  You can also review this handy [TSS Applicability Chart](https://engage.toyota.com/static/images/toyota_safety_sense/TSS_Applicability_Chart.pdf)

## How do I remove the camera cover in my car?

![toyota-cover-removal](https://user-images.githubusercontent.com/5363/150480081-97478ccb-ca4a-42c2-bf73-56ffde67433a.jpeg)


# Links:

* 2010-2015 [Prius wiring drawing](https://cdn.discordapp.com/attachments/524327905937850394/779136097498169364/2010-2015-Prius-schematic-v1.1.png)
* [Toyota Wiring Harnesses](https://www.toyota-tech.eu/wire_harness_rm/RM06H0E.pdf)