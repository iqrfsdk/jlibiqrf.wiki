This page describes format of json data for SimpleJsonConvertor.

# Requests
## Topic
Earlier: [mid]/dpa/requests
Now: gateway/[mac]/tx
## Structure
{
"phyPayload": "00.00.05.01.FF.FF.00.01.02",
"dpa": true,
"dpa-pn": 1,
"size": 9,
"mac": "74E50B186E8A",
"time": "2016-06-10T14:04:53Z"
}

| Element| Description |
| -------|-------------|
| payload | main data, which will be forwared to iqrf network |
| dpa | is dpa packet (needs to be implemented yet for correct work) |
| packetNumber | linking dpa request with confirmation and response (needs to be implemented yet for correct work) |
| size| length of iqrf data |
| mac | mac address of bridge |
| data | timestamp |

The message in example is request for writing 2 bytes (0x01, 0x02) into RAM to address 0x00.

# Confirmations = TODO update
## Topic
Earlier: [mid]/dpa/confirmations
Now: gateway/[mac]/rx
## Structure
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

# Responses = TODO update
## Topic
Earlier: [mid]/dpa/responses
Now: gateway/[mac]/rx

## Structure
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

# Next examples
There are next examples of requests:

| Request | Description |
|---------|-------------|
|{"phyPayload": "00.00.06.01.FF.FF","dpa": true,"dpa-pn": 1,"size": 6,"mac": "74E50B186E8A","time": "2016-06-10T14:04:53Z"}| Turn red LED on |
|{"phyPayload": "00.00.06.00.FF.FF","dpa": true,"dpa-pn": 1,"size": 6,"mac": "74E50B186E8A","time": "2016-06-10T14:04:53Z"} | Turn red LED off |
|{"phyPayload": "00.00.07.01.FF.FF","dpa": true,"dpa-pn": 1,"size": 6,"mac": "74E50B186E8A","time": "2016-06-10T14:04:53Z"} | Turn green LED on |
|{"phyPayload": "00.00.07.00.FF.FF","dpa": true,"dpa-pn": 1,"size": 6,"mac": "74E50B186E8A","time": "2016-06-10T14:04:53Z"} | Turn green LED off |