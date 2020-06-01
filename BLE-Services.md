# SmartBreathalyzer

Device Name: SmartBreathalyzer
Device ID: 8LYi4DczXTxpsyP6/RwFvw==
RSSI: -73
TX Power: null
UUIDs:
* `0000fff0-0000-1000-8000-00805f9b34fb`
* `0000ffa0-0000-1000-8000-00805f9b34fb`

---
## Services

### Device Information - 0x180a

| Name | UUID | Properties | Read Value | Read Hex |
| ---- | ---- | ---------- | ---------- | -------- |
| System ID | 0x2a23 | READ | `< Q`     | `0x3c0e510000c1e2a8` |
| Model Number String | 0x2a24 | READ | `Model Number` | |
| Serial Number String | 0x2a25 | READ | `Serial Number` | `0x53657269616c204E756d62657200` |
| Firmware Revision String | 0x2a26 | READ | `201304010001 Img-A` | |
| Hardware Revision String | 0x2a27 | READ | `Revision B` | `0x5265766973696f6e204200` |
| Softweare Revision String | 0x2a28 | READ | `201304010002` | `0x32303133303430313030303200` |
| Manufacturer Name String | 0x2a29 | READ | `BACtrack` | `0x424143747261636b00` |
| IEEE 11073 Cert Data | 0x2a2a | READ | | `0xfe006578706572696d656e74616c` |
| PNP ID | 0x2a50 | READ | ?? | `0x010D0000001001` |

### Generic Access - 0x1800
| Name | UUID | Properties | Read Value | Read Hex |
| ---- | ---- | ---------- | ---------- | -------- |
| Device Name | 0x2a00 | READ,WRITE,WNP | `Smart Breathalyzer` | |
| Appearance | 0x2a01 | READ | `UNKNOWN` | |
| Peripheral Privacy Flag | 0x2a02 | READ,WRITE |  | `0x00` |
| Reconnection Address | 0x2a03 | READ,WRITE || `0x000000000000` |
| Preferred Connection Param | 0x2a04 | READ | `P` | `0x5000A0000000e803` |

### Generic Attribute - 0x1801
| Name | UUID | Properties | Read Value | Read Hex |
| ---- | ---- | ---------- | ---------- | -------- |
| Service Changed | 0x2a05 | INDICATE |  | |

### Custom Service - 0xfff0
| Name | UUID | Properties | Read Value | Note |
| ---- | ---- | ---------- | ---------- | ---- |
| Characteristic 1 | 0xfff1 | READ,WRITE | 0x00 | |
| Characteristic 2 | 0xfff2 | READ | 0x00 | |
| Breathalyzer Power | 0xfff3 | WRITE | | |
| Characteristic 4 | 0xfff4 | NOTIFY,READ | 0x00 | |
| LED 1 Intensity | 0xfff6 | READ,WRITE | 0x00 | Front LED near mouth piece - 0-255 percentage |
| LED 2 Intensity | 0xfff7 | READ,WRITE | 0x00 | Back LED |
| LED PWM Enable | 0xfff8 | READ,WRITE | 0x00 | Fades LED in/out - 0x00 off, 0x01 front, 0x02 back, >= 0x03 both |
| Protection Byte | 0x0fff9 | READ,WRITE | 0x52-BF-AC-3D | |
| Silence | 0x0fffa | READ,WRITE | None | Doesn't seem to return value or do anything - device specific? |
| Calibration Settings | 0xfffb | READ,WRITE | 0x00 | |
| Calibration Results | 0xfffc | READ | None | Doesn't seem to interact from Calibration Settings changes |
| ??? | 0xfffd | NOTIFY,READ | ??? | ??? |
| Transmit Power | 0xfffe | NOTIFY,READ,WRITE | ??? | ??? |
| Battery Threshold | 0xffff | NOTIFY,READ,WRITE | 0x14 | ??? |

### Custom Service - 0xffa0
| Name | UUID | Properties | Read Value | Note |
| ---- | ---- | ---------- | ---------- | ---- |
| Transmit | 0xffa1 | READ,WRITE | 0x00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00 | ??? |
| Reveive | 0xffa2 | NOTIFY,READ | 0x00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00 | ??? |

### Battery Service - 0x180F
| Name | UUID | Properties | Read Value | Note |
| ---- | ---- | ---------- | ---------- | ---- |
| Battery Level | 0x180F | NOTIFY,READ | 76% | Standard Battery Service |

### Unknown Service - 0xf000ffc0
| Name | UUID | Properties | Read Value | Note |
| ---- | ---- | ---------- | ---------- | ---- |
| Img Identity | 0xf000ffc1 | NOTIFY,WRITE,WNP | N/A | ??? |
| Img Block | 0xf000ffc2 | NOTIFY,WRITE,WNP | N/A | ??? |

### Button Service - 0xffe0
| Name | UUID | Properties | Read Value | Note |
| ---- | ---- | ---------- | ---------- | ---- |
| Key Press State | 0xffe1 | NOTIFY | 0x00\|0x02 | 0x02 indicates the button is pressed |