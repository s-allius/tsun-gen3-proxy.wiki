# MODBUS Register Overview

## MODBUS Register for TSUN inverters

The GEN3 and GEN3PLUS inverters from TSUN support a limited MODBUS implementation. The register assignment is standardized for the various inverters.

The registers can be read with the proxy from version 0.8.0. In addition, the proxy reads the main registers once a minute and reports value changes via MQTT.

| Modbus Register | Data-Type | Description | Unit | Ratio |
|:---|:---:|:---:|:---:|:---:|
| 0x2000 | uInt16LE | Boot Status            | -   | -    |
| 0x2001 | uInt16LE | DSP Status             | -   | -    |
| 0x2003 | uInt16LE | Work Mode              | -   | -    |
| 0x2007 | uInt16LE | Max Design Power       | W   | 1    |
| 0x2008 | uInt16LE | Rated Level            | -   | -    |
| 0x2009 | uInt16LE | Input Coefficient      | %   | 100/1024 |
| 0x202c | uInt16LE | Output Coefficient     | %   | 100/1024 |
|        |          |                        |     |      |
| 0x3000 | uInt16LE | Inverter Status        | -   | -    |
| 0x3003 | uInt16LE | Event Alarms           | -   | -    |
| 0x3004 | uInt16LE | Event Faults           | -   | -    |
| 0x3008 | uInt16LE | Version BCD coded      | -   | -    |
| 0x3009 | uInt16LE | Grid Voltage           | V   | 0.1  |
| 0x300a | uInt16LE | Grid Current           | A   | 0.01 |
| 0x300b | uInt16LE | Grid Frequency         | Hz  | 0.01 |
| 0x300c | uInt16LE | Temperature +40°C      | °C  | 1    |
| 0x300d | uInt16LE | ??                     | -   | -    |
| 0x300e | uInt16LE | Rated Power            | W   | 1    |
| 0x300f | uInt16LE | Current Power          | W   | 0.1  |
| 0x3010 | uInt16LE | PV1 Voltage            | V   | 0.1  |
| 0x3011 | uInt16LE | PV1 Current            | A   | 0.01 |
| 0x3012 | uInt16LE | PV1 Power              | W   | 0.1  |
| 0x3013 | uInt16LE | PV2 Voltage            | V   | 0.1  |
| 0x3014 | uInt16LE | PV2 Current            | A   | 0.01 |
| 0x3015 | uInt16LE | PV2 Power              | W   | 0.1  |
| 0x3016 | uInt16LE | PV3 Voltage            | V   | 0.1  |
| 0x3017 | uInt16LE | PV3 Current            | A   | 0.01 |
| 0x3018 | uInt16LE | PV3 Power              | W   | 0.1  |
| 0x3019 | uInt16LE | PV4 Voltage            | V   | 0.1  |
| 0x301a | uInt16LE | PV4 Current            | A   | 0.01 |
| 0x301b | uInt16LE | PV4 Power              | W   | 0.1  |
| 0x301c | uInt16LE | AC Daily Energy        | kWh | 0.01 |
| 0x301d | uInt32LE | AC Total Energy        | kWh | 0.01 |
| 0x301f | uInt16LE | PV1 Daily Production   | kWh | 0.01 |
| 0x3020 | uInt32LE | PV1 Total Production   | kWh | 0.01 |
| 0x3022 | uInt16LE | PV2 Daily Production   | kWh | 0.01 |
| 0x3023 | uInt32LE | PV2 Total Production   | kWh | 0.01 |
| 0x3025 | uInt16LE | PV3 Daily Production   | kWh | 0.01 |
| 0x3026 | uInt32LE | PV3 Total Production   | kWh | 0.01 |
| 0x3028 | uInt16LE | PV4 Daily Production   | kWh | 0.01 |
| 0x3029 | uInt32LE | PV4 Total Production   | kWh | 0.01 |

## MODBUS Register for TSUN 6-in-1 inverters

| Modbus Register | Data-Type | Description | Unit | Ratio |
|:---|:---:|:---:|:---:|:---:|
| 0x1000..0x1007 | String16 | Serial Number          | -   |
| 0x100a | uInt16LE | Protocol Version BCD coded      | -   |
| 0x100c | uInt16LE | Version BCD coded      | -   |
| 0x1100 | uInt16LE | Inverter Status        | -   | -    |
| 0x1105 | uInt16LE | Event Alarms           | -   | -    |
| 0x1106 | uInt16LE | Event Faults           | -   | -    |
| 0x1200 | uInt16LE | Grid Voltage           | V   | 0.1  |
| 0x1201 | uInt16LE | Grid Current           | A   | 0.01 |
| 0x1202 | uInt16LE | Current Power          | W   | 0.1  |
| 0x1209 | uInt16LE | Grid Frequency         | Hz  | 0.01 |
| 0x1210 | uInt16LE | Rated Power            | W   | 1    |
| 0x1212 | uInt16LE | AC Daily Energy        | kWh | 0.01 |
| 0x1213..0x1214 | uInt32LE | AC Total Energy        | kWh | 0.01 |
| 0x1216 | uInt16LE | Insulation Impedance RX | MΩ | 0.01 |
| 0x1217 | uInt16LE | Insulation Impedance RY | MΩ | 0.01 |
| 0x1218 | uInt16LE | Temperature +40°C      | °C  | 1    |
| 0x1302 | uInt16LE | PV1 Voltage            | V   | 0.1  |
| 0x1303 | uInt16LE | PV1 Current            | A   | 0.01 |
| 0x1304 | uInt16LE | PV1 Power              | W   | 0.1  |
| 0x1305..0x1306 | uInt32LE | PV1 Daily Production   | kWh | 0.01 |
| 0x1307..0x1308 | uInt32LE | PV1 Total Production   | kWh | 0.01 |
| 0x1309 | uInt16LE | PV2 Voltage            | V   | 0.1  |
| 0x130a | uInt16LE | PV2 Current            | A   | 0.01 |
| 0x130b | uInt16LE | PV2 Power              | W   | 0.1  |
| 0x130c..0x130d | uInt32LE | PV2 Daily Production   | kWh | 0.01 |
| 0x130e..0x130f | uInt32LE | PV2 Total Production   | kWh | 0.01 |
| 0x1310 | uInt16LE | PV3 Voltage            | V   | 0.1  |
| 0x1311 | uInt16LE | PV3 Current            | A   | 0.01 |
| 0x1312 | uInt16LE | PV3 Power              | W   | 0.1  |
| 0x1313..0x1314 | uInt32LE | PV3 Daily Production   | kWh | 0.01 |
| 0x1315..0x1316 | uInt32LE | PV3 Total Production   | kWh | 0.01 |
| 0x1317 | uInt16LE | PV4 Voltage            | V   | 0.1  |
| 0x1318 | uInt16LE | PV4 Current            | A   | 0.01 |
| 0x1319 | uInt16LE | PV4 Power              | W   | 0.1  |
| 0x131a..0x131b | uInt32LE | PV4 Daily Production   | kWh | 0.01 |
| 0x131c..0x131d | uInt32LE | PV4 Total Production   | kWh | 0.01 |
| 0x131e | uInt16LE | PV5 Voltage            | V   | 0.1  |
| 0x131f | uInt16LE | PV5 Current            | A   | 0.01 |
| 0x1320 | uInt16LE | PV5 Power              | W   | 0.1  |
| 0x1321..0x1322 | uInt32LE | PV5 Daily Production   | kWh | 0.01 |
| 0x1323..0x1324 | uInt32LE | PV5 Total Production   | kWh | 0.01 |
| 0x1325 | uInt16LE | PV6 Voltage            | V   | 0.1  |
| 0x1326 | uInt16LE | PV6 Current            | A   | 0.01 |
| 0x1327 | uInt16LE | PV6 Power              | W   | 0.1  |
| 0x1328..0x1329 | uInt32LE | PV6 Daily Production   | kWh | 0.01 |
| 0x132a..0x132b | uInt32LE | PV6 Total Production   | kWh | 0.01 |
| 0x1437 | uInt16LE | Max Design Power       | W   | 1    |

## MODBUS Register for TSUN batteries

The GEN3PLUS batteries from TSUN support a limited MODBUS implementation.

| Modbus Register | Data-Type | Description | Unit | Ratio |
|:---|:---:|:---:|:---:|:---:|
| 0x0000 | String16 | Serial Number          | -   | -     |
| 0x0008 | uInt16LE | PV1 Voltage            | V   | 0.01  |
| 0x0009 | uInt16LE | PV1 Current            | A   | 0.01  |
| 0x000a | uInt16LE | PV2 Voltage            | V   | 0.01  |
| 0x000b | uInt16LE | PV2 Current            | A   | 0.01  |
| 0x000c | uInt32LE | Total Charging Energy  | kWh | 0.01  |
| 0x000e | uInt16LE | PV1 Status             | -   | -     |
| 0x000f | uInt16LE | PV2 Status             | -   | -     |
| 0x0010 | uInt16LE | Batterie Voltage       | V   | 0.01  |
| 0x0011 | uInt16LE | Batterie Current       | A   | 0.01  |
| 0x0012 | uInt16LE | Batterie SOC           | %   | 0.01  |
| 0x0013 | uInt16LE | Voltage Cell 1         | V   | 0.001 |
| 0x0014 | uInt16LE | Voltage Cell 2         | V   | 0.001 |
| 0x0015 | uInt16LE | Voltage Cell 3         | V   | 0.001 |
| 0x0016 | uInt16LE | Voltage Cell 4         | V   | 0.001 |
| 0x0017 | uInt16LE | Voltage Cell 5         | V   | 0.001 |
| 0x0018 | uInt16LE | Voltage Cell 6         | V   | 0.001 |
| 0x0019 | uInt16LE | Voltage Cell 7         | V   | 0.001 |
| 0x001a | uInt16LE | Voltage Cell 8         | V   | 0.001 |
| 0x001b | uInt16LE | Voltage Cell 9         | V   | 0.001 |
| 0x001c | uInt16LE | Voltage Cell 10        | V   | 0.001 |
| 0x001d | uInt16LE | Voltage Cell 11        | V   | 0.001 |
| 0x001e | uInt16LE | Voltage Cell 12        | V   | 0.001 |
| 0x001f | uInt16LE | Voltage Cell 13        | V   | 0.001 |
| 0x0020 | uInt16LE | Voltage Cell 14        | V   | 0.001 |
| 0x0021 | uInt16LE | Voltage Cell 15        | V   | 0.001 |
| 0x0022 | uInt16LE | Voltage Cell 16        | V   | 0.001 |
| 0x0023 | uInt16LE | Cell Temperature 1     | °C  | 1     |
| 0x0024 | uInt16LE | Cell Temperature 2     | °C  | 1     |
| 0x0025 | uInt16LE | Cell Temperature 3     | °C  | 1     |
| 0x0026 | uInt16LE | Outage Voltage         | V   | 0.01  |
| 0x0027 | uInt16LE | Outage Current         | A   | 0.01  |
| 0x0028 | uInt16LE | Outage Status          | -   | -     |
| 0x0029 | uInt16LE | Environment Temperat.  | °C  | 1     |
| 0x002a | uInt16LE | Batterie Alarms        | -   | -     |
| 0x002b | uInt16LE | Hardware Version       | -   | -     |
| 0x002c | uInt16LE | Software Version       | -   | -     |
