# Weather Station using Raspberry Pi 

# [Overview](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/wiki/Project-Overview#overview)

* This project aims to create a prototype of weather station using a Raspberry Pi. The system will utilize key sensors, including the BME280 for temperature, humidity, and pressure measurements, and the MQ135 for assessing air quality. The weather station aims to monitor and report real-time values of the mentioned parameters providing valuable data for local weather tracking and environmental analysis.

* The BME280 sensor will measure temperature, humidity, and barometric pressure. I2C protocol to be used for communication with the Raspberry Pi. For the MQ135 sensor, which is responsible for assessing air quality will use SPI protocol. The MCP3008 analog-to-digital converter (ADC), will be used to convert the analog data outputted by MQ135 into digital data that can be processed by the Raspberry Pi 3.

* A Python script is developed to read data from both sensors for data acquisition at regular intervals. The to-be-developed system will continuously transmit sensor values to a client using Socket communication. Buildroot is configured to enable networking capabilities on the Raspberry Pi.
The weather station transmits real-time sensor data to a host machine via a Socket communication protocol.
Data is sent in a structured format, allowing for seamless analysis and visualization on the host machine.

# [Project-Motivation](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/wiki/Project-Overview#project-motivation)

By developing a Raspberry Pi-based prototype I aim to achieve key learning objectives:

* Buildroot Proficiency: Gain hands-on experience with Buildroot for configuring and customizing the operating system on Raspberry Pi.
* Sensor Integration: Interface with BME280 and MQ135 sensors, navigating I2C and SPI protocols providing practical experience in sensor integration and data acquisition.
* Socket Communication: Implement real-time Socket communication between the Raspberry Pi and a host machine. 

# [Block-Diagram](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/wiki/Project-Overview#block-diagram)
![image](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/assets/123561860/c92e2788-bede-4fdd-a5f5-4165d40c17f1)


# [Targeted Build System](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/wiki/Project-Overview#targeted-build-system)

Buildroot will be the build system used for this project.

# [Hardware Platform](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/wiki/Project-Overview#hardware-platform)

* 1 x Rasberry PI 3 to be procured from the department
* 1 x BME280 Sensor to be sourced by myself 
* 1 x MQ135 Sensor to be sourced by myself  

# [Open Source Projects Used](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/wiki/Project-Overview#open-source-projects-used)
* [BME280 Driver](https://github.com/boschsensortec/BME280_driver)
* [MQ135 Driver](https://github.com/rubfi/MQ135/tree/master)
* [Blog page on interfacing MQ135 sensor with RPi using MCP3008](https://www.hackster.io/kutluhan-aktar/raspberry-pi-adjustable-air-quality-detector-running-on-gui-b7fb75)
* [RPi projects page on interfacing BME280 sensor with RPi](https://projects.raspberrypi.org/en/projects/build-your-own-weather-station/2)

# [Previously Discussed Content](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/wiki/Project-Overview#previously-discussed-content)
[Buildroot setup](https://github.com/cu-ecen-aeld/assignment-4-VisweshBaskaran) from assignment 4
[Socket communication](https://github.com/cu-ecen-aeld/assignments-3-and-later-VisweshBaskaran) from assignment 5

# [New Content](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/wiki/Project-Overview#new-content)
* Customizing Buildroot images for Raspberry Pi.
* Interfacing sensors.
* Communication using I2C and SPI protocols
# [Shared Material](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/wiki/Project-Overview#shared-material)
Not Applicable
# [Source Code Organization](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/wiki/Project-Overview#source-code-organization)
* Buildroot Repository will be hosted at [Buildroot Repository](https://github.com/VisweshBaskaran/CU-ECEN5713-FinalProject-buildroot-VisweshBaskaran)
* Application code for sensors will be hosted at [Application Code Repository][(https://github.com/VisweshBaskaran/CU-ECEN5713-FinalProject-sensors-VisweshBaskaran](https://github.com/VisweshBaskaran/CU-ECEN5713-FinalProject-Application-VisweshBaskaran)

# [Schedule Page](https://github.com/cu-ecen-aeld/final-project-VisweshBaskaran/wiki/Project-Overview#schedule-page)

[Schedule Wiki Page](https://github.com/users/VisweshBaskaran/projects/1)



