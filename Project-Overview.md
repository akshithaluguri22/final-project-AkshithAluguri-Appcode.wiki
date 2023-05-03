# Air Quality Monitoring System

# Overview
The system can be used to monitor indoor air quality and provide real-time information on temperature, humidity, and air pollution levels. The Raspberry Pi can be used as a microcontroller to collect data from the sensors and send it to a server or cloud-based platform. The humidity and temperature sensors can be used to monitor the indoor environment and ensure that it is within a safe and comfortable range. With this system, it is possible to improve indoor air quality and ensure a safe and healthy environment for occupants.

![image](https://user-images.githubusercontent.com/51955220/230824041-036466e0-542f-465e-98b7-613afe543997.png)

The project has a Raspberry Pi board that functions as a server, while the other Raspberry Pi board is a distinct client. The client is interfaced with a temperature sensor and a humidity sensor. WIFI is used to send data from client-side sensors to the server. 

# Project Goals
1. Build a custom Image using Buildroot for server.
2. Build a custom Image using Buildroot for Client.
3. Interface Temperature sensor using I2c.
4. Interface Humidity sensor using GPIO.
5. Implement MQTT connection between Client and server.

# Target Build System
Buildroot is used as a bring-up tool to handle the kernel in this project.

# Hardware Platform
1. Raspberry Pi 3B+ (Client) [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).
2. Raspberry Pi 4B  (Server)
3. Sensors - Humidity Sensor, Temperature Sensor.

# Open Source Projects Used
1. [Buildroot](https://buildroot.org/)
2. [MQTT](https://mqtt.org/)
3. [I2C](https://www.kernel.org/doc/Documentation/i2c/dev-interface)
4. [WiringPi](https://github.com/WiringPi)


# Previously Discussed Content
1. Configuring Buildroot
2. Init scripts

# New Content
1. Using build root, 

a. configure a wifi interface on a Raspberry Pi.

b. configure an MQTT interface on a Raspberry Pi.

c. configure an i2c interface on a Raspberry Pi.

d. configure a gpio interface on a Raspberry Pi.

2. Sensors interfacing over the client Raspberry Pi.

# Shared Material
1. https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support
2. https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints 

# Source Code Organization

Server Buildroot Repository will be hosted at [HERE](https://github.com/cu-ecen-aeld/final-project-Ruthvik-Chanda)

Client Buildroot Repository will be hosted at [HERE](https://github.com/cu-ecen-aeld/final-project-akshithaluguri22)

Application Code Repository will be hosted at [HERE](https://github.com/akshithaluguri22/final-project-AkshithAluguri-Appcode)

# Group Overview
## Team project members:

Ruthvik R Chanda : Responsible for getting the sensor data from the Humidity Sensor and Transmission of data to the server using MQTT.

Akshith Aluguri  : Responsible for getting the sensor data from the Temperature Sensor and Transmission of data to the server using MQTT.

# Schedule Page
The project schedule is [HERE](https://github.com/users/akshithaluguri22/projects/4/views/1)