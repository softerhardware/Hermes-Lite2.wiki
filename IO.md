


# HL2 General Purpose IO Assignment

This is the tentative IO assignment for the standard HL2 gateware. It is still possible to have options in the main gateware that when enabled use the IO differently for pins marked GW.

DB1, near LEDs.  Schematic page 6, A2:

| Pin | IO | Assignment | GW |
| --- | -- | ---------- | -- |
|  1 | 2.5V IO | CW Sidetone PWM | GW |
|  2 | 2.5V IO | ATU Tune Request | GW |
|  3 | 2.5V IO | TXD UART | GW |
|  4 | 2.5V IO | FAN PWM | GW |
|  5 | 2.5V IO | TX Envelope PWM inverted | GW |
|  6 | 2.5V IO | TX Envelope PWM | GW |
|  7 |  - | VLDS |
|  8 |  - | VLDS |
|  9 |  - | D2 LED |
| 10 |  - | CW/PTT |
| 11 |  - | D3 LED |
| 12 |  - | CW/PTT |
| 13 |  - | GND |
| 14 |  - | GND |
| 15 |  - | D4 LED low |
| 16 |  - | SCL1 |
| 17 |  - | D5 LED low |
| 18 |  - | SDA1 |
| 19 |  - | 3v3 |
| 20 |  - | 3v3 |

| Pin | IO | Assignment |
| --- | -- | ---------- |
| DB12-1 | 2.5V LVDS IO | TXN |
| DB12-2 | 2.5V LVDS IO | TXP |
| DB12-5 | 2.5V LVDS I | RXN |
| DB12-5 | 2.5V LVDS I | RXP |
| CN8-1 | 3.3V I | TX Inhibit |
| CN9-1 | 3.3V I | ATU Tune Acknowledge |
| CN10-1 | 3.3V I | Temporary MAC Alternate|
| TP2 | 2.5V I | RXD UART |
| TP7 | 3.3V I | |
| TP8 | 3.3V I | |
| TP9 | 3.3V I | |


