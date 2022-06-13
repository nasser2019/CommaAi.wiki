![Chevy](https://user-images.githubusercontent.com/37757984/82255575-ba71d880-9909-11ea-9143-d4670684426e.jpg)

[◄ Home](https://github.com/commaai/openpilot/wiki)

# GM Terms

[See general terms](https://github.com/commaai/openpilot/wiki/General-Terms).

Term | Abbreviation | Definition
--- | --- | ---
Advanced Safety Control Module | ASCM | Car computer/module that does sensor fusion from Radar and Camera to create ACC and LKA messages to PCM (powertrain control module). Typically located in the trunk.
Calibration | n/a | Packaged adjustments to running parameters of firmware running on GM vehicles. Updates available from SPS within [TIS2Web](https://www.acdelcotds.com)
Firmware | n/a | Base operating system for various devices throughout the vehicle. Updates available from SPS within [TIS2Web](https://www.acdelcotds.com)
GDS2 | Global Diagnostic System 2 | GM system for advanced diagnostics and firmware flashing
GMLAN | GM Local Area Network | Single wire propriety interface present on the CAN connector in GM vehicles.
MDI | Multiple Diagnostic Interface | GM service device connecting the vehicle to a computer. Lower price generics exist such as vxdiag.
SPS | Service Programming System | Firmware and calibrations within the TIS2Web application. Updates can be seen for vehicles by VIN without cost [here](https://tis2web.service.gm.com/tis2web).
Tech2Win | Tech2 for Windows | Emulated legacy diagnostic interfaces for Windows. Runs in an emulated terminal.
TIS2Web | Techline Information System | [ACDelco site](https://www.acdelcotds.com) providing diagnostics and firmware for cars on a subscription basis. Interacts with vehicle via GM MDI. Java webstart application.

# Vehicle Requirements

The GM RPO code for `CRUISE CONTROL AUTOMATIC, ADAPTIVE WITH STOP/GO` is `KSG`. Most GM 2016-2020 vehicles with ACC, LKA can be supported. 
 
Look for the smooth Chevy logo on the grill, which is transparent to radar. Car dealers will often reuse external photos, so don't trust them. The left panel of the steering wheel will have a central button to adjust follow distance.

<img src="https://user-images.githubusercontent.com/42746943/138180827-c339ad21-14f3-4ef5-af95-ced5faeccce0.jpg" width="400">

<img src="https://media.discordapp.net/attachments/524611823090008065/572962897202774029/Cf8RfUjUkAEfliS.png" width="400">

Volt ASCM is the trunk, on the driver side, behind the storage cabinet:

<img src="https://media.discordapp.net/attachments/642826052544233491/653393851813199883/20191208_163317.jpg" width="400">

## Unofficial Vehicles

Any GM vehicle 2016+ with front camera and lane keeping. These will only control steering, not gas/brake. With a comma pedal, limited longitudinal control is possible by using Low gear to decelerate. To upstream these vehicles, find a CAN bus and command to control friction brakes!

For the Chevy Bolt, see the [openpilot Bolt wiki](https://github.com/commaai/openpilot/wiki/Chevy-Bolt).

# Capabilities

First engage must be above 18 mph.

### Minimum Speeds

All: Below 8 mph, LKA steering is unavailable.

2017: 18 mph longitudinal control, although 0 mph often works, but sometimes cruise faults.

2018+: 0 mph longitudinal control

### Auto-Resume

2017: Auto-resumes from stop at 0mph.

2018+: Must press RESUME to resume from stop.

# Hardware

## Recommended

1. [comma three devkit w/ OBD-II car harness](https://comma.ai/shop/products/three)
2. [ASCM wiring harness](https://leepauldinginc.square.site/product/gm-volt-harness-for-open-pilot/20?cs=true)
<br><img src="https://cdn.discordapp.com/attachments/524611823090008065/578723742100881409/Volt_Wiring_Without_Giraffe.png" width="600">

## Other ASCM Harness Methods
* Bypass ASCM and power the radar, choose one of:
    1. [GM Giraffe](https://zoneos.com/shop/) - $300-$500
    <br><img src="https://cdn.discordapp.com/attachments/524611823090008065/715799632176742440/20200210_231051.jpg" width="300">
    2. ASCM connector [Amazon](https://www.amazon.com/gp/product/B000UF24KE/) / [Amazon alt](https://www.amazon.com/dp/B01MULGCTM/) - $7-10 + Cam molex connector [digikey](https://www.digikey.com/product-detail/en/molex-llc/0348250124/WM10326-ND/4504599) - $10
    3. 0.1" header [homebrew harness](https://zoneos.com/volt/#manual-radar)

## Harness Examples

ASCM 14-pin stub

<img src="https://cdn.discordapp.com/attachments/631935882756358174/716016754509480056/20200529_1250562.jpg" width="300">
<img src="https://cdn.discordapp.com/attachments/631935882756358174/716016757436973056/20200529_1251122.jpg" width="300">
<img src="https://cdn.discordapp.com/attachments/631935882756358174/716016758405988402/20200529_1251432.jpg" width="300">

Camera stub

<img src="https://cdn.discordapp.com/attachments/643098390363766798/650085947395801102/20190928_134009.jpg" width="400">

Connect switched +12V (e.g. ignition on, rearview mirror connector or driver fusebox) to pin 9 (radar power) of cam connector. This will turn on the front radar when the car is powered on.

**Original instructions from [Zoneos](https://zoneos.com/volt/)**

# Homemade OBD-II to OBD-C Harness
  Map OBD-II to [OBD-C female (at comma device) schematic](https://github.com/commaai/neo/blob/master/car_harness/OBD-C.sch.pdf)

|   | OBD-II |   | OBD-C |
|---|---|---|---|
| 4 | GND | GND | |
| 6 | CAN1H | A2 | CAN0H |
| 14 | CAN1L | A3 | CAN0L |
| 3 | CAN2H | A11 | CAN1H |
| 11 | CAN2L | A10 | CAN1L |
| 12 | CAN3H | B2 | CAN2H 
| 13 | CAN3L | B3 | CAN2L 
| 16 | 12V | VBUS | |
| | | B8 | SBU2 1kΩ to GND |

# CAN Error, OBD-C Connector Orientation

ODB-C cable orientation matters. If you receive a CAN Error, flip the OBD-C connector orientation 180º either at the male-to-male adapter or at the OBD-II car port.

# Troubleshooting Open Pilot's Cruise Fault Warning on Volt (Brake Pedal Positioning)

An [issue](https://github.com/commaai/openpilot/issues/24223) where ACC brake-pressed is not the same as openpilot brake-pressed. This causes a cruise fault or controls mismatched warning when engaging, tapping the brakes, or hitting bumps. 

The pedal failure is addressed by service bulletin for 2016-2017 Volt Brake Pedal Push Rod Retainer (part 39081933), [TSB 16-NA-147](https://static.nhtsa.gov/odi/tsbs/2017/MC-10137629-9999.pdf). If using the top of your foot to pull up on the brake pedal resolves the fault, this is likely the cause.

GM dealerships may fix this fault for free - just make sure to remove the OBD-II splitter and put the ASCM toggle switch in dealer mode before taking the Volt in for service.

This condition is often mis-diagnosed by service centers - their first diagnostic step is usually to re-flash the front camera and/or radar sensor. Politely referencing TSB 16-NA-147 should help guide the service department on the right path.

# Forks that Play Nice with GM Vehicles

* [Twilsonco Volt GM Fork](https://github.com/twilsonco/openpilot)