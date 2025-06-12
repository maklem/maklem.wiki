# Motivation

With an Arduino starter kit I got some sensors for environmental data.
Later I bought ESP32 development boards, to experiment with IoT devices.
Why not create an IoT sensor array, and visualize the data?

**Conclusion:** Works fine!

# Overview

Data flows with the following steps:
* Measurements are taken by the ESP32 device, and sent to a mqtt server.
* [mosquitto](https://mosquitto.org/) is a message broker, that sends incoming messages to subscribed clients.
* A Python script subscribes to sensor data, and parses the messages to store numbers in an influx db
* [influx db](https://www.influxdata.com/)
* [grafana-oss](https://grafana.com/oss/grafana/) reads data from influx-db and visualizes it.

After adding a [repository for grafana](https://grafana.com/docs/grafana/latest/setup-grafana/installation/debian/)
software services can be installed using the package manager.

# Sensor Array: ESP32

## Wiring

:todo:

## Code

Dependencies:
* WiFi.h -- ESP32 lib (currently at version 3.2.0)
* ArduinoMqttClient (currently at version 0.1.8)

```cpp
#include <WiFi.h>
#include <ArduinoMqttClient.h>

const char wifi_ssid[] = "";
const char wifi_psk[] = "";

const char mqtt_server[] = "";
const uint mqtt_port = 1883;
const char mqtt_user[] = "esp32";
const char mqtt_pass[] = "";

const uint8_t THERMISTOR_PIN = 33;
const uint8_t PHOTORESISTOR_PIN = 35;
const uint8_t AIRQUALITY_PIN = 32;
const uint8_t SUPPLY_PIN = 5;

WiFiClient wificlient;
MqttClient mqtt(wificlient);

bool assert_mqtt_is_connected()
{
  static uint errors  = 0;
  if(WiFi.status() != WL_CONNECTED || !mqtt.connected())
  {
    errors++;
    Serial.printf("[WW] MQTT not connected. Count: %d ---\n", errors);

    if(errors > 10){
      Serial.println("[EE] Connection not recovered. ---\n"
                     "[EE] --- RESTARTING ... ---");
      delay(1000);
      ESP.restart();
    }
    return false;
  }else{
    errors = 0;
    return true;
  }
}

void setup() {
  Serial.begin(115200);
  delay(100);
  
  WiFi.mode(WIFI_STA);
  WiFi.begin(wifi_ssid, wifi_psk);

  Serial.print("\nConnecting WiFi to: ");
  Serial.println(wifi_ssid);
  while(WiFi.status() != WL_CONNECTED){
    Serial.print(".");
    delay(100);
  }

  Serial.println("\nConnected to the WiFi network.");
  Serial.print("Local ESP32 IP: ");
  Serial.println(WiFi.localIP());

  Serial.print("Connecting mqtt to: ");
  Serial.println(mqtt_server);
  mqtt.setUsernamePassword(mqtt_user, mqtt_pass);
  mqtt.connect(mqtt_server, mqtt_port);
  while(! assert_mqtt_is_connected())
  {
    Serial.println("Failed to connect to mqtt.");
    delay(5000);
  }

  pinMode(SUPPLY_PIN, OUTPUT);
  digitalWrite(SUPPLY_PIN, HIGH);
}

void loop() {
  assert_mqtt_is_connected();
  // put your main code here, to run repeatedly:
  Serial.println("--- New Data ---");

  float raw_thermistor = analogRead(THERMISTOR_PIN) * 1.0 / 4096;
  mqtt.beginMessage("sensordata/raw_thermistor");
  mqtt.printf("%f",raw_thermistor);
  mqtt.endMessage();
  Serial.printf("Thermistor: %f\n", raw_thermistor);

  float raw_photoresistor = analogRead(PHOTORESISTOR_PIN) * 1.0 / 4096;
  mqtt.beginMessage("sensordata/raw_photoresistor");
  mqtt.printf("%f",raw_photoresistor);
  mqtt.endMessage();
  Serial.printf("Photoresistor: %f\n", raw_photoresistor);

  float raw_airquality = analogRead(AIRQUALITY_PIN) * 1.0 / 4096;
  mqtt.beginMessage("sensordata/raw_airquality");
  mqtt.printf("%f",raw_airquality);
  mqtt.endMessage();
  Serial.printf("Air Quality: %f\n", raw_airquality);

  delay(5000);
}
```

# Data Logging

Dependencies
* influxdb (currently at version 5.3.2)
* paho-mqtt (currently at version 2.1.0)

```python
import sys
import datetime
from typing import Any

from influxdb import InfluxDBClient
import paho.mqtt.client as mqtt
from paho.mqtt.client import MQTTMessage

influx_client = InfluxDBClient()
influx_client.create_database("sensordata")
influx_client.switch_database('sensordata')

def on_message(client: mqtt.Client, userdata: Any, message: MQTTMessage):
    name = message.topic
    name = name.replace('sensordata/', '').replace('/', '.')
    try:
        value = float(message.payload)
    except ValueError:
        print(f"Could not parse to float: {message.payload:s}")
        return

    points = [{
        'time': datetime.datetime.now().isoformat(),
        'measurement': 'sensordata',
        'fields': {
            name: value
        }
    }]
    influx_client.write_points(points)

def on_connect(client: mqtt.Client, userdata: Any, flags, reason_code, properties):
    print("connected!")
    client.subscribe("sensordata/#")

def on_disconnect(client: mqtt.Client, userdata: Any, disconnect_flags, reason_code: mqtt.ReasonCode, properties):
    print("connection failed.")
    print(reason_code)
    print(properties.json())
    sys.exit(1)


mqtt_client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
mqtt_client.on_message = on_message
mqtt_client.on_connect = on_connect
mqtt_client.on_disconnect = on_disconnect

mqtt_client.username_pw_set("pythonservice", "...")
mqtt_client.connect("localhost", 1883)
mqtt_client.loop_forever()
```

# Visualization

So far we have sensor readings. Physical values (like temperature) need to be calculated from these, to convey meaning.
I decided to push the calculation to a series of math expressions in grafana.
This way I can calibrate them later on and have corrected old data.

![image](https://github.com/user-attachments/assets/1d099a98-bc00-4c95-bf8f-160fc25e850c)
