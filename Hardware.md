## Sensor node and base station

Sensor node is a combination of the multiple sensor modules, transceiver module, processing unit and battery supply. The sensor and transceiver modules are connected to the processing unit which performs data collection and transmission operations through the embedded software. All those components are powered from batteries since sensor nodes are located in different places and on a specific height with no option to be powered by cable. The role of the sensor nodes is to detect air pollution levels. The sensor nodes are deployed and distributed over certain regions of interest.

![Sensor node structure](https://user-images.githubusercontent.com/39553131/80059565-213fe400-854e-11ea-9c5d-fa440d95b568.png)

The collected data from sensors is directly or via other sensor nodes transmitted to the base station. The structure of the base station is similar to the sensor node however with a few changes. The base station does not contain sensor modules, on the other hand it has a WiFi module which is used to connect to the Internet. Transceiver module is required for the base station to communicate to and receive readings from the sensor nodes. The power supply source of the base station is not battery-based since it is intended to be powered by cable. The base station is responsible for gathering all accumulated data from sensor nodes and storing them in the database.

## Sensors
### Table of sensors
![Table of sensors](https://user-images.githubusercontent.com/39553131/79049097-49247300-7c43-11ea-94fe-23d3416c0cf1.png)

## Transceiver modules
### Table of Wireless transceiver modules
![Table of Wireless modules](https://user-images.githubusercontent.com/39553131/79049086-390c9380-7c43-11ea-96cb-3f190082a85c.png)

The devices used in the development of prototype are NodeMCU devices which is a low-cost open source single-board with a built-in microcontroller that runs on ESP8266 Wi-Fi module which is produced by Espressif Systems. It is a highly integrated Wi-Fi SoC (System on Chip) solution with a reliable performance and efficient power usage. It contains an integrated high-speed cache which increases the system performance and optimizes the system memory. ESP8266EX integrates antenna switches, RF balun, power amplifier, low noise receive amplifier, filters and power management modules. It’s key features include: support 802.11 b/g/n, 802.11 n support (2.4 GHz), up to 72.2 Mbps, defragmentation, automatic beacon monitoring, antenna diversity, Station/SoftAP/SoftAP+Station modes. Espressif Systems’ Smart Connectivity Platform (ESCP) enables sophisticated features: fast switch between sleep and wake-up modes for energy-efficiency; adaptive radio biasing for low-power operations, advanced signal processing, spur cancellation and RF coexistence mechanisms for common cellular, Bluetooth, DDR, LVDS, LCD interference mitigation.

## References
 - Espressif Systems. “ESP8266EX Datasheet”, Datasheet, 2019. URL: https://www.espressif.com/en/products/hardware/esp8266ex/overview.
