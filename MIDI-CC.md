The L-20 Control uses MIDI CC (Control Change) for almost every control in the app. The app requests a control change and the L-20 responds with a control change with the updated value if it was successful.

For channel strip controls, the MIDI Channel (CH) is the number of the strip. For strip 17/18 and 19/20, the MIDI CH is the number of the strip minus 16, and the CC number is raised by one.

Most controls for the master fader are combined into one MIDI CC, with different CH for each control.


## Map
The table below shows known MIDI CC and CH combinations. Value shows the channel mapping if applicable.

CC | Description | CH | Value | Min | Max
-- | -- | -- | -- | -- | --
4 | Strip 17-20 USB Mode | 1=17-18; 3=19-20 | 0=line;1=usb | | 
8 | Strip 1-16 Record | Strip | 0=off;1=play;2=record |   |  
9 | Strip 17-20 Record | 1=17-18;3=19-20 | 0=off;1=play;2=record |   |  
10 | Strip 1-16 Phase | 0=normal;1=inverted |   | 
11 | Strip 17-20 Phase | 0=normal;1=inverted |   |
12 | Strip 1-16 Pan | Strip | 0=L;50=C;100;R | 0 | 100
13 | Strip 17-20 Pan | 1=17-18;3=19-20 | 0=L;50=C;100=R | 0 | 100
14 | Strip 1-16 EQ Off | Strip | 0=On;1=EQ Off | 0 | 1
20 | Strip 1-16 EQ High   gain | Strip | 0=-15dB;60=+15dB | 0 | 60
24 | Strip 1-16 EQ Mid   freq | Strip | 0=100Hz;96=8000Hz | 0 | 96
26 | Strip 1-16 EQ Mid   Gain | Strip | 0=-15dB;60=+15dB | 0 | 60
44 | Strip 1-16 EQ Low   gain | Strip | 0=-15dB;60=+15dB | 0 | 60
46 | Strip 1-16 EQ Low-cut | Strip | 0=off;56=600Hz | 0 | 56
48 | Strip 1-16 Mute | Strip | 1=mute;0=on | 0 | 1
49 | Strip 17-20 Mute | 1=17-18;3=19-20 | 1=mute;0=on | 0 | 1
50 | Strip 1-16 Solo | Strip | 1=solo;0=normal | 0 | 1
51 | Strip 17-20 Solo | 1=17-18;3=19-20 | 1=solo;0=normal | 0 | 1
52 | Strip 1-16 EFX1 Level | Strip | 0=-inf;60=+10dB | 0 | 60
53 | Strip 17-20 EFX1   Level | 1=17-18;3=19-20 | 0=-inf;60=+10dB | 0 | 60
54 | Strip 1-16 EFX2 Level |   | 0=-inf;60=+10dB | 0 | 60
55 | Strip 17-20 EFX2   Level |   | 0=-inf;60=+10dB | 0 | 60
60 | Master Strip 1-16   Level |   | 0=-inf; 120=+10dB | 0 | 120
61 | Master Strip 17-20   Level |   | 0=-inf; 120=+10dB | 0 | 120
62 | A Strip 1-16 Level |   | 0=-inf; 120=+10dB | 0 | 120
63 | A Strip 17-20 Level |   | 0=-inf; 120=+10dB | 0 | 120
64 | B Strip 1-16 Level |   | 0=-inf; 120=+10dB | 0 | 120
65 | B Strip 17-20 Level |   | 0=-inf; 120=+10dB | 0 | 120
66 | C Strip 1-16 Level |   | 0=-inf; 120=+10dB | 0 | 120
67 | C Strip 17-20 Level |   | 0=-inf; 120=+10dB | 0 | 120
68 | D Strip 1-16 Level |   | 0=-inf; 120=+10dB | 0 | 120
69 | D Strip 17-20 Level |   | 0=-inf; 120=+10dB | 0 | 120
70 | E Strip 1-16 Level |   | 0=-inf; 120=+10dB | 0 | 120
71 | E Strip 17-20 Level |   | 0=-inf; 120=+10dB | 0 | 120
72 | F Strip 1-16 Level |   | 0=-inf; 120=+10dB | 0 | 120
73 | F Strip 17-20 Level |   | 0=-inf; 120=+10dB | 0 | 120
78 | EFX 1 Type | 1 | efx1 types | 0 | 9
78 | EFX 2 Type | 2 | efx2 types | 0 | 9
78 | EFX Parameter 1 | 5+6=efx1; 7+8=efx2 | uint16 (odd=MSB lshift 7; even=LSB) | |
78 | EFX Parameter 2 | 13+14=efx1; 15+16=efx2 | uint16 (odd=MSB lshift 7; even=LSB) | |
80 | EFX Return mute | 5=1;6;=2 |   | 0 | 1
80 | EFX Return solo | 9=1;10=2 |   | 0 | 1
80 | EFX Return strips   Master | 13=Master | 0=-inf; 120=+10dB |   |  
81 | EFX Return Strips A-D | A 1-4; B5-8; C9-12;   D13-16; | 0=-inf; 120=+10dB |   |  
82 | EFX Return Strips E-F | E1-4;F5-9 |   |   |  
83 | Monitor A-F Level | CH1=A;CH6=F | 0=-inf; 118=+15dB | 0 | 118
84 | Master Level | 11 | 0=-inf; 120=+10dB | 0 | 120
84 | Master Mute | 10 | 1=mute;0=on | 0 | 1
84 | Master Record | 9 | 0=off;1=play;2=record | 0 | 2
85 | Master G-EQ On | 16 | 0=off; 1=on; | 0 | 1
85 | Master G-EQ | 1-15 | 0=-15db;60=+15dB  | 0 | 60
86 | Preset | 11 | 0=P1 |   |  
87 | Fader mode | 6 | 0=Master; 1=A;6=F |   |  
87 | Recorder Playback | 9 | 0=off;1=play;2=pause;3=armed;4=recpause;5=recording | 0 | 3
88 | BPM | 3+4 | unpack unknown | |
88 | Recorder Timestamp | 10=h;11=min;12=sec;13-16=remaining |   |   |  
89 | Recorder Status | 10 | 9=nochannel |   |  
89 | Recorder Format | 2 | 0=16bit; 1=24bit | |

## Master EQ

The master EQ CC (85) consists of 15 band faders and one ON/OFF toggle.
The EQ bands follow a fixed set of numbers multiplied by increasing powers of 10: 25, 40, 63, 100, 160

| Channel | Frequency | 
| ------- | --------- |
1 | 25 Hz
2 | 40 Hz
3 | 63 Hz
4 | 100 Hz
5 | 160 Hz
6 | 250 Hz
7 | 400 Hz
8 | 630 Hz
9 | 1 kHz
10 | 1.6 kHz
11 | 2.5 kHz
12 | 4 kHz
13 | 6.3 kHz
14 | 10 kHz
15 | 16 kHz
16 | ON/OFF

## Effects

### Parameters
EFX Parameters are Unsigned 16-bit integers calculated using two Midi CC values.
Value 1 (even channel) is the MSB. This value is bit-shifted 7 bits to the left.
Value 2 (odd channel) is the LSB. Only the right 7 bits are used.
Parameters values have a 1:1 ratio.

### EFX 1 Types
| Number | Name | Parameter 1 | Parameter 2 |
| ------ | ---- | ----------- | ----------- |
0 | Hall 1 | Tone (0-100) | Decay (0-100)
1 | Hall 2 | Tone (0-100) | Decay (0-100)
2 | Room 1 | Tone (0-100) | Decay (0-100)
3 | Plate | Tone (0-100) | Decay (0-100)
4 | Church | Tone (0-100) | Decay (0-100)
5 | Drumamb | Tone (0-100) | Decay (0-100)
6 | Gaterev | Tone (0-100) | Decay (0-100)
7 | Vocal 1 | Time (0-500 ms) | Decay (0-100)
8 | Vocal 2 | Time (0-500 ms) | Decay (0-100)
9 | Vocal 3 | Time (0-500 ms) | Decay (0-100)

### EFX 2 Types
| Number | Name | Parameter 1 | Parameter 2 |
| ------ | ---- | ----------- | ----------- |
0 | Hall 3 | Tone (0-100) | Decay (0-34)
1 | Room 2 | Tone (0-100) | Decay (0-29)
2 | Spring | Tone (0-100) | Decay (0-29)
3 | Delay | Time (0-1000 ms) | Feedback (0-100)
4 | Analog | Time (0-1000 ms) | Feedback (0-100)
5 | P-P Dly | Time (0-1000 ms) | Feedback (0-100)
6 | Vocal 4 | Time (0-330 ms) | Decay (0-29)
7 | Chorus 1 | Tone (0-100) | Rate (0-49)
8 | Chorus 2 | Tone (0-100) | Rate (0-24)
9 | Cho+Dly | Time (0-800 ms) | Rate (0-49)