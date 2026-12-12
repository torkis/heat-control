# Heat controller for Home Assistant

An ESP32-S3 based heating controller running ESPHome: OpenTherm boiler control with a PID thermostat, 4 relays for heating zones and the hot water circulation pump, a 0-10 V analog output and BLE temperature sensors.

📖 Project page: **https://torkis.me/projects/heat-control/** ([magyarul](https://torkis.me/hu/projects/heat-control/))

![PCB layout](docs/images/pcb-layout.png)

## Overview

- **OpenTherm** interface to the boiler, galvanically isolated with two PC817 optocouplers. It works with **any boiler that has an OpenTherm interface**, not just one make. The ESP sets the central heating flow temperature and the hot water setpoint, and reads the boiler state (flame, modulation level, flow and return temperature, faults).
- **4 relays** (Omron G5NB, 24 V coil) with potential-free contacts: two heating zones (zone valves), the hot water circulation pump and one spare.
- **0-10 V output** from a filtered PWM signal through an LM358 amplifier, for any device with a 0-10 V analog input. Currently it controls a Lossnay heat recovery ventilation unit.
- **1-Wire** connector with a 4.7 k pull-up and a 10-pin **expansion header** (GPIOs, UART).
- The ESP32-S3's **Bluetooth** reads Xiaomi thermometers (BTHome firmware) directly.

## Repository layout

| Path | Content |
|---|---|
| `docs/heat-control-schematic.pdf` | Schematic + PCB print |
| `docs/bom.csv` | Bill of materials with notes |
| `docs/images/` | Schematic and PCB layout previews |
| `production/heat-control-gerber.zip` | Gerber and drill files |
| `esphome/` | ESPHome configuration |

The smallest ESP32-S3-WROOM-1-N4 (4 MB flash) is enough; a module with more flash also fits (set `flash_size` in the YAML).

Ready-to-order files are attached to every [release](https://github.com/torkis/heat-control/releases/latest).

## Power supply

- Input: P1 (VIN, 24 V DC, the relay coils are 24 V types). D12 S1M in series protects against reverse polarity.
- U1 MP1584 module set to 3.3 V (VCC) for the ESP32-S3. **Set and check the output voltage before fitting the module!**
- On an adjustable module, replace the trimmer with 47 k ∥ 56 k (≈ 25.5 k; with the module's 8.2 k bottom resistor this gives ≈ 3.29 V).
- IC4 L78L12 makes 12 V from VIN for the LM358 of the analog output.

## Relays

- K1-K4 G5NB-1A-E-DC24, driven from VIN by BC817 transistors (Q1-Q4, 1 k base resistor), S1M freewheeling diodes (D8-D11).
- Each relay has its own 2-pin connector (P2-P5) with the NO contact and COM, so every output is potential-free.

| Relay | Connector | GPIO | Use in the example config |
|---|---|---|---|
| K1 | P2 | IO20 | spare |
| K2 | P3 | IO19 | Heating Zone1 |
| K3 | P4 | IO8 | Heating Zone2 |
| K4 | P5 | IO18 | DHW Circulation |

## OpenTherm

- P6: the two-wire OpenTherm bus to the boiler. A 1N4148 bridge (D1-D4) makes it polarity-independent.
- Transmit (GPIO6): the thermostat side sends by voltage modulation. IC2 PC817 switches T1 BC857B, which loads the bus through R2/R3 and pulls the bus voltage down to the low level.
- Receive (GPIO7): the boiler answers by current modulation. IC3 PC817 detects the change in the bus current; the zener diodes D5-D7 set the voltage levels and the threshold. R5 1.5 k pull-down on the ESP side.
- J5: test point for the two OpenTherm signals.

## Analog output (0-10 V)

- GPIO17 PWM (1220 Hz) → R9/C3 RC filter → IC5A LM358 non-inverting amplifier → P7.
- The LM358 runs from the 12 V of IC4. IC5B is unused, its input is tied to GND.

## Connectors, GPIO map (ESP32-S3-WROOM-1-N4)

| Connector | Pins |
|---|---|
| P1 VIN | 1 −, 2 + |
| P6 OpenTherm | 1-2 bus (polarity-independent) |
| P7 0-10 V out | 1 out, 2 GND |
| P8 1-Wire | 1 VCC, 2 data (GPIO5, 4.7 k pull-up), 3 GND |
| J1 EXT | 1 GND, 2 BOOT (IO0), 3 IO35, 4 IO39, 5 IO40, 6 IO41, 7 IO42, 8 RXD, 9 TXD, 10 VCC |
| J2 RST | EN |

| Function | GPIO |
|---|---|
| Relays OUT1-OUT4 | IO20, IO19, IO8, IO18 |
| OpenTherm transmit / receive | IO6 / IO7 |
| PWM (0-10 V) | IO17 |
| 1-Wire | IO5 |
| LED (LD1) | IO16 |

## Firmware

ESPHome (esp-idf): [`esphome/heat-control.yaml`](esphome/heat-control.yaml). Copy `esphome/secrets.example.yaml` to `secrets.yaml` and fill it in. OpenTherm uses the [olegtarasov/esphome-opentherm](https://github.com/olegtarasov/esphome-opentherm) external component.

How the example config works:

- **Thermostat:** a `pid` climate entity ("Heating") controls the boiler's central heating flow setpoint over OpenTherm (30-35 °C). Its input is the median of two room temperatures (`sensor.zone1_temp`, `sensor.zone2_temp`) imported from Home Assistant.
- **Zones:** when a room is below the target temperature in heat mode, its zone relay turns on. When the PID controller goes idle, both zones turn off.
- **Hot water:** the DHW setpoint (35-55 °C) and DHW enable are adjustable from Home Assistant. The circulation pump relay turns itself off after 5 minutes.
- **Boiler data:** flame on, CH/DHW active, modulation level, flow and return temperature, fault and diagnostic flags.
- **0-10 V output:** a `fan` entity ("Fan Speed"), here the speed of the ventilation unit.
- **BLE sensors:** three Xiaomi thermometers with BTHome firmware through the ESP's Bluetooth; replace the MAC addresses with your own.

The PID parameters (`kp`, `ki`, deadband) are tuned for one particular house and boiler; start from them and adjust.

### Flashing

The first upload goes over a serial cable, after that ESPHome updates over Wi-Fi (OTA). I use a CP2102 USB-UART module (3.3 V logic):

- Power the board from its own supply and leave the adapter's 3.3 V / 5 V pin unconnected: the CP2102's 3.3 V output gives only about 100 mA, too little for the ESP32-S3, and it would work against the board's own 3.3 V.
- Connect only three wires to J1 EXT: adapter TX → RXD, adapter RX → TXD, GND → GND (J1 EXT: 1 GND, 8 RXD, 9 TXD).
- Download mode: short J1 EXT pins 1 (GND) and 2 (BOOT), then short J2 RST briefly (or switch the power on with BOOT shorted).
- Upload with `esphome run heat-control.yaml --device /dev/ttyUSB0`, then remove the BOOT short and reset the board (J2 RST).

## Bill of materials

[`docs/bom.csv`](docs/bom.csv): designator, quantity, value, package and a note on the role of every part (GitHub shows it as a table).

## Manufacturing

Gerber and drill files are in [`production/heat-control-gerber.zip`](production/heat-control-gerber.zip).

## License

- Hardware (`docs/`, `production/`): [CERN-OHL-P-2.0](LICENSES/CERN-OHL-P-2.0.txt)
- Firmware (`esphome/`): [MIT](LICENSES/MIT.txt)
