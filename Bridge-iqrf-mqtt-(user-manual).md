Bridge-iqrf-mqtt allows communication between IQRF network and MQTT broker. In the way to IQRF network is used for communication JLibIQRF which can use a few communication protocols, like CDC, SPI, UART or UDP. So thank this can be bridge used in a lot of use cases and on different platforms too.

# Introduction
Bridge library contains boot part, which enable run bridge as application with configuration in specified files. The format of configuration is described below. This example application can be executed via attached scripts, which can be edited by user preferences (like a configuration path).
Second possible way for use library is initializing of Bridge class with specified Configuration (from file or dynamic). Details about this way can be found in chapter [Initialization of Bridge](#initialization-of-bridge)
## Initialization of Bridge
If it's bridge used for user needs with own implementation, there are some basic details about classes and interfaces.
### Bridge initialization
Class: com.microrisc.jlibiqrf.bridge.Bridge

### Json convertor
Interface: com.microrisc.jlibiqrf.bridge.json.JsonConvertor

Class: com.microrisc.jlibiqrf.bridge.json.SimpleJsonConvertor

### Loading and saving of configuration from file
Interface: com.microrisc.jlibiqrf.bridge.config.BridgeConfigurationLoader

Class: com.microrisc.jlibiqrf.bridge.config.SimpleBridgeConfigurationLoader

### Bridge configuration
Class: com.microrisc.jlibiqrf.bridge.config.BridgeConfiguration

# Configuration
Configuration is divided into two parts. First is configuration of communication protocol and second is configuration of own bridge. Both can be configured dynamically or in file. In case of dynamic configuration is best to see Javadoc documentation with reading about each configuration items [below](#bridge-configuration-items). In case of configuration in file read [next chapter](#structure-of-configuration-in-file) that is describing structure.
## Structure of configuration in file
Both configurations are divided into two files, the first configuration file is based on configuration file JLibIQRF and his structure is depending on the used protocol. But usually there is only name of protocol and name of port used for communication, only when protocol support some next features, after can be configured there (e.g. Serial or UDP). In this case refer to JLibIQRF documentation please. The special item in this configuration file is “saving location”. This item is in fact only meta data and it’s useful if you load and after save configuration – over this item can be decided where should be saved this configuration.
Second file is configuring the own bridge. There are mainly configuration items for MQTT protocol and details for converting data between IQRF and MQTT. Description if this item can be found in chapter [Configuration items](#bridge-configuration-items).
## Bridge configuration items
### IQRF_config_path
This is the path for the JLibIQRF configuration file that contains details about used communication protocol.
This parameter is mandatory.

Default value: -
### Checking_interval
Value in milliseconds that specifies how often should be checked if it’s need send some messages to MQTT broker.

Default value: 1000 (ms > 1 s)
### JSON_convertor
Json convertor is implementing how it will be parsed json into IQRF data and vice versa.

Default value: com.microrisc.jlibiqrf.bridge.json.SimpleJsonConvertor
### MQTT_Config
The item MQTT configuration is containing next configuration parameters intended for configuring MQTT communication.
#### Protocol
Protocol used for communication with MQTT broker.

Default value: tcp
#### Broker
IP address or hostname of MQTT broker (without protocol or port – these parameters are configured separately).
This parameter is mandatory.

Default value: -
#### Port
Port used for communication with MQTT broker.

Default value: 1883
#### Client_id
ID representing the bridge on MQTT broker. With this client id it will be sent and received all mqtt messages.
Default value: randomly generated text
#### Clean_session
It is usable for setting whether the client and server should remember state across restarts and reconnects. In case that value is false it is applying:

- Message delivery will be reliable meeting the specified QOS even if the client, server or connection are restarted.

- The server will treat a subscription as durable. 

Default value: false
#### Quite_mode
If quite mode is true, it means, that logs from MQTT Communicator aren’t printed into console.

Default value: false
#### SSL
This parameter is configuring if should be used SSL for communication with MQTT broker.

Default value: false
#### Certificate_file_path
File path to SSL certificate.

Default value: -
#### Username
Username used for SSL authentication.

Default value: -
#### Password
Password used for SSL authentication.

Default value: -

# IQRF network
It’s recommend to use DPA on IQRF modules, but bridge with limited functions is working without it too. When DPA isn’t used, messages type isn’t recognized correctly, so the warning is logged and message is published into responses independent on content.

# MQTT broker
Bridge connects MQTT broker over specified configuration, but last important thing is, in which topics are published messages. As was indicated in previous chapter, some messages are published into response topics. It’s unknown messages and response from DPA. Name of this topics is designed over module ID followed with “/DPA/responses”.
Very similar it is with confirmations, only one difference is with postfix, which is in this case “/DPA/confirmations”.
Requests are listening on subscribed topics named over module ID followed with “DPA/requests”.
It’s possible too, that module ID won’t be recognized (for e.g. in case, that isn’t DPA on module), it’s module ID replaced by simple string “unknown”.
## Finding module ID (MID)
There are a lot of ways how to find MID, one is find it in IQRF IDE in IQMESH Network Manager after doing Discovery process. If you there can’t find MID, in successful cases is MID printed into console too, after is program started.
## Topic name examples
For example, if your module ID it's 12345678 your topic names will be:
- 12345678/dpa/requests
- 12345678/dpa/confirmations
- 12345678/dpa/responses

In case, that module ID cannot be recognized, next topics names will be used:
- unknown/dpa/requests
- unknown/dpa/confirmations
- unknown/dpa/responses

# Messages format
All messages must be in standard json format. There is description for the possible categories.
## Requests
### Topic
[mid]/dpa/requests
### Structure
{
  "nadr": 0,
  "per": 5,
  "cmd": 1,
  "hwpid": 65535,
  "data": [0,1,2]
}

| Element| Description |
| -------|-------------|
| nadr | node address |
| per | peripheral id |
| cmd | command id |
| hwpid | hardware profiles id |
| data | user data (array) |

The message in example is request for writing 2 bytes (0x01, 0x02) into RAM to address 0x00.

## Confirmations
### Topic
[mid]/dpa/confirmations
### Structure
{
  "timestamp": "2016-07-26 20:59:34.741",
  "nadr": 1,
  "per": 5,
  "cmd": 1,
  "hwpid": 65535,
  "dpaValue": 0,
  "hops": 0,
  "timeslotLength": 3,
  "hopsResponse": 0
}

| Element| Description |
| -------|-------------|
| timestamp | timestamp of converting from iqrf to json |
| nadr | node address |
| per | peripheral id |
| cmd | command id |
| hwpid | hardware profiles id |
| dpaValue | DPA value, see DPA tech guide. |
| hops | Count of hops used to deliver the DPA request to the addressed node. |
| timeslotLength | Timeslot length used to deliver the DPA request to the addressed node. |
| hopsResponse | Count of hops used to deliver the DPA response from the addressed node back to the coordinator. In the case of broadcast, this parameter is 0 as there is no response sent back to the coordinator. |

## Responses
### Topic
[mid]/dpa/responses

### Structure
{
  "timestamp": "2016-07-26 20:53:54.734",
  "nadr": 0,
  "per": 5,
  "cmd": 129,
  "hwpid": 0,
  "data": [7,0]
}

| Element| Description |
| -------|-------------|
| timestamp | timestamp of converting from iqrf to json |
| nadr | node address |
| per | peripheral id |
| cmd | command id |
| hwpid | hardware profiles id |
| data | user data (array) |

## Next examples
There are next examples of requests:

| Request | Description |
|---------|-------------|
|{ "nadr": 0, "per": 6, "cmd": 1, "hwpid": 65535, "data": []} | Turn red LED on |
|{ "nadr": 0, "per": 6, "cmd": 0, "hwpid": 65535, "data": []} | Turn red LED off |
|{ "nadr": 0, "per": 7, "cmd": 1, "hwpid": 65535, "data": []} | Turn green LED on |
|{ "nadr": 0, "per": 7, "cmd": 0, "hwpid": 65535, "data": []} | Turn green LED off |

> Note: For sending of test messages can be used for eg. [mqttfx](http://www.mqttfx.org/).