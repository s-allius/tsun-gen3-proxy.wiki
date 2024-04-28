# MQTT Topics

## Proxy

The proxy publishes internal counters on:

- \<ha.entity_prefix>/\<ha.proxy_node_id>/proxy

as a json payload with the following instances:

|Instance| Type | Description |
|---|---|---|
|"Inverter_Cnt"| number | Number of inverters that have an active connection to the proxy |
|"Unknown_SNR"| number | Number of reveived messages with an unknown serial number. Please check your config.toml |
|"Unknown_Msg"| number | Number of received messages with an unknown message id |
|"Invalid_Data_Type"| number | GEN3: Number of received messages with an invalid data type. Please contact the maintainer |
|"Internal_Error"| number | Number of error in internal definition tables. Please contact the maintainer |
|"Unknown_Ctrl"| number | GEN3: Number of inverters that have an active connection to the proxy |
|"OTA_Start_Msg"| number | GEN3: Number of received `Over The Air` start commands |
|"SW_Exception"| number | Number of software exceptions |
|"Invalid_Msg_Format"| number | GEN3PLUS: Number of received message with invalid startbyte, stopbyte or wrong checksum |
|"AT_Command"| number | GEN3PLUS: Number of received AT commands from the cloud |

### Example proxy payload

``` json
{
    "Inverter_Cnt": 1,
    "Unknown_SNR": 3,
    "Unknown_Msg": 0,
    "Invalid_Data_Type": 0,
    "Internal_Error": 0,
    "Unknown_Ctrl": 0,
    "OTA_Start_Msg": 2,
    "SW_Exception": 0,
    "Invalid_Msg_Format": 0,
    "AT_Command": 0
}
```

## Controller

The proxy publishes data about the collector/communication module on:

- \<ha.entity_prefix>/\<node_id>/collector

as a json payload with the following instances:

|Instance| Type | Unit | Description |
|---|---|---|---|
|"Collector_Fw_Version"| string | - | Received signal strength |
|"Chip_Type"| string | - | Received signal strength |
|"Chip_Model"| string | - | Received signal strength |
|"Trace_URL"| string | - | Received signal strength |
|"Logger_URL"| string | - | Received signal strength |

### Example collector payload

```json
{
    "Collector_Fw_Version": "RSW_400_V1.00.06",
    "Chip_Type": "Raymon",
    "Chip_Model": "RSW-1-10001",
    "Trace_URL": "t.raymoniot.com",
    "Logger_URL": "logger.talent-monitoring.com"
}
```

The proxy publishes controller data on:

- \<ha.entity_prefix>/\<node_id>/controller

as a json payload with the following instances:

|Instance| Type | Unit | Description |
|---|---|---|---|
|"Signal_Strength"| number | % | Received signal strength |
|"Power_On_Time"| number | ? | |
|"Collect_Interval"| number | min | fixed value |
|"Connect_Count"| number | - |  |
|"Communication_Type"| number | - | Type of wireless module<br>0: n/a<br>1: Wi-Fi<br>2: G4<br>3: G5<br>4: GPRS |
|"Data_Up_Interval"| number | s | The data up interval in steps of 60s |
|"Heartbeat_Interval"| number | s | Heartbeat interval (GEN3PLUS only) |
|"IP_Adress"| string | - | Ip adress of the communication module |

### Examples cntroller payloads

```json
{
    "Collect_Interval": 1,
    "Signal_Strength": 94,
    "Power_On_Time": 18051,
    "Communication_Type": 1,
    "Connect_Count": 1,
    "Data_Up_Interval": 300
}

```

```json
{
    "Data_Up_Interval": 300,
    "Collect_Interval": 1,
    "Heartbeat_Interval": 120,
    "Signal_Strength": 37,
    "IP_Adress": "192.168.80.49",
    "Power_On_Time": 4568
}
```

## Inverter

The proxy publishes inverter data on:

- \<ha.entity_prefix>/\<node_id>/inverter

as a json payload with the following instances:

|Instance| Type | Unit | Description |
|---|---|---|---|
|"Product_Name"| string | - | Product series (GEN3 only) |
|"Manufacturer"| string | - | Device manufacturer |
|"Version"| string | - | Softare version of the inverter (DSP) |
|"Serial_Number"| string | - | Serialnumber of the device |
|"Equipment_Model"| string | - | Trade name of the inverter |
|"No_Inputs"| number | - | Number of physical inputs |
|"Max_Designed_Power"| number | W | Maximul output power in unthrottled operation |
|"Rated_Power"| number | W | Throttled output power of the inverter |
|"PV<1..6>_Manufacturer"| string | - | PV module manufacturer for input <1..6>. Value comes from the `config.toml` configuration |
|"PV<1..6>_Model"| string | - | PV module model for input <1..6>. Value comes from the `config.toml` configuration |

### Examples inverter payloads

GEN3PLUS payload:

```json
{
    "Manufacturer": "TSUN",
    "Equipment_Model": "TSOL-MS2000(600)",
    "PV1_Manufacturer": "Risen",
    "PV1_Model": "RSM40-8-410M",
    "PV2_Manufacturer": "Risen",
    "PV2_Model": "RSM40-8-410M",
    "PV3_Manufacturer": "Risen",
    "PV3_Model": "RSM40-8-405M",
    "Serial_Number": "Y17E1234567890AB",
    "Version": "v4.0.10",
    "Rated_Power": 600,
    "Max_Designed_Power": 2000,
    "No_Inputs": 4
}
```

GEN3 payload:

```json
{
    "Product_Name": "Microinv",
    "Manufacturer": "TSUN",
    "Version": "V5.0.11",
    "Serial_Number": "T17E1234567890AB",
    "Equipment_Model": "TSOL-MS600"
}
```

## Inverter DC Inputs

The proxy published measured values from the MPTT trackers (inputs) on:

- \<ha.entity_prefix>/\<node_id>/input

as a json payload with named object "pv<1..6>" each with following instances:

|Instance| Type | Unit | Description |
|---|---|---|---|
|"Voltage"| number | V | Voltage at the input |
|"Current"| number | A | Current of the input |
|"Power"| number | W | Input power |
|"Daily_Generation"| number | kWh | Daily energy generation of the input. Will be reset daily at midnight |
|"Total_Generation"| number | kWh | Total energy generation of the input |

### Example input payload

```json
{
    "pv1": {
        "Voltage": 31.9,
        "Current": 0.23,
        "Power": 7.7,
        "Daily_Generation": 0.44,
        "Total_Generation": 28.32
    },
    "pv2": {
        "Voltage": 32.4,
        "Current": 0.2,
        "Power": 6.7,
        "Daily_Generation": 0.38,
        "Total_Generation": 25.75
    },
    "pv3": {
        "Voltage": 32.5,
        "Current": 0.24,
        "Power": 8.2,
        "Daily_Generation": 0.48,
        "Total_Generation": 29.34
    },
    "pv4": {
        "Voltage": 1.8,
        "Current": 0.01,
        "Power": 0,
        "Total_Generation": 15.58
    }
}
```

## Power Grid

The proxy published measured values from grid on:

- \<ha.entity_prefix>/\<node_id>/total

as a json payload with the following instances:

|Instance| Type | Unit | Description |
|---|---|---|---|
|"Daily_Generation"| number | kWh | Daily energy generation of the inverter. Will be reset daily at midnight |
|"Total_Generation"| number | kWh | Total energy generation of the inverter |

### Example total payload

```json
{
    "Daily_Generation": 1.24,
    "Total_Generation": 94.53
}
```

The proxy published measured values from grid on:

- \<ha.entity_prefix>/\<node_id>/grid

as a json payload with the following instances:

|Instance| Type | Unit | Description |
|---|---|---|---|
|"Voltage"| number | V | Grid voltage at the inverter |
|"Current"| number | A | Output Current of the inverter |
|"Frequency"| number | Hz | Grid frequenz |
|"Output_Power"| number | W | Output power of the inverter |

### Example grid payload

```json
{
    "Voltage": 226.4,
    "Current": 0.09,
    "Frequency": 49.96,
    "Output_Power": 21.6
}
```

## General

The proxy published the inverter status on:

- \<ha.entity_prefix>/\<node_id>/env

as a json payload with the following instances:

|Instance| Type | Unit | Description |
|---|---|---|---|
|"Inverter_Status"| number | - | GEN3Plus: <br> 0: ?<br> 1: online<br>2: offline |
|"Inverter_Temp"| number | °C | Temperature of the inverter |

```json
{
    "Inverter_Status": 1,
    "Inverter_Temp": 13
}
```
