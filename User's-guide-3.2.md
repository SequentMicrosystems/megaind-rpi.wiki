## General Description

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/739c5bdc-37e6-48e2-a834-c3adfe916b27)

The second generation of our [Industrial Automation Card](https://sequentmicrosystems.com/products/industrial-raspberry-pi) brings to the Raspberry Pi platform all the building blocks required for Industrial Automation projects. Stackable to 8 levels, the card works with all Raspberry Pi versions, from Zero to 5.

Two of the Raspberry Pi’s GPIO pins are used for I2C communication. Another pin is allocated for the
interrupt handler, leaving 23 GPIO pins available for the user.

Read four sensors with optically isolated, 12 bit 4-20mA inputs, and control four actuators using 4-20mA
outputs. Read four sensors with 12-bit 0-10V or -10V to +10V inputs, and control four actuators with 13
bit 0-10V outputs. Drive four heavy-duty 24VDC/4A loads with MOSFET outputs. Read four optically
isolated digital inputs. Program four LEDs to display the state of any digital or analog input or output.
Keep time indefinitely even during a power failure using the Real-Time Clock with battery backup.
Activate the hardware watchdog to monitor and power cycle the industrial Raspberry Pi in case of
software lockup.

TVS diodes on all inputs protect the card for external ESD. Onboard resettable fuse protects it from
accidental shorts.

RS485 and 1-Wire ports for communication


## Features

- Four Optically Isolated Digital Inputs with status LEDs
- Four 0 - 10V or ±10V Analog Inputs
- Four Optically Isolated 4-20mA Inputs
- Four Optically Isolated Open Drain Outputs, 24V/4A peak
- Four 0-10V Analog Outputs
- Four 4-20mA Analog Outputs
- Four General Purpose LEDs
- General Purpose push-button
- TVS Protection on all Inputs
- RS485 and 1-Wire Ports, MODBUS accessible without Raspberry Pi
- 24VDC Power Supply
- On Board Hardware Watchdog
- On Board Resettable Fuse
- Real Time Clock With Battery Backup
- Pluggable Connectors 26-16 AWG wires
- Eight Level Stackable
- All mounting hardware included: brass stand-offs, screws and nuts
- Open source hardware and schematics
- Command Line
- Python Library
- Node-Red nodes
- MODBUS interface

All inputs and outputs use pluggable connectors which permit easy wiring access when multiple cards
are stacked. Up to eight Industrial Automation Cards can be stacked on top of one Raspberry Pi. The
cards share a serial I2C bus using only two of the Raspberry Pi's GPIO pins to manage all eight cards. This feature leaves the remaining 24 GPIOs available for the user.

The four general purpose LED's can be associated with the analog inputs or other controlled processes.


## What's in Your Kit

1. Industrial Automation Card for Raspberry Pi

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/40b69e1e-44f6-46af-b666-dc387c5e8ce3)

2. Mounting hardware
    - Four M2.5x18mm male-female brass standoffs
    - Four M2.5x5mm brass screws
    - Four M2.5 brass nuts

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/2df4f4aa-f8da-4f8f-ba5e-a7248c6dbe80)

3. Two jumpers

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/5e5a79a0-9b7b-4f56-afdc-e30cbf0b6205)

> You do not need the jumpers when using only one Industrial Automation Card. See [Stack Level](#stack-level) section if you plan to use multiple Industrial Automation Card.

4. All the required female mating connectors

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/dbe22a76-0f24-4c5f-85ed-6081ef4de845)

## Quick Start-up Guide

> For full documantation, go to [Software Setup](#software-setup)

1. Plug your Industrial Automation Card on top of your Raspberry Pi and power up the system.
2. Enable I2C communication on Raspberry Pi using raspi-config.
3. Install the software from github.com:
```bash
cd
git clone https://github.com/SequentMicrosystems/megaind-rpi.git
cd megaind-rpi
sudo make install
```

4. Run the software:
```bash
megaind
```
> The program will respond with a list of available commands.


## Board Layout

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/1612979d-e205-4a53-accd-f7f3d57d0547)

Four General Purpose LEDs can be controlled in software. The LEDs can be activated to show the status
of any input, output or external process.


## Stack Level

The left right positions of the switch SW1 are used to select the stack level of the card:

| | ![stack_level0](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/a5b46de1-3406-42ad-970a-71fb549f056a) | ![stack_level1](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/fa22ecaa-2fb6-4a6d-ad32-fd3c8b6d0253) | ![stack_level2](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/66fb28d9-cd26-4c0f-802d-9e26bc0a0f69) | ![stack_level3](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/489d24e5-fdc4-401b-922b-10f9081602ba) | ![stack_level4](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/4c4c1556-36ac-4e5a-be01-69bce14fbc5c) | ![stack_level5](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/6142e83b-ee67-4643-bc66-1c58df839609) | ![stack_level6](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/ba0d8fc6-2fbe-45e5-b2d0-01886863d0a1) | ![stack_level7](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/72aee1ff-1c3f-4166-bdf2-23af8569f498) |
|:---------------:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **Stack Level** | 0  | 1  | 2  | 3  | 4  | 5  | 6  | 7  |
| **I2C Address** |0x50|0x51|0x52|0x53|0x54|0x55|0x56|0x57|





## RS-485/modbus Communication

The Industrial Automation Card contains a standard RS485 transceiver which can be accessed both by
the local processor and by Raspberry Pi. The desired configuration is set from two bypass jumpers on
configuration connector J3.

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/5c186f14-f116-461e-8eb0-98810c9a6f95)

If switches are ON, Raspberry Pi can communicate with any device with an RS485 interface. In this
configuration the card is a passive bridge which implements only the hardware levels required by the
RS485 protocol. To use this configuration, you need to tell the local processor to release control of the
RS485 bus:

```bash
megaind 0 rs4845wr 0 0 0 0 0
```

If switches are OFF, the card operates as MODBUS slave and implements the MODBUS RTU protocol.
Any MODBUS master can access all the card's inputs, and set all the outputs using standard MODBUS
commands. A detailed list of commands implemented can be found on GitHub:

https://github.com/SequentMicrosystems/megaind-rpi/blob/master/Modbus.md

In both configurations the local processor needs to be programmed to release (switches ON) or control
(switches OFF) the RS485 signals. See the command line online help for further information.

## RS485 Terminator

The rightmost position of the configuration switch SW2 is used to enable the RS485 terminator. Set it
ON if the Industrial Automation HAT is the last one on the RS485 chain.

## 1-Wire Port

The 1-Wire port is controlled by the local processor. It can be used to read temperatures using the
DS18B20 temperature sensor.


## Raspberry Pi Header

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/8833f18e-df0c-4b60-b90e-22839ee4e7e9)


## Power Requirements

The Industrial Automation Card requires an external 24VDC regulated power supply. Power is supplied
to the board through a 2 pin pluggable connector located in the upper right corner of the board. The
power led is controlled by the processor and is flashing to indicate normal operation.

A local 5V regulator supplies up to 3A power to Raspberry Pi, and a 3.3V regulator powers the digital
circuits. An isolated 5V to 5V DC-DC converter is used to power the optically isolated open drain outputs.

Two more 5V to 12V converters are used to generate the +/-12V required to read the -10V to +12V
inputs.

If multiple Industrial Automation Card are stacked on top of each other, we recommend using a single
24VDC power supply to power all the cards. The user must split the cable and run the wires to each
card.

**POWER CONSUMPTION**:
- 50 mA @ +24V

## 0-10V Inputs

The Industrial Automation Card can measure four 0-10V or -10V to +10V signals using 12 bit A/D
converters embedded in the STM microcontroller. Thus, the 1 bit error in the first case is 2.4mV, while in
the second case is 4.9mV. One jumper per each channel permits switching the input range from 0-10V to
-10V-+10V.

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/f10e6015-dba4-4b1c-8462-06f540fd5348)

>> 0-10V INPUTS CONFIGURATION: JUMPERS OFF

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/605cd213-0e5e-4708-89f4-69086bbdad6f)

>> ±10V INPUTS CONFIGURATIONL JUMPERS ON


## 0-10V Outputs

The Industrial Automation Card has four 0-10V outputs. Each output can supply a current of up to 10mA.

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/6ae8f67d-97e8-40a9-a036-cf6d7926696b)


## 4-20mA Current Loops

The Industrial Automation Card has four 4-20mA optically isolated inputs and four 4-20mA outputs,
driven by open-drain MOSFETS.

Since 4-20mA current loops are optically isolated from the system ground, they can be used with
isolated on non-isolated, 2, 3 or 4 wire transmitters. In all cases you need to provide external power
supply (up to 24VDC).

Typical configuration of the input loops:

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/bb2f36f0-a7a1-49a2-b30b-46b68dd9571e)

>> 4-20mA INPUTS CONFIGURATION

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/3d90b463-332c-4ff4-8a05-fe63080dbea1)

>> Case 1: Two wire transmitter, shared ground.

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/c3f09a81-1176-4f95-9f60-f15adb252b07)

>> Case 2: Three wire transmitter, shared ground.

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/92c1e279-9a1f-4bec-8f04-dadb2112d705)

>> Case 3: Four wire transmitter, isolated ground.

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/f9b9c851-0941-4cf5-b5db-6a29477ece49)

>> 4-20mA OUTPUTS CONFIGURATION

The 4-20mA outputs are driven by Open Drain MOSFETS with a common ground. Connect your 4-20mA
receiver as shown in the following diagram:

**LEGEND**:
1. External 4-20mA Transmitter
2. Industrial Automation Card
3. External Power Supply
4. External 4-20mA Receiver


## Optically-isolated Inputs

The Industrial Automation Card has four optically isolated inputs which can measure signals between 5V
to 12V. Each channel has a 4.3K internal resistor in series with the input.

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/051eb9d7-80f5-4c97-b61e-d05594b70aee)

>> OPTICALLY ISOLATED INPUTS CONFIGURATION


## Open Drain Outputs

The Industrial Automation Card has four open drain outputs. Each output can drive maximum 24V and
2A continuous current, or 4A peak current for a limited time.

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/b718406d-451b-4270-8d7a-b48f3cf90f7d)

>> OPEN DRAIN OUTPUTS CONFIGURATION


## Hardware Watchdog

The Industrial Automation Card contains a built-in hardware watchdog which will guarantee that your
mission-critical project will continue running even if Raspberry Pi software hangs up. After power up the
watchdog is disabled, and becomes active after it receives the first reset.

The default timeout is 120 seconds. Once activated, if it does not receive a reset from Raspberry Pi
within 2 minutes, the watchdog cuts the power and restores it after 10 seconds.

Raspberry Pi needs to issue a reset command on the I2C port before the timer on the watchdog expires.
The timer period after power up and the active timer period can be set from the command line. The
number of resets is stored in flash and can be accessed or cleared from the command line. All the
watchdog commands are described by the online help function.


## Analog Inputs/Outputs Calibration

All the analog inputs and outputs are calibrated at the factory, but firmware commands permit the user
to re-calibrate the board, or to calibrate it to better precision. All inputs and outputs are calibrated in two points; select the two points as close to possible to the two ends of scale. To calibrate the inputs, the user must provide analog signals. (Example: to calibrate 4-20mA inputs, the user must provide a 4mA and 20mA current source). To calibrate the outputs, the user must issue a command to set the
output to a desired value, measure the result and issue the calibration command to store the value.

The values are stored in flash and the input curve is assumed to be linear. If a mistake is made during
calibration by typing the wrong command, a RESET command can be used to reset all the channels in the
corresponding group to factory values. After RESET calibration can be restarted.

The board can be calibrated without a source of analog signals, by calibrating first the outputs and then
routing the calibrated outputs to corresponding inputs. The following commands are available for
calibration:

Calibrate 0-10V Inputs:
```bash
megaind <id> uincal <channel> <value>
```
Reset Calibration of 0-10V Inputs:
```bash
megaind <id> uncalrst <channel>
```
Calibrate 4-20mA Inputs:
```bash
megaind <id> iincal <channel> <value>
```
Reset Calibration of 4-20mA Inputs:
```bash
megaind <id> iincalrst <channel>
```
Calibrate 0-10V Outputs:
```bash
megaind <id> uoutcal <channel> <value>
```
Reset Calibration of 0-10V Outputs:
```bash
megaind <id> uoutcalrst <channel>
```
Calibrate 4-20mA Outputs:
```bash
megaind <id> ioutcal <channel> <value>
```
```bash
Reset Calibration of 4-20mA Outputs:
```
```bash
megaind <id> ioutcalrst <channel>
```

## Hardware Specifications

**On Board Resettable Fuse**: 1A

**0-10V Inputs**:
- Input Impedance: 20KΩ
- Resolution: 12 bits
- Sample rate: 1KHz.

**0-10V Outputs**:
- Minimum Output Load: 1KΩ
- Resolution: 13 bits

**4-20mA Inputs**:
- Sample rate: 1KHz.
- Input impedance: 150Ω

**4-20mA Outputs**:
- Resistive load: Maximum 1 KΩ @ 24V external voltage
- Maximum external voltage: 24V

**Open Drain Outputs**:
- Drive capability: 24V/2A continuous, 4A peak
- PWM Frequency 4.8KHz


## Linearity Over Full Scale

Analog inputs are processed using 12 bit A/D converters internal to the on-board processor. The inputs
are sampled at 1KHz. All inputs and outputs are calibrated at test time at the end points and values are
stored in flash. After calibration we checked the linearity over full scale and obtained the following
results:

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/ea8b6d09-7cdc-40cf-a8a4-05b580b77bac)

Better calibration is possible using the calibration commands


## Mechanical Specifications

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/a817cfb9-702e-4a8d-a99f-20914012a571)


## Software Setup

1. Have your Raspberry Pi ready with the [latest OS](https://www.raspberrypi.com/software/).

2. Enable I2C communication:
```bash
sudo raspi-config
```

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/4b93204a-8db0-468b-a18e-b60b4f5c4a14)

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/affc465d-70b1-48da-9c72-4738f5d4d634)

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/e6b73bcf-a14a-4588-b693-0d00064c00dd)

3. Install the megaind software from github.com:

```bash
cd
git clone https://github.com/SequentMicrosystems/megaind-rpi.git
cd megaind-rpi
sudo make install
```

4. Run the software:
```bash
megaind
```
> The program will respond with a list of available commands.

- Run `megaind -h` for online help.

- After installing the software, you can update it to the latest version with the commands:
```bash
cd ~/megaind-rpi
git pull
sudo make install
```