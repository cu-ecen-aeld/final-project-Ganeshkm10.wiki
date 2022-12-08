# Overview

This page provides an overview of Ganesh KM's contribution to the AESD Final Project Crash Detection and Notification system

# Video Outline
See [YouTube Link](https://www.youtube.com/watch?v=kkWCypcpJ_M&t=36s)

The video demonstrates:
* project overview
* Block diagram
* My contributions, Challenges and Key learnings
* GPS Sensor communication using a Custom UART driver
* Accelerometer communication over I2C
* Crash Detection and Notification to ThingSpeak Server and Generation of alert emails.

## Challenges
My most difficult challenges when implementing this project were:
* GPS sensor output understanding and parsing.
* Static compilation of GPS sensor code to run on Beaglebone black.
* Understanding the significance of platform driver and using the framework for Custom UART driver

## Lessons Learned
The most important topics I learned from this project were:
* Platform device driver setup and its framework usage for UART
* Usage of Device tree blob and different functions and data structures to set up platform driver.
* NMEA GPS data and GPS sensor configuration for UART.


