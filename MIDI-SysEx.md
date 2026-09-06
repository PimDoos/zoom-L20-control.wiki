System Exclusive (SysEx) messages are used for a few larger operations on the L-20. These messages start with the SysEX Start byte `F0` and end with the SysEx Stop byte `F7`. 
SysEx `7E` messages are universal SysEx defined by the [MIDI standard](https://midi.org/midi-1-0-universal-system-exclusive-messages). 
SysEx `52` messages are Zoom Corporation specific messages.

These messages are known:

## Identity

| Hex | Message | Description |
| --- | ------- | ----------- |
| `F0 7E 00 06 01 F7` | MIDI Identity Request | |
| `F0 7E 00 06 02 ...` | MIDI Identity Reply | |


| Byte | Description |
| ---- | ----------- |
| `F0 7E` | Universal SysEx |
| `00` | Device ID |
| `06 02` | MIDI Identity Reply |
| `52` | Manufacturer ID (Zoom Corp) |
| `72 00` | Device family code |
| `03 00` | Device family number code |
| `31 2e 31 33` | Software version (ASCII): `1.13` |
| `F7` | SysEx End |


## Channel Peaks

Channel Peaks show the current input volume of a channel.

| Hex | Message | Description |
| --- | ------- | ----------- |
| `F0 52 00 00 50 80 F7` | Start peaks | |
| `F0 52 00 00 31 04 ...` | Peaks status | |

| Byte | Description |
| ---- | ----------- |
| `F0 52` | SysEx Zoom Corporation |
| `00 00 31 04 00` | Peaks status |
| `00 14 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` | Pre-fader levels strip 1-20 |
| `00 00 00 00` | Pre-fader levels FX Return 1+2 (stereo)
| `00 14 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` | Post-fader levels strip 1-20 |
| `02 02` | Master level (stereo) |
| `00 00 00 00` | Post-fader levels FX Return 1+2 (stereo)

Levels are constructed with a bitmask:

| Mask | Value |
| ---- | ----- |
| `0F` | Level meter segment 0-12 |
| `10` | Signal |
| `20` | Clipping |

## Patch

A patch response contains the complete state of the mixer, used to initialize the app after connecting.

| Hex | Message | Description |
| --- | ------- | ----------- |
| `F0 52 00 00 2B 80 F7` | Patch request | |
| `F0 52 00 00 2A ...` | Patch response | |

| Byte | Description |
| ---- | ----------- |
| `F0 52` | SysEx Zoom Corporation |
| `00 00 2A` | Patch response |
| `08 05 01 01` | |
| `43 48 30 31 00 00 00 00 00` | Channel 1 name | 
| `43 48 30 32 00 00 00 00 00` | Channel 2 name |
| `43 48 30 33 00 00 00 00 00` | Channel 3 name |
| `43 48 30 34 00 00 00 00 00` | Channel 4 name |
| `43 48 30 35 00 00 00 00 00` | Channel 5 name |
| `43 48 30 36 00 00 00 00 00` | Channel 6 name |
| `43 48 30 37 00 00 00 00 00` | Channel 7 name |
| `43 48 30 38 00 00 00 00 00` | Channel 8 name |
| `43 48 30 39 00 00 00 00 00` | Channel 9 name |
| `43 48 30 3A 00 00 00 00 00` | Channel 10 name |
| `43 48 30 3B 00 00 00 00 00` | Channel 11 name |
| `43 48 30 3C 00 00 00 00 00` | Channel 12 name |
| `43 48 30 3D 00 00 00 00 00` | Channel 13 name |
| `43 48 30 3E 00 00 00 00 00` | Channel 14 name |
| `43 48 30 3F 00 00 00 00 00` | Channel 15 name |
| `43 48 30 40 00 00 00 00 00` | Channel 16 name |
| `43 48 30 41 00 00 00 00 00` | Channel 17/18 name |
| `43 48 30 43 00 00 00 00 00` | Channel 19/20 name |
| `05 05 03 03 03 02 02 07 01 01 00 01 01 00 04 00 05 05` | Channel color (see: channel colors) |
| `00 01 01 01 00 01 00 01 00 00 00 01 01 00 01 00 00 01` | Channel record |
| `01 00 00 00 01 00 01 00 00 01 01 00 00 01 00 01 00 00` | Channel mute |
| `00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` | Channel solo |
| `00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` | Channel phase |
| `32 32 00 64 32 32 32 32 32 32 32 32 32 32 32 32 32 32` | Channel pan |
| `00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00` | Channel EQ Off |
| `1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e` | Channel EQ High gain |
| `30 30 30 30 30 30 30 30 3b 30 30 30 30 30 30 30 30 30` | Channel EQ Mid frequency |
| `1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e` | Channel EQ Mid Gain |
| `1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e` | Channel EQ Low Gain |
| `00 00 00 00 00 06 00 00 00 00 00 11 00 00 00 00 00 00` | Channel EQ Low Cut |
| `00 11 00 00 00 00 00 00 11 00 00 00 00 00 00 00 00 00` | Channel EFX 1 Send |
| `11 00 00 00 00 00 00 00 11 00 00 00 00 00 00 00 00 00` | Channel EFX 2 Send |
| `00 47 3f 3f 3f 3f 3f 3f 3f 3f 00 2d 3f 3f 3f 00 33 3f` | Fader Level Master |
| `51 26 3f 3f 3f 34 3f 3f 3f 3f 00 3f 3f 00 3f 00 3f 47` | Fader Level A |
| `51 26 3f 3f 3f 34 3f 3f 3f 3f 00 3f 3f 00 3f 00 3f 47` | Fader Level B |
| `51 26 3f 3f 3f 34 3f 3f 3f 3f 00 3f 3f 00 3f 00 3f 47` | Fader Level C |
| `51 26 3f 3f 3f 34 3f 3f 3f 3f 00 3f 3f 00 3f 00 3f 47` | Fader Level D |
| `51 26 3f 3f 3f 34 3f 3f 3f 3f 00 3f 3f 00 3f 00 3f 47` | Fader Level E |
| `51 26 3f 3f 3f 34 3f 3f 3f 3f 00 3f 3f 00 3f 00 3f 47` | Fader Level F |
| `09 03 01 7e 05 2b 00 32 00 36 00 00 00 00` | EFX1/2 Settings (Type, Parameter1, Parameter 2,  |
| `52 52 52 52 52 52 52 52 52 52 52 52 52 52` | EFX1/2 Returns (Master, A-F) | 
| `00` | Master Record |
| `00` | Master Mute |
| `4e 3b 38 31 29 53 52` | Output level (Master, A-F)|
| `00` | Master EQ ON|
| `1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e 1e` | G-EQ |
| `01 00 00 00 00 00 00 00 00 00 00 00 00 00 01 00 03 5d 00 00 08 03` | |
| `00 00 00 00` | Recorder position (day, hour, minute, second) |
| `00 3a 01 26` | Recorder time remaining (day, hour, minute, second) |
| `01 01 01 00 00 00` | |
| `32 35 30 37 32 39 5f 32 30 35 37 32 37 00` | Recorder file name |
| `00 01` | |
| `01` | Folder number |
| `8f` | |
| `F7` | SysEx End |






## Channel patch

SysEx commands used to change the state of a channel

### Channel color changed
| Byte | Description |
| ---- | ----------- |
| `F0 52` | SysEx Zoom Corporation |
| `00 00 31 03` | Change channel color |
| `01` | Channel 1 |
| `01` | Color red |
| `F7` | SysEx end |

Colors:
| Number | Color |
| ------ | ----- |
| 0 | Black |
| 1 | Red |
| 2 | Orange | 
| 3 | Yellow |
| 4 | Green | 
| 5 | Cyan | 
| 6 | Blue |
| 7 | Purple |

### Channel name changed
| Byte | Description |
| ---- | ----------- |
| `F0 52` | SysEx Zoom Corporation |
| `00 00 31 02` | Change channel name |
| `09` | Length |
| `00` | Delimiter |
| `43 48 30 31 00 00 00 00 00` | Channel name (padded with `00`) |
| `F7` | SysEx end |


### Recorder filename changed
| Byte | Description |
| ---- | ----------- |
| `F0 52` | SysEx Zoom Corporation |
| `00 00 31 00` | Change recorder filename |
| `0E` | Length |
| `00` | Delimiter |
| `32 36 30 33 30 39 5F 31 37 32 36 32 33 0` |
| `BF F7` | End SysEx |






