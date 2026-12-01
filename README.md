# DrumTime

A mechanical-ish clock with digit drums and a light bar

![DrumTime Banner](img/banner.gif)
[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https://github.com/M-Mrk/DrumTime/tree/main/pcb)

## Core Idea

A clock which displays the time without using typical arms or a display,
whilst staying quiet!

## Features

- Displaying time
    - Hours (Digit Drums)
    - Minutes (Digit Drums)
    - Seconds (Light Bar)
- Syncing time over ntp

### Digit Drums

The hours and minutes are displayed using 4 digit drums.
The decagonal prisms have a digit on each of the outer sides and are turned by motors.

Eventhough this involves mechanical movement it should be relatively quiet,
due to the use of StealthChop2 on the TMC2209 motor drivers and them only
turning every minute and not second.

### Light Bar

A bar of LEDs indicating the seconds, where a fully illuminated bar
indicates 60 seconds and an empty one 0.
It has got 33 individual LEDs, so one LED accounts for around 1.82 seconds.

## Why?

I wanted to build something bigger with more CAD and needed a clock.
This is also a cool project to show off
to explain what [Hack Club](https://hackclub.com/) is,
as it was built during [Hack Club's Forge](https://forge.hackclub.com/).

## Pictures

### CAD

#### Full

![Case in CAD fully assembled](img/cad-fully-assembled.png)

#### Missing top

![Case in CAD without top](img/cad-without-top.png)

### PCB

#### Schematic

![Schematic](img/schematic-root.png)

#### In editor

![pcb in editor front](img/pcb-front.png)
![pcb in editor back](img/pcb-back.png)

#### Render

![pcb render](img/pcb-render.png)

## How to build one

### Ordering and 3d printing

Get all the parts from the [BOM](bom.csv) including the pcb.

And 3d print all the parts from the [printable directory](cad/printable):

- 1x all the case parts in the [case folder](cad/case)
- 2x the [left drum](cad/drum/Left%20Drum.3mf)
- 2x the [right drum](cad/drum/Right%20Drum.3mf)
- 4x all the [numbers](cad/printable/numbers)
- 2x the [bearing holder](cad/printable/connectors/Bearings%20Holder.3mf)
- 4x the [motor holder arm](cad/printable/connectors/Motor%20Holder%20Arm.3mf)
- Optionally 4x each of the motor gaskets in the [connectors directory](cad/connectors)
to prevent vibrations

### Double Digit Assembly

Glue all the digits on the sides of the drums and
glue the magnets aswell next to the zero.
Press two bearings on each of the bearings holders and
press two opposite drums on it.

Add M1.6 heat inserts into the top of the motor arms. Optionally add the gaskets
before screwing the motors into the arms.
Finally press the motors with arms into the bearings.

You should now have 2 seperate assemblies with each 2 digit drums.

### Case

Add M2 heat inserts to all of the shoes on the bottom case and to the top case.
Screw the main pcb into the back wall of the bottom case.
Add the LED diffuser to the top case and screw the LED board into it.

### Connections

Connect the LED board to the main board with a female to female 1x4 JST PH cable.
Also connect all the motors to the main board, before
pressing the bearing holders into the bottom case and
screwing the motor holder arms into it.

### Cover

Finally Slide the top case on and screw it into place
from the back and bottom.

## How to flash the esp32

Connect to the esp32 over the usb-c port on the back and
navigate to the [firmware](firmware) directory.
Make sure you've got `idf.py` installed and run `idf.py -p PORT`
to build and flash the firmware to the ESP32.

## BOM

|Qty|Value                                                  |Footprint                                                       |Link                                                                                   |Unit Price (€)|MOQ         |Price (€)|Price (USD)|
|---|-------------------------------------------------------|----------------------------------------------------------------|---------------------------------------------------------------------------------------|--------------|------------|---------|-----------|
|6  |10uF                                                   |Capacitor_SMD:C_0805_2012Metric                                 |https://lcsc.com/product-detail/C15850.html                                            |0.0289        |20          |0.58     |0.6264     |
|20 |100nF                                                  |Capacitor_SMD:C_0603_1608Metric                                 |https://lcsc.com/product-detail/C14663.html                                            |0.0052        |100         |0.52     |0.5616     |
|3  |1uF                                                    |Capacitor_SMD:C_0603_1608Metric                                 |https://lcsc.com/product-detail/C15849.html                                            |0.0089        |50          |0.45     |0.486      |
|5  |22nF                                                   |Capacitor_SMD:C_0603_1608Metric                                 |https://lcsc.com/product-detail/C21122.html                                            |0.0052        |50          |0.26     |0.2808     |
|5  |100uF                                                  |lcsc:CAP-SMD_BD6.3-L6.6-W6.6-FD                                 |https://lcsc.com/product-detail/C320569.html                                           |0.1719        |5           |0.86     |0.9288     |
|1  |22uF                                                   |Capacitor_SMD:C_0805_2012Metric                                 |https://lcsc.com/product-detail/C45783.html                                            |0.1833        |20          |3.67     |3.9636     |
|4  |Motor                                                  |lcsc:CONN-TH_530470410                                          |https://lcsc.com/product-detail/C504989.html                                           |0.1151        |5           |0.58     |0.6264     |
|1  |USBLC6-2SC6                                            |lcsc:SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BL                          |https://lcsc.com/product-detail/C7519.html                                             |0.1459        |5           |0.73     |0.7884     |
|1  |Polyfuse                                               |lcsc:F2920                                                      |https://lcsc.com/product-detail/C21009.html                                            |0.1489        |5           |0.75     |0.81       |
|2  |LED_Conn                                               |Connector_JST:JST_PH_B4B-PH-K_1x04_P2.00mm_Vertical             |https://lcsc.com/product-detail/C265361.html                                           |0.0733        |5           |0.37     |0.3996     |
|4  |Hall                                                   |Connector_JST:JST_PH_B3B-PH-K_1x03_P2.00mm_Vertical             |https://lcsc.com/product-detail/C131339.html                                           |0.0387        |10          |0.39     |0.4212     |
|33 |                                                       |lcsc:LED0603-R-RD_WHITE                                         |https://lcsc.com/product-detail/C2290.html                                             |0.0115        |50          |0.58     |0.6264     |
|7  |10kR                                                   |Resistor_SMD:R_0603_1608Metric                                  |https://lcsc.com/product-detail/C25804.html                                            |0.0019        |100         |0.19     |0.2052     |
|1  |GL5528                                                 |lcsc:RES-TH_L5.1-W4.3-P3.40-D0.5                                |https://lcsc.com/product-detail/C10081.html                                            |0.0376        |10          |0.38     |0.4104     |
|5  |5.1kR                                                  |Resistor_SMD:R_0603_1608Metric                                  |https://lcsc.com/product-detail/C23186.html                                            |0.0015        |100         |0.15     |0.162      |
|1  |1kR                                                    |Resistor_SMD:R_0603_1608Metric                                  |https://lcsc.com/product-detail/C54920868.html                                         |0.0011        |100         |0.11     |0.1188     |
|5  |10R                                                    |Resistor_SMD:R_0805_2012Metric                                  |https://lcsc.com/product-detail/C17415.html                                            |0.0037        |100         |0.37     |0.3996     |
|1  |15kR                                                   |Resistor_SMD:R_0603_1608Metric                                  |https://lcsc.com/product-detail/C2906995.html                                          |0.0016        |100         |0.16     |0.1728     |
|8  |0.33R                                                  |Resistor_SMD:R_1206_3216Metric                                  |https://lcsc.com/product-detail/C2907351.html                                          |0.0057        |100         |0.57     |0.6156     |
|1  |ME6210A33PG                                            |lcsc:SOT-89_L4.5-W2.5-P1.50-LS4.2-BR                            |https://lcsc.com/product-detail/C85233.html                                            |0.0727        |5           |0.37     |0.3996     |
|1  |TPS22918TDBVRQ1                                        |lcsc:SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BR                          |https://lcsc.com/product-detail/C2653760.html                                          |0.476         |1           |0.48     |0.5184     |
|1  |ESP32-S3-WROOM-1-N8                                    |lcsc:WIFIM-SMD_ESP32-S3-WROOM-1-N8                              |https://lcsc.com/product-detail/C2913198.html                                          |4.5172        |1           |4.52     |4.8816     |
|1  |TJ-S1608SW6TDSLCCYRGB-A5                               |lcsc:LED-ARRAY-SMD_4P-L1.6-W0.8-BL-FD                           |https://lcsc.com/product-detail/C5356078.html                                          |0.0689        |5           |0.35     |0.378      |
|1  |IS31FL3236A-QFLS2-TR                                   |lcsc:QFN-44_L5.0-W5.0-P0.40-BL-EP                               |https://lcsc.com/product-detail/C246443.html                                           |0.6601        |1           |0.67     |0.7236     |
|4  |A3144EUA-T-JSM                                         |lcsc:TO-92S-3_L4.1-W1.7-P1.27-L                                 |https://lcsc.com/product-detail/C18188954.html                                         |0.1444        |5           |0.73     |0.7884     |
|4  |TMC2209-LA                                             |Package_DFN_QFN:VQFN-28-1EP_5x5mm_P0.5mm_EP3.7x3.7mm_ThermalVias|https://lcsc.com/product-detail/C2150710.html                                          |2.5737        |1           |10.3     |11.124     |
|1  |Type-C                                                 |lcsc:USB-C-TH_TYPE-C16PLCH10.0-B143                             |https://lcsc.com/product-detail/C49261586.html                                         |0.4155        |1           |0.42     |0.4536     |
|1  |PCB (All options default)                              |                                                                |https://cart.jlcpcb.com/quote                                                          |N/A           |5           |3.64     |3.9312     |
|1  |Stencil                                                |                                                                |https://cart.jlcpcb.com/quote                                                          |6.57          |1           |6.57     |7.0956     |
|4  |15BYG Motors (220mm cable)                             |                                                                |https://de.aliexpress.com/item/1005009520665217.html                                   |3.56          |1           |14.24    |15.3792    |
|4  |Deep Groove Ball Bearings ID 25mm X OD 37mm X Width 7mm|                                                                |https://de.aliexpress.com/item/1005007479595390.html                                   |2.65          |1           |10.6     |11.448     |
|4  |JST-PH 1x3 female jack                                 |                                                                |https://www.digikey.de/de/products/detail/jst-sales-america-inc/PHR-3/527357           |0.1           |1           |0.4      |0.432      |
|2  |JST-PH 1x4 female jack                                 |                                                                |https://www.digikey.de/de/products/detail/jst-sales-america-inc/PHR-4/608606           |0.09          |1           |0.18     |0.1944     |
|20 |JST-PH crimps                                          |                                                                |https://www.digikey.de/de/products/detail/jst-sales-america-inc/SPH-002T-P0-5L/26214743|0.035         |100         |3.5      |3.78       |
|   |                                                       |                                                                |                                                                                       |              |            |         |           |
|   |                                                       |                                                                |                                                                                       |              |Total Price:|64.96€   |74.1312$   |
