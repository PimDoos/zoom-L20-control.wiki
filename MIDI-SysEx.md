System Exclusive (SysEx) messages are used for a few larger operations on the L-20. These messages start with the SysEX Start byte `F0` and end with the SysEx Stop byte `F7`. 
SysEx `7E` messages are universal SysEx defined by the [MIDI standard](https://midi.org/midi-1-0-universal-system-exclusive-messages). 
SysEx `52` messages are Zoom Corporation specific messages.

These messages are known:

| Hex | Message | Description |
| --- | ------- | ----------- |
| `F0 7E 00 06 01 F7` | MIDI Identity Request | |
| `F0 7E 00 06 02 ...` | MIDI Identity Reply | |


## MIDI Identity Reply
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


