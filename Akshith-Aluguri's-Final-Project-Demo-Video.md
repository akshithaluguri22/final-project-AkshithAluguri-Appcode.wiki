# Overview
Our project air quality monitoring system uses temperature and humidity measurements to provide valuable information about the quality of the air we breathe. By monitoring these parameters, the system can detect changes in the air quality and identify potential health risks. With this data, we can take steps to improve indoor air quality, reduce health risks, and create a more comfortable living environment. Such a system is an essential tool for ensuring the health and well-being of individuals in homes, offices, and public spaces.

This page provides an overview to Akshith Aluguri's contribution to the AESD final Project. 

- [Air Quality Monitoring System Client](https://github.com/cu-ecen-aeld/final-project-akshithaluguri22)
- [Application Code](https://github.com/akshithaluguri22/final-project-AkshithAluguri-Appcode)

# Video Outline
Please follow the link for the demonstration video:  [Akshith's Contribution Demo Video](https://drive.google.com/file/d/1pfVBwyBtf6xgyUtujt135_H74biLBypp/view?usp=sharing)

The video demonstrates:

* Project Overview
* Block Diagram and Hardware Setup 
* Individual Responsibility
* Software Implementation
* Buildroot setup on Raspberry Pi Client -WIFI, I2C, MQTT
* Temperature sensor Interfacing -TMP102
* MQTT Client-Server communication
* Functional Demo

# Challenges
My most difficult challenges while working on project were:

* Understanding MQTT protocol.
* Bringing up Client on Raspberry Pi using Buildroot. 
* Connecting Raspberry Pi to the wifi network.
* Intigrating Temperature sensor with raspberry pi.
* Integration of python script with c binary inorder to send data over MQTT.
* Figuring out MQTT Server-Client Communication.

# Lessons learned
The most important topics I learned from this project were:

* Setting up the Buildroot for Raspberry Pi.
* Implementation of I2C driver for supporting TMP102 sensor.
* Implementing paho-mqtt for mqtt support over python.
* Startup scripts for various services running on Linux
* Python scripting language.
* MQTT Protocol.