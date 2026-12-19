# Larus LRSX log file format specification V2.0

The design of a log file format needs to meet the following requirements:

  * Simplicity
  * Scalability
  * Support for different data types and data blocks
  * Safety against data transmission errors

A LRSX log file contains blocks of data with different length.  
The first 32bit object of such a block is the block identifier:

  * **Identifier** 8 bits (LSB) 
  * **Length** of the record including the identifier itself in 32bit units
  * **16bit CRC** checksum of the complete record including ID and length
    Since V2.0 the CRC is computed as a CRC32, exor-folded into 16bits.
  * If ID == length == 255 the following block has an extended length  
    described by a 32bit length filed and a extended 32bt identifier.

The data content itself can be any piece of information in 32bit chunks including
unsigned or signed 32bit objects, 32bit float objects and longer structures like 
64bit double precision numbers.

In the tables below **Length** is the number of 32bit data words without the record header.

# Timestamps (since V2.0)

The measurement records of V2.0 carry a timestamp as their last word:

  * **int32, UTC milliseconds since Sunday 00:00 UTC**, 0 .. 604 799 999.
    The value wraps to 0 at the week boundary.
  * The sensor clock is set with every GNSS navigation solution (UBX NAV-PVT)
    that has a valid date and time: epoch time + 8 ms estimated transfer delay.
    In between it runs freely.
  * IMU data, pressure data, external magnetometer data and flight events use this clock.
  * Older V2.0 firmware used milliseconds since the start of the month instead.
    These values exceed the int32 range from day 24, 20:31 UTC on.

# Presently the Larus Log Files use the following **IDs**:


| **ID**|**Length**|**Description**                                                  |
|-------|----------|-----------------------------------------------------------------|
| 1  | 1 |      **LRSX file format** version, presently 2
| 10    |   20 (32+16+32 bytes)|   **System Info** Firmware GIT tag (string), Hardware ID, Firmware SHA256|
| 11| variable | **EEPROM-Emulation file** with all configration data
| 12 | variable | EEPROM-Emulation file single record
| 13 | 1 |     Runtime **event** marker                                              | 
| 14 | 1 |      Sensor **status** word                                               |
| 15 | 1 or 2 |  **Flight event**  (mag calibration done, air density calculated ...), V2.0: + timestamp |

<u> Periodic Larus Sensor data, V1 format: </u>


| **ID**|**Length**|**Description**                                  |
|-------|----------|-------------------------------------------------|
| 20 | 13 |     **Basic sensor data** (100 Hz): acceleration, gyro, induction, pressures, temperature, voltage |
| 21 | 3 |       **External magnetometer** data: induction |

<u> Periodic Larus Sensor data, V2.0 format: </u>


| **ID**|**Length**|**Description**                                  |
|-------|----------|-------------------------------------------------|
| 21 | 4 |       **External magnetometer** data (when received): induction / uT (3 float), timestamp |
| 22 | 3 |       **Pressure data** (50 Hz): dynamic pressure / Pa, static pressure / Pa (float), timestamp |
| 23 | 10 |      **IMU data** (100 Hz): acceleration, rotation rate, induction (3 float each), timestamp |
| 24 | 2 |       **Supplementary data** (100 Hz): sensor temperature / degC, supply voltage / V (float) |

<u> GNSS data recorded when updated (presently 10Hz or 13.33.. Hz): </u>


| **ID**|**Length**|**Description**                                  |
|-------|----------|-------------------------------------------------|
|30 | 14 |     **GNSS data** position, velocity, time, sat number etc, also without fix |
31  | 18|     **D-GNSS data**, adding relative position and relative heading |
32  | 6 |     **D-GNSS accuracy**, precedes every D-GNSS data record |
33  | 3 |     **GNSS accuracy** as used by the AHRS, precedes every GNSS and D-GNSS data record |

Record order of one GNSS epoch: `33 GNSS accuracy`, (`32 D-GNSS accuracy`), `30 GNSS data` or `31 D-GNSS data`.
The sensor applies the accuracy before the position and velocity of the same epoch,
a replay shall do the same.

> **Record layout of ID 30 (GNSS data) and ID 31 (D-GNSS data)**
>
> | **Word**|**Type**|**Content**                                    |
> |---------|--------|-----------------------------------------------|
> | 0..1  | double | latitude / degrees |
> | 2..3  | double | longitude / degrees |
> | 4     | float  | altitude above mean sea level / m |
> | 5..7  | float  | velocity north, east, down / m/s |
> | 8     | float  | speed accuracy / m/s |
> | 9     | 4 x uint8 | year (two digits), month, day, hour (UTC) |
> | 10    | 4 x uint8 | minute, second, number of satellites, fix type: bit 0 fix, bit 1 D-GNSS heading |
> | 11    | int32  | nanoseconds, offset to the time above (signed) |
> | 12    | int16, uint16 | geoid separation / 0.1 m, pDOP / 0.01 |
> | 13    | -      | ID 30: padding |
> | 13..15| float  | ID 31: relative position of the second antenna north, east, down / m |
> | 16    | float  | ID 31: D-GNSS heading / rad |
> | 17    | -      | ID 31: padding |

> **Record layout of ID 32 (D-GNSS accuracy)**, 1 sigma as reported by the receiver
>
> | **Word**|**Type**|**Content**                                    |
> |---------|--------|-----------------------------------------------|
> | 0     | float  | baseline length / m |
> | 1..3  | float  | baseline accuracy north, east, down / m |
> | 4     | float  | baseline length accuracy / m |
> | 5     | float  | D-GNSS heading accuracy / rad |

> **Record layout of ID 33 (GNSS accuracy)**, 1 sigma, 0 = not reported
>
> | **Word**|**Type**|**Content**                                    |
> |---------|--------|-----------------------------------------------|
> | 0     | float  | horizontal position accuracy / m |
> | 1     | float  | vertical position accuracy / m |
> | 2     | float  | D-GNSS heading accuracy / rad, 0 without D-GNSS heading |

<u> Microphone data recorded with 4 Hz (sensors with a microphone only): </u>


| **ID**|**Length**|**Description**                                  |
|-------|----------|-------------------------------------------------|
| 35 | 27 |      **Microphone data**: IGC ENL, noise levels and third-octave spectrum |

> **Record layout of ID 35 (Microphone data)**
>
> Levels are 250 ms RMS values in dBFS,
> 0 dBFS = sine with full-scale peak (ICS-43434: 94 dB SPL = -26 dBFS).
> The record time is given by its position between the 100 Hz records.
>
> | **Word**|**Type**|**Content**                                    |
> |---------|--------|-----------------------------------------------|
> | 0     | uint32 | record counter, +1 per record since power-on (shows gaps) |
> | 1     | uint32 | ENL 0..999 (IGC), 1 s window, 10 = no noise, 0 = unserviceable |
> | 2     | uint32 | status: bit 0 no signal (constant samples: microphone missing or faulty), bits 16..31 number of 16 ms sample blocks lost (not processed in time) since power-on, saturating at 65535 |
> | 3     | float  | level after the ENL band-pass, see firmware documentation |
> | 4     | float  | broadband level: RMS of the full band |
> | 5     | float  | peak sample level: largest absolute raw sample, 0 = full scale (clipping) |
> | 6..26 | float  | third-octave bands, centers 1000 Hz * 2^(k/3), k = -16..4 (nominal 25, 31.5, 40 ... 2000, 2500 Hz) |

<u> Reserved for future crash dump or debugging files: </u>


| **ID**|**Length**|**Description**                                  |
|-------|----------|-------------------------------------------------|
| 40 | 16      | **Processor Registers** for crash dump |
| 41 | 4kbytes | **RTOS trace data** (extended record)|
| 42 | var     | **System state vector** variables |
| 43 | var     | **FLASH content** (dump) (extended record) |

