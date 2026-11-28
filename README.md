# ESP_NeoPixelMQTT

An ESP8266 sketch that sets the colour of an **8-LED NeoPixel strip** from MQTT messages. You set the red, green and blue values on separate topics, and the strip shows that colour with a colour-wipe animation.

## Hardware

- ESP8266 (NodeMCU or Wemos D1 Mini)
- 8 × WS2812 NeoPixels (GRB), data on **D4**

## Setup

1. Set your broker address in `mqtt_server` at the top of the sketch. It is hardcoded, and the default is `192.168.6.106`.
2. Flash with the Arduino IDE. Required libraries: Adafruit NeoPixel, PubSubClient and [WiFiManager](https://github.com/tzapu/WiFiManager). The sketch also includes `DataToMaker.h` and `ClickButton.h`, but doesn't use them yet.
3. On first boot, join the access point `neo_<chipid>` and enter your Wi-Fi details. The portal times out after 6 minutes.

The device registers on mDNS as `neo.local`.

## MQTT

Subscribes to `cmnd/neo/#`:

| Topic | Payload |
|-------|---------|
| `cmnd/neo/r` | Red, 0–255 |
| `cmnd/neo/g` | Green, 0–255 |
| `cmnd/neo/b` | Blue, 0–255 |

Every 2 seconds the strip is redrawn with the current colour.

On connect it publishes `tele/neo/alive` (`1`) and `tele/neo/ip`.

Example:

```sh
mosquitto_pub -h <broker> -t cmnd/neo/r -m 255
mosquitto_pub -h <broker> -t cmnd/neo/g -m 80
mosquitto_pub -h <broker> -t cmnd/neo/b -m 0
```
