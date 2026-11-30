# <img src="docs/images/pong-logo.svg" alt="Pong logo" width="52"> Pong Radio hardware integration

Visit [pongradio.com](http://pongradio.com) to purchase Pong and latest information.

This repository contains:

* Information about the [USB](#usb-configuration) and [module](#module-configuration) variants of the Pong dual-band aviation radio.
* Mechanical drawings and STEP models
* KiCad libraries (symbol and footprint)
* Annotated system block diagrams
* [Pong v6 datasheet (PDF)](pong-v6/docs/pong-v6-datasheet.pdf)
* [Devkit details](#module-devkit-v2)
* Open a github issue or email info@pongradio.com if you have any questions or concerns.

## Module configuration

Designed for OEM integration into your product.

The Pong v6 receiver module has 30 castellated pins for soldering directly to a carrier PCB, as shown in the [Devkit 2 assembly](#module-devkit-v2).

* 3.6–5.5 V supply capable of delivering at least 500 mW
* Host TTL (3.3v) uart should be configured for 3 Mbaud, 8N1, without flow control.

<a href="pong-v6/mechanical/module/pong-v6-preview-module-iso.webp"><img src="pong-v6/mechanical/module/pong-v6-preview-module-iso.webp" alt="Isometric view of the Pong v6 module showing its castellated edges" width="480"></a>

[Front view](pong-v6/mechanical/module/pong-v6-preview-module-front.webp) · [Back view](pong-v6/mechanical/module/pong-v6-preview-module-back.webp)

<a href="pong-v6/mechanical/module/pong-v6-module-annotated-back.webp"><img src="pong-v6/mechanical/module/pong-v6-module-annotated-back.webp" alt="Pong v6 module pinout viewed from the back, with all 30 pads numbered and the power, UART, and antenna connections labeled" width="800"></a>

### Kicad design files

[![KiCad 10 library setup guide](https://img.shields.io/badge/KiCad-10-314CB0)](pong-v6/kicad/README.md)

The `Pong_v6` and `Pong_v6-breakout` schematic symbols share the `pong-v6:Pong-v6` carrier footprint.

| Module resource | Engineering files |
| --- | --- |
| Pong v6 datasheet | [PDF](pong-v6/docs/pong-v6-datasheet.pdf) |
| Schematic symbols | [KiCad symbol library](pong-v6/kicad/symbols/pong-lib.kicad_sym) · [Library setup guide](pong-v6/kicad/README.md) |
| Carrier PCB land pattern | [KiCad footprint](pong-v6/kicad/footprints/pong-v6.pretty/Pong-v6.kicad_mod) · [PDF drawing](pong-v6/mechanical/pcb/pong-v6-footprint.pdf) · [SVG drawing](pong-v6/mechanical/pcb/pong-v6-footprint.svg) |
| Module dimensions and carrier copper keepout | [PDF drawing](pong-v6/mechanical/module/pong-v6-module-drawing.pdf) · [SVG drawing](pong-v6/mechanical/module/pong-v6-module-drawing.svg) |
| Module 3D model | [STEP](pong-v6/mechanical/module/pong-v6-module.step) |

## Module devkit v2

Interested in integrating Pong into your product? Use the devkit for bench testing and design verification before spinning a board.

<a href="pong-v6-devkit-2/mechanical/pong-v6-devkit-2-preview-iso.webp"><img src="pong-v6-devkit-2/mechanical/pong-v6-devkit-2-preview-iso.webp" alt="Isometric view of Devkit 2 showing the Pong v6 module soldered to the carrier PCB" width="480"></a>

<a href="pong-v6-devkit-2/mechanical/pong-v6-devkit-2-annotated-front.webp"><img src="pong-v6-devkit-2/mechanical/pong-v6-devkit-2-annotated-front.webp" alt="Annotated front view of Devkit 2 showing USB and antenna connectors, headers, power controls, buttons, and LEDs" width="900"></a>

### Features

* SMA connectors for each antenna (50 ohm matched)
* USB-C interface
* Signal breakouts
* Integrated Display and user buttons for customization during integration and experimentation
* FTDI ↔ IO interface to Pong, IO pins, display, and leds
* Power control via USB-C

```mermaid
---
config:
  flowchart:
    minNodeWidth: 0
    rankSpacing: 22
    nodeSpacing: 20
    padding: 8
    subGraphTitleMargin:
      top: 8
      bottom: 124
  themeVariables:
    fontSize: 20px
  themeCSS: |
    .cluster rect, .node rect.label-container {
      stroke-width: 2px;
      vector-effect: non-scaling-stroke;
    }
    .flowchart-link:not(.edge-thickness-invisible) {
      stroke-width: 10px;
    }
    marker[id*="-point"] {
      overflow: visible;
    }
    marker[id*="-pointStart"] .arrowMarkerPath { transform-origin: left center; }
    marker[id*="-pointEnd"] .arrowMarkerPath { transform-origin: right center; }
    marker[id*="-point"] .arrowMarkerPath {
      transform-box: fill-box;
      transform: scale(3.25);
    }
    @media (prefers-color-scheme: dark) {
      .cluster rect { fill: #1F2937 !important; stroke: #8798AA !important; }
      .cluster-label .nodeLabel { color: #F8FAFC !important; }
      .node rect.label-container { fill: #CBD5E1 !important; }
      .node .nodeLabel, .node .nodeLabel p { color: #17212B !important; }
    }
---
flowchart LR

subgraph usb_port[USB-C ports]
    FTDI_USB_port[J1 Control]
    Pong_USB["J3 Pong USB<br/>Production test"]
end

subgraph pong [Pong]
    pong_logo["<img src='https://pongradio.com/assets/assets/images/pong_simple.e5694a777831d0f26986266a9eaa3563.svg' width='80' height='66' alt='Pong Radio'/>"]
    pong_reset[nRESET]
    pong_boot["<span style='display:inline-block;padding:12px 0;color:inherit'>nBOOT_EN</span>"]
    pong_en[EN]
    pong_serial[UART]
    pong_vin[Vin]
    pong_usb["USB D+/D−<br/>USB variant only"]
    978MHZ[978 MHz]
    1090MHZ[1090 MHz]
end

subgraph indicators[Display and LEDs]
    Display[OLED]
    LED_red[Red]
    LED_green[Green]
    LED_blue[Blue]
end

subgraph ftdi ["<span style='display:inline-block;text-align:center'>FTDI<br/><img src='data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABQAAAAUAgMAAADw5/WeAAAADFBMVEUAAAAnMT/Fz9kAAAC1CVi6AAAAAXRSTlMAQObYZgAAADRJREFUeNpjYNDQ0GBgQCFXrVrFwMAUGhrawLAKSK5iWBUFIpmiQCIo4mASIoJLHGIahi0A9/Adz/lvx5YAAAAASUVORK5CYII=' width='80' height='80' style='image-rendering:pixelated;margin-top:8px' alt=''/></span>"]
    ftdi_gpio["<span style='display:inline-block;padding:50px 0;color:inherit'>GPIO</span>"]
    ftdi_i2c[I2C]
    ftdi_power[GPIO BDBUS3]
    ftdi_reset[GPIO BDBUS5]
    ftdi_boot[GPIO BDBUS6]
    ftdi_en[GPIO BDBUS4]
    ftdi_serial[UART]
    ftdi_usb[USB]
end

subgraph user_buttons[User buttons]
    User_button_1["◉ Button 1"]
    User_button_2["◉ Button 2"]
    User_button_3["◉ Button 3"]
end

subgraph pong_buttons[Pong buttons]
    ResetButton["◉ SW2 Reset"]
    BootENButton["◉ SW4 Boot"]
end

subgraph antenna_ports[SMA ports]
    978SMA[J8 · 978 MHz]
    1090SMA[J7 · 1090 MHz]
end

Pong_USB <--> pong_usb
FTDI_USB_port <--> ftdi_usb
FTDI_USB_port -->|5 V| vin_switch[U5 VIN switch]
vin_switch -->|5 V| pong_vin
linkStyle 2,3 stroke:#d44949
ftdi_power --> power_mode["SW7 VIN mode<br/>Always on / Host"]
power_mode -->|Enable| vin_switch
ftdi_en --> pong_en
ResetButton --> pong_reset
ftdi_reset --> pong_reset
ftdi_boot --> pong_boot
ftdi_i2c --> Display
User_button_1 button1_gpio@--> ftdi_gpio
User_button_2 button2_gpio@--> ftdi_gpio
User_button_3 button3_gpio@--> ftdi_gpio
ftdi_gpio gpio_red@--> LED_red
ftdi_gpio gpio_green@--> LED_green
ftdi_gpio gpio_blue@--> LED_blue
ftdi_serial <--> pong_serial
BootENButton --> pong_boot
%% Keep the SMA connectors on the right while the RF signals point into Pong.
978MHZ ~~~ 978SMA
1090MHZ ~~~ 1090SMA
978SMA --> 978MHZ
1090SMA --> 1090MHZ

button1_gpio@{ curve: stepBefore }
button2_gpio@{ curve: step }
button3_gpio@{ curve: stepBefore }
gpio_red@{ curve: step }
gpio_green@{ curve: step }
gpio_blue@{ curve: step }

usb_port ~~~ User_button_1 & User_button_2 & User_button_3

style pong_logo fill:#F1F5F9,stroke:transparent
style pong_vin stroke:#d44949
style LED_red fill:#F87171,color:#17212B
style LED_green fill:#4ADE80,color:#17212B
style LED_blue fill:#60A5FA,color:#17212B
style 978MHZ stroke:#B8860B
style 1090MHZ stroke:#B8860B
style 978SMA stroke:#B8860B
style 1090SMA stroke:#B8860B
style Pong_USB stroke:#C0C0C0
style FTDI_USB_port stroke:#C0C0C0
```

[Front view](pong-v6-devkit-2/mechanical/pong-v6-devkit-2-preview-front.webp) · [Back view](pong-v6-devkit-2/mechanical/pong-v6-devkit-2-preview-back.webp)

| Devkit 2 resource | Engineering files |
| --- | --- |
| Dimensioned assembly drawing | [PDF drawing](pong-v6-devkit-2/mechanical/pong-v6-devkit-2-drawing.pdf) · [SVG drawing](pong-v6-devkit-2/mechanical/pong-v6-devkit-2-drawing.svg) |
| Assembly 3D model | [STEP](pong-v6-devkit-2/mechanical/pong-v6-devkit-2-assembly.step) |

## USB configuration

The Pong v6 USB assembly includes a USB-A plug.

<a href="pong-v6/mechanical/usb/pong-v6-preview-usb-iso.webp"><img src="pong-v6/mechanical/usb/pong-v6-preview-usb-iso.webp" alt="Isometric view of the Pong v6 USB assembly showing the USB-A plug and antenna connectors" width="400"></a>

[Front view](pong-v6/mechanical/usb/pong-v6-preview-usb-front.webp) · [Back view](pong-v6/mechanical/usb/pong-v6-preview-usb-back.webp)

| USB resource | Engineering files |
| --- | --- |
| Assembly dimensions and connector positions | [PDF drawing](pong-v6/mechanical/usb/pong-v6-usb-drawing.pdf) · [SVG drawing](pong-v6/mechanical/usb/pong-v6-usb-drawing.svg) |
| USB assembly 3D model | [STEP](pong-v6/mechanical/usb/pong-v6-usb.step) |
