Welcome to the final-project-Ruthvik-Chanda wiki !!

**# Overview**

This page provide's an overview of <Ruthvik R Chanda's> contribution to the AESD Final Project

**# Video Outline**

See [FINAL DEMO](https://drive.google.com/file/d/1lA0at69h7859_PQEkcPRx0CzxaRrxCkE/view?usp=share_link)
The video demonstrates the following:

1. Setup of the buildroot for Raspberry Pi 4

2. Humidity Sensor Interfacing to the Buildroot Setup using GPIO's

3. Sending Humidity Sensor Data over MQTT

**# Challenges**

My most difficult challenge when implementing this project were:

1. Setting up the buildroot for Raspberry Pi 3 in first and then shifting to Raspberry Pi 4 due to hardware issues.

2. We had an issue logging into the Raspberry Pi. It was resolved after doing a clean and building it again from start with removing the password for the login.

3. Integrating wiringpi with Buildroot was one of the time taking tasks for me. Firstly I have tried working with libgpio to work with Humidity sensor and then shifted to wiringpi by just including the source and header files into the Buildroot and doing a make worked.

4. 2 Humidity sensors were not working by the time of the Demo. Although we have an alternative of showing the screenshots of the previous working models. Bad experience with the Hardware.

5. Communication of Client - Server


**# Lessons Learned**

The most important topics I learned from this project were:

1. GPIO Interfacing using Wiring Pi

2. Setting up of Buildroot for Raspberry Pi 4

3. Server-Client Communication 
