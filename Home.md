# Overview
* This project aims to develop an embedded system on the Raspberry Pi 5 platform, using Buildroot as the build system. 
* The project includes configuring WiFi for network connectivity and integrating a sensor, specifically utilizing the BCM2835 library for GPIO access. 
* The system will feature a custom kernel space driver using I2C headers and IOCTL to communicate with a BME280 sensor for temperature, humidity, and pressure readings, as well as a user-space program for real-time data acquisition and analysis. 

***
This is a standalone project and will be completed individually.



## Project Diagram


         +------------------+                                 +----------------------+
         |                  | WiFi Network                    |                      |
         |    WiFi Router   |<--------------------------------|   Raspberry Pi 5     |
         |                  |                                 |  (Running Buildroot) |
         +------------------+                                 |                      |
                                                              |  +----------------+  |
                                                              |  | User-Space     |  |
                                                              |  | Program        |  |
                                                              |  | (bme_sensor)   |  |
                                                              |  +--------+-------+  |
                                                              |           |          |
                                                              |    Custom Kernel     |
                                                              |    Space Driver      |
                                                              | (using I2C & IOCTL)  |
                                                              +-----------+----------+
                                                                          |
                                                                          |
                                                                          |
                                                                          |
                                                                          |
                                                                          |
                                                                          |
                                                              +-----------+-----------+
                                                              |                       |
                                                              |      GPIO/I2C Pins    |
                                                              +-----------+-----------+
                                                                          |
                                                                          |
                                                                          |
                                                              +-----------+-----------+
                                                              |                       |
                                                              |        BME280         |
                                                              |       Sensor          |
                                                              |   (Temp/Humidity/     |
                                                              |     Pressure)         |
                                                              |                       |
                                                              +-----------------------+


# Target Build System
Buildroot is the selected build system for this project, as it allows custom configuration, lightweight build output, and ease of integrating external libraries like BCM2835 for sensor control.

# Hardware Platform
The project utilizes a Raspberry Pi 5, chosen for its compatibility with Buildroot and sufficient performance for handling WiFi and sensor data processing. The platform will be set up with networking capabilities via WiFi, configured in the initial project phase.

Refer to the Raspberry Pi documentation for additional details on hardware setup: [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/)

# Open Source Projects Used
In addition to Buildroot, this project integrates:
- **BCM2835 Library**: A library providing low-level GPIO access for the Raspberry Pi. The source code has been downloaded and will be integrated in the upcoming project phase.
- **dhclient**: Used for DHCP configuration in WiFi setup on the Buildroot system.

# Previously Discussed Content
The project builds upon concepts from previous assignments, including:
- Buildroot configuration and customization.
- Networking utilities, specifically WiFi setup, using `dhclient` as the DHCP client.
  
# New Content
This project explores new content including:

* Development of a custom kernel space driver using I2C headers and IOCTL for BME280 sensor communication.
* Creation of a user-space program (bme_sensor) to interact with the kernel space driver.
* Integration and setup of the BCM2835 library for sensor access.
* WiFi configuration within Buildroot, automating network setup via init scripts.
* Real-time data acquisition and processing from GPIO/I2C-interfaced sensors.


# Shared Material
No shared material from previous semesters is utilized in this project.

# Source Code Organization
The primary repository for Buildroot customization and project source code is hosted at [Project Repository - TBD].

The BCM2835 sensor driver code and any related application code will be located within the `base_external` directory of the repository.

# Schedule Page
Refer to [Schedule page](https://github.com/cu-ecen-aeld/final-project-calvarado2004/wiki/Schedule)