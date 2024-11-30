
## Final Project Schedule

This schedule outlines the milestones and tasks for the final project, using Buildroot on the Raspberry Pi 5 platform.

## Status Icons
Please use these status icons for the status column:

:x: Not started (Issue should include DoD)

:heavy_check_mark: Complete (Issue should contain detail about implementation, DoD in description should be up to date)

:heavy_plus_sign: In Progress (Issue has up-to-date DoD, should contain detail about status)

:red_circle: Blocked (Issue should include DoD and contain link to blocker)

## Project Backlog

| Target Milestone | Status             | Owner  | Issue Link                                           |
| ---------------- | ------------------ | ------ | ---------------------------------------------------- |
| Week 1           | :heavy_check_mark: | Carlos | [Buildroot Setup](https://github.com/cu-ecen-aeld/final-project-calvarado2004/issues/1)            |
| Week 1           | :heavy_check_mark: | Carlos | [WiFi Setup](https://github.com/cu-ecen-aeld/final-project-calvarado2004/issues/2)            |
| Week 2           | :heavy_check_mark: | Carlos | [Setup bme2835 driver into buildroot](https://github.com/cu-ecen-aeld/final-project-calvarado2004/issues/3)    |
| Week 2           | :heavy_check_mark: | Carlos | [Setup overlay bme280 device](https://github.com/cu-ecen-aeld/final-project-calvarado2004/issues/4)    |
| Week 2           | :heavy_check_mark:  | Carlos | [Write a user space program to print sensor data](https://github.com/cu-ecen-aeld/final-project-calvarado2004/issues/5)    |
| Week 2           | :heavy_check_mark:  | Carlos | [Ensure driver, device starts automatically](https://github.com/cu-ecen-aeld/final-project-calvarado2004/issues/6)    |
| Week 3           | :heavy_check_mark:                | Carlos | [Create a branch for making a custom bme280 driver, separate sensor and driver code from final project](https://github.com/cu-ecen-aeld/final-project-calvarado2004/tree/bme280-driver)                                   |
| Week 3           | :heavy_check_mark:                | Carlos | [Create a custom driver for bme280 sensor](https://github.com/calvarado2004/bme280-driver)                                   |
| Week 3           | :heavy_check_mark:                | Carlos | [Create a user space app with IOCTL for bme280 sensor](https://github.com/calvarado2004/bme280-sensor)                                   |
| Week 3           | :heavy_check_mark:                | Carlos | [Fix humidity on driver/app!!](https://github.com/cu-ecen-aeld/final-project-calvarado2004/issues/9)                                   |
| Week 4           | :heavy_check_mark:                | Carlos | [Create a Grafana and Prometheus external servers](https://github.com/cu-ecen-aeld/final-project-calvarado2004/issues/11)                                   |
| Week 4           | :heavy_check_mark:                | Carlos | [Expose through internet as Prometheus metrics sensor data](https://github.com/cu-ecen-aeld/final-project-calvarado2004/issues/14)                                   |
| Week 4           | :heavy_check_mark:                | Carlos | [Make Grafana dashboards to display the sensor data](https://github.com/cu-ecen-aeld/final-project-calvarado2004/issues/12)                                   |
| Week 4           | :heavy_check_mark:                | Carlos | [Improve logging and daemon mode on bme_sensor program](https://github.com/cu-ecen-aeld/final-project-calvarado2004/issues/13)                                   |

### Week 1: Buildroot Environment and WiFi Setup
- **Goal**: Set up Buildroot for the Raspberry Pi 5, including initial WiFi configuration.
- **Tasks**:
  - Configure Buildroot with required packages, including networking tools (`wpa_supplicant`, `dhclient`).
  - Develop and test an init script for automatic WiFi startup on boot.
  - Verify WiFi connectivity on boot and troubleshoot any connectivity issues.

### Week 2: BCM2835 Library Integration and Sensor Setup
- **Goal**: Integrate the BCM2835 library to enable GPIO control for sensor usage.
- **Tasks**:
  - Download and add the BCM2835 library source code to the Buildroot overlay.
  - Implement basic testing to ensure sensor communication via GPIO.
  - Document initial setup and testing results.

### Week 3: Custom Driver Development and User-Space Application

- **Goal**: Develop a custom BME280 driver and user-space application for data interaction using IOCTL.
- **Tasks**:
  - Create a dedicated branch to organize the custom driver development ([bme280-driver branch](https://github.com/cu-ecen-aeld/final-project-calvarado2004/tree/bme280-driver)).
  - Develop a kernel-space driver for the BME280 sensor with IOCTL interface ([BME280 Driver Repository](https://github.com/calvarado2004/bme280-driver)).
  - Write a user-space application to interact with the driver and retrieve sensor data ([BME280 Sensor App Repository](https://github.com/calvarado2004/bme280-sensor)).
  - Fix and validate accurate humidity readings in both the driver and the user-space application ([Fix in bme_driver.c](https://github.com/calvarado2004/bme280-driver/blob/main/bme_driver.c)).
  - Verify driver functionality and ensure it works seamlessly with Buildroot setup.

### Week 4: Metrics Visualization and Dashboard Setup

- **Goal**: Enable external monitoring and visualization of sensor data using Grafana and Prometheus.
- **Tasks**:
  - Set up external Prometheus and Grafana servers to monitor sensor data (*In Progress*).
  - Expose sensor data over the internet as Prometheus-compatible metrics (*In Progress*).
  - Design Grafana dashboards to display temperature, humidity, and pressure readings (*In Progress*).
  - Test integration between Prometheus, Grafana, and the sensor data feed to ensure real-time updates and accurate metrics.
  - Improve logs and daemon mode on bme_sensor program.

> **Note**: Week 4 tasks are still ongoing, with a focus on completing setup, integration, and dashboard design in the next phase.

