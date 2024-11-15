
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
| Week 3           | :x:                | Carlos | [To Be Defined](#)                                   |
| Week 4           | :x:                | Carlos | [To Be Defined](#)                                   |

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

### Weeks 3 and 4
- **Tasks and Goals**: To be defined based on progress and remaining requirements.

