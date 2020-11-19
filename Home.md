![Oxinode Banner](https://user-images.githubusercontent.com/51343893/99599291-47c8df00-29b8-11eb-9485-ace8ebf45acf.png)

## Subject
The Oxinode is a Secure Remote Control System for Oxygen and Pulse levels which has been developed by integrating an [ESP32-38PINOUT](https://github.com/Agro-iot/iot2tangle.oxinode/wiki/Architecture#esp32), a [MAX30102](https://github.com/Agro-iot/iot2tangle.oxinode/wiki/Architecture#max30102), a [3D Printed Case](https://www.thingiverse.com/thing:4658384), and the [Oxinode version]() of the [iot2tangle stack](https://github.com/iot2tangle).

## Standards
For this project we used [I2T Standard](https://github.com/Agro-iot/iot2tangle.oxinode/wiki/Architecture#esp32), [IOTA Streams Framework](https://www.iota.org/solutions/streams), and [ESP-IDF Standard](https://docs.espressif.com/projects/esp-idf/en/stable/get-started/).

## Overview and Background
The Oxinode sends Pulse and Oxygen data to the [tangle](https://blog.iota.org/the-tangle-an-illustrated-introduction-4d5eae6fe8d4!), through the IoTStack, and allows the **commercialization** of the data value. Also, it is a quick mechanism to detect possible symptoms of COVID19, and a potential tool for physicians to take Oxygen and Pulse measurements that they can relay on.

### Potential
The same principle could be applied with wearable technologies (i.e. Smartwatch) adding other sensors such GPS and temperature to have the full picture of the end user's physical activity. Thanks to IOTA Streams Framework the user is always in control of its own data, and can profit from it by deciding who and when others are accessing the produced data.

### Future Challenges
Reduce the size of the prototype to a wearable device, or reuse available hardaware for smartwatches and develop the applications to read sensor data and send it to the tangle. In this case the most likely mechanism would be through LTE.

## Implementation Plan
### A. Purchase required Hardware:
1.  ESP32-38PINOUT
2. MAX30102 - MH-ET LIVE
3. SSD1306 OLED Display 128x64 Pixel 0.96 inch - I2C Bus for ESP32
4. 1200mAh 3.7V Li-Poly Battery with JST-PH Cable
5. Vertical Slide Switch SPDT 1P2T with 3 Pins PCB Panel
6. TP4056 Micro 5V 1A USB 18650 - Lithium Battery Charging Board Charger Module 
### B. Printout 3D components:
* Oxinode Case
### C. Review Architecture Diagram
* Architecture Diagram
### D. Connect the Circuits

### E. Set up development environment
1. Set up Virtual Machine for Oxinode Server 
2. Ubuntu Server 20.04 LTS. 
3. Install IOTA Hornet
4. Install Keepy along side IOTA Hornet
5. Install Stream-Gateway-HTTP
6. Install Oxinode Web Application
7. Install ESP32 Repositories and IoTSensor Stack
8. Setup the Oxinode Client (Streams-Subscriber) for remote reading from the tangle.
### F. Turn on the components
1. Start Stream-Gateway 
2. Start Keepy
3. Start Oxinode
4. Start IOTA Hornet
5. Start Oxinode Web Application




