# Overview
* This project aims to develop an embedded system on the Raspberry Pi 5 platform, using Buildroot as the build system. 
* The project includes configuring WiFi for network connectivity and integrating a sensor, specifically utilizing the I2C library for GPIO access. 
* Custom Kernel Driver using I2C headers and IOCTL to handle Bosch BME280 sensor.
* The system will feature a custom kernel space driver using I2C headers and IOCTL to communicate with a BME280 sensor for temperature, humidity, and pressure readings, as well as a user-space program for real-time data acquisition and analysis. 
* The sensor metrics are exposed via HTTP and visualized using Prometheus and Grafana.

***
This is a standalone project and will be completed individually.



## Project Diagram
![Project Diagram](https://github.com/user-attachments/assets/86535d1e-69e7-4b0f-b463-7f44659f72ff)


# Target Build System
Buildroot is the selected build system for this project, as it allows custom configuration, lightweight build output, and ease of integrating external libraries like BCM2835 for sensor control.

# Hardware Platform
The project utilizes a Raspberry Pi 5, chosen for its compatibility with Buildroot and sufficient performance for handling WiFi and sensor data processing. The platform will be set up with networking capabilities via WiFi, configured in the initial project phase.

Refer to the Raspberry Pi documentation for additional details on hardware setup: [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/)

# Bosch BME280 Sensor Technical data sheet

Humidity sensor BME280 technical information [BME280](https://www.bosch-sensortec.com/products/environmental-sensors/humidity-sensors-bme280/)

# Open Source Projects Used
In addition to Buildroot, this project integrates:
- **BCM2835 Library**: A library providing low-level GPIO access for the Raspberry Pi. The source code has been downloaded and will be integrated in the upcoming project phase.
- **dhclient**: Used for DHCP configuration in WiFi setup on the Buildroot system.

## External Repositories

This project uses the following external repositories:

- **BME280 Driver**: Custom kernel space driver that uses I2C headers and IOCTL for communication with the BME280 sensor.
  - Repository: [BME280 Driver](https://github.com/calvarado2004/bme280-driver)
  - Commit: `37e88e4`
- **BME280 Sensor User-Space Program**: User-space program for reading temperature, humidity, and pressure data from the BME280 sensor.
  - Repository: [BME280 Sensor](https://github.com/calvarado2004/bme280-sensor)
  - Commit: `f074d17`
- **Prometheus and Grafana services**: Podman-compose containers to scrape bme280 metrics. 
  - Repository: [Prometheus and Grafana](https://github.com/calvarado2004/bme280-prometheus)
  - Commit: `5c91084`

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
* Prometheus and Grafana Integration:
  - HTTP server exposing sensor metrics.
  - External Prometheus server scrapes metrics from the Raspberry Pi.
  - Grafana visualizes metrics such as temperature, humidity, and pressure.

# Shared Material
No shared material from previous semesters is utilized in this project.

# Source Code Organization
The primary repository for Buildroot customization and project source code is hosted at [Project Repository - TBD].

The BCM2835 sensor driver code and any related application code will be located within the `base_external` directory of the repository.

# Schedule Page
Refer to [Schedule page](https://github.com/cu-ecen-aeld/final-project-calvarado2004/wiki/Schedule)