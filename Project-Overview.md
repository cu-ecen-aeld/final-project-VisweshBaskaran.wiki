# Raspberry Pi Weather Station with Buildroot

# [Overview](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/wiki/Project-Overview#overview)

* This project aims to create a prototype of weather station using a Raspberry Pi. The system will utilize key sensors, including the BME280 for temperature, humidity, and pressure measurements, and the MQ135 for assessing air quality. The weather station aims to monitor and report real-time values of the mentioned parameters providing valuable data for local weather tracking and environmental analysis.

* The BME280 sensor will measure temperature, humidity, and barometric pressure. I2C protocol to be used for communication with the Raspberry Pi. For the MQ135 sensor, which is responsible for assessing air quality will use SPI protocol. The MCP3008 analog-to-digital converter (ADC), will be used to convert the analog data outputted by MQ135 into digital data that can be processed by the Raspberry Pi 3.

* A Python script is developed to read data from both sensors for data acquisition at regular intervals. The to-be-developed system will continuously transmit sensor values to a client using Socket communication






Buildroot is configured to enable networking capabilities on the Raspberry Pi.
The weather station transmits real-time sensor data to a host machine via a Socket communication protocol.
Data is sent in a structured format, allowing for seamless analysis and visualization on the host machine.

# [Project-Motivation](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/wiki/Project-Overview#project-motivation)

# [Block-Diagram](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/wiki/Project-Overview#block-diagram)


