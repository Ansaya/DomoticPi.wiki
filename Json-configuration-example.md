Here you can find an example json configuration file to be used with domoticPi service: there is an input button, some mqtt output switches and a programmed event to bind the input value to some outputs' state; in 'comms' array the mqtt communication interface used by mqtt modules has been configured; in 'homekit' attribute Apple HomeKit password is specified, this will enable the HomeKit integration of configured modules.

```JSON
{
  "id": "node57",
  "name": "Flow3r House",
  "inputs": [
    {
      "id": "002",
      "name": "Test button",
      "type": "MqttButton",
      "triggerEvents": [
        {
          "eventId": "TestEvent"
        }
      ],
      "comm": "domoticMqtt",
      "mqttTopic": "test/POWER",
      "doublePressDuration": 250
    }
  ],
  "outputs": [
    {
      "id": "002",
      "name": "Gruppo TV",
      "type": "MqttSwitch",
      "comm": "domoticMqtt",
      "mqttTopic": "sala/POWER3"
    },
    {
      "id": "003",
      "name": "Audio Sala",
      "type": "MqttSwitch",
      "comm": "domoticMqtt",
      "mqttTopic": "sala/POWER2"
    },
    {
      "id": "004",
      "name": "Luce TV",
      "type": "MqttSwitch",
      "comm": "domoticMqtt",
      "mqttTopic": "sala/POWER1"
    }
  ],
  "comms": [
    {
      "id": "domoticMqtt",
      "type": "MqttComm",
      "mqttBroker": "127.0.0.1",
      "mqttPort": 1883,
      "mqttUsername": "domoticPi",
      "mqttPassword": "ipcitomod"
    }
  ],
  "programmedEvents": [
    {
      "id": "TestEvent",
      "outputActions": [
        {
          "outputId": "004"
        },
        {
          "outputId": "002",
          "outputValue": "1"
        }
      ]
    }
  ],
  "homekit": {
    "password": "575-57-575"
  }
}
```