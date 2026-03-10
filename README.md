# Smart Office IoT Simulation

[![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-v8.2-blue?style=for-the-badge&logo=cisco)](#)
[![IoT](https://img.shields.io/badge/IoT-Simulation-green?style=for-the-badge)](#)
[![Networking](https://img.shields.io/badge/Networking-Infrastructure-darkred?style=for-the-badge)](#)

## Table of Contents
- [About the Project](#about-the-project)
  - [Core Objectives](#core-objectives)
  - [Technology Stack \& Tools](#technology-stack--tools)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Running the Simulation](#running-the-simulation)
- [Architecture \& Infrastructure](#architecture--infrastructure)
  - [Functional Zones](#functional-zones)
  - [Network Topology](#network-topology)
  - [Device Connectivity Matrix](#device-connectivity-matrix)
- [Implementation Details](#implementation-details)
  - [IoT Server Setup \& Automation Protocols](#iot-server-setup--automation-protocols)
  - [Microcontroller (MCU) Edge Computing](#microcontroller-mcu-edge-computing)
- [Operational Scenarios](#operational-scenarios)
- [Repository Structure](#repository-structure)
- [Contributors](#contributors)
- [Acknowledgments](#acknowledgments)

## About the Project
This project focuses on the design and simulation of an intelligent office environment utilizing Cisco Packet Tracer. Realized as part of an academic IoT module at the National School of Arts and Crafts (ENSAM) - Meknes, the simulation comprehensively demonstrates the integration of network devices, physical sensors, and automated control systems to establish a workspace optimized for functional efficiency, safety, and occupant comfort.

### Core Objectives
- **Automation**: Substantially reducing manual intervention for standard infrastructure operations such as lighting and ambient temperature control.
- **Security**: Implementing robust, granular access control for restricted areas using secure RFID technology.
- **Safety**: Deploying a highly responsive fire detection mechanism capable of autonomously triggering specific countermeasures.
- **Energy Efficiency**: Utilizing presence and motion sensors to ensure energy-intensive resources (lighting, ventilation) are heavily optimized based on real-time occupancy.

### Technology Stack & Tools
- **Simulation Platform**: Cisco Packet Tracer v8.2
- **Programming Languages**: Python / JavaScript for Microcontroller Unit (MCU) edge computing logic.
- **Networking Protocols & Topologies**: TCP/IP, DHCP, Wireless Networking (WPA2-PSK), Logical VLAN simulation via Gateway Separation.

### Project Resources
Due to GitHub repository constraints, the core project files are hosted externally on Google Drive:
- 📄 **[Detailed Project Report (.pdf)](https://drive.google.com/file/d/1F-gdvGAn0QKd_vQkqJhcxcT7eiynRMCf/view?usp=sharing)**
- ⚙️ **[Packet Tracer Simulation (.pkt)](https://drive.google.com/file/d/1l8iHlsB9Nj14X5dfKWhWYdHEokd45XoS/view?usp=sharing)**

## Getting Started

### Prerequisites
To run this simulation, you will need the following installed on your local machine:
- **Cisco Packet Tracer**: Version 8.2 or higher.

### Running the Simulation
1. Clone the repository to your local machine:
   ```bash
   git clone https://github.com/badr-laklach/IoT_Smart_Office_Packet_Tracer_Sim.git
   ```
2. Download the simulation file `Smart Office.pkt` from **[Google Drive](https://drive.google.com/file/d/1l8iHlsB9Nj14X5dfKWhWYdHEokd45XoS/view?usp=sharing)**.
3. Place the downloaded `.pkt` file into the `simulation/` directory.
4. Open the `Smart Office.pkt` file using Cisco Packet Tracer.
4. Allow a few moments for the simulated network devices to boot and the STP (Spanning Tree Protocol) ports to turn green.
5. You can now interact with the simulation, trigger sensors via `Alt + Click` (e.g., motion detectors, smoke detectors), and view the centralized IoT Server configurations from the Admin PC (`192.168.1.100`).

## Architecture & Infrastructure

### Functional Zones
The Smart Office architecture is meticulously divided into specialized functional zones, each provisioned with purpose-built IoT devices:

- **Entrance**: Regulates core ingress, featuring a main access door coupled with RFID readers for authenticated staff entry.
- **Director Room**: A highly secure environment requiring strict authorization. Integrates a personalized HVAC setup, discrete lighting automation, and dedicated localized fire safety sensors managed by a specialized edge MCU.
- **Conference Rooms (x3)**: Optimized for meetings, featuring integrated climate control and continuous fire monitoring systems supervised by a dedicated zone gateway.
- **Work Area**: The central operational hub. Provisioned with advanced centralized HVAC (Heating and Cooling), smart lighting triggered by persistent presence, and environmental parameter sensors.
- **Break Areas & Hygiene**: Consists of a Main Break Area, Mini Break rooms, and Toilets. Focuses on occupant comfort and hygiene, integrating automated ventilation routines and lighting mechanisms.

### Network Topology
The infrastructure is constructed hierarchically to ensure deterministic logical separation and network stability:

![Global Topology](assets/images/global%20topology%20picture%20view%20in%20packet%20tracer.png)

- **Router (Default Gateway)**: `192.168.1.1` - Acts as the core ingress/egress point, bridging the local office subnet to the simulated cloud environment.
- **Simulated Cloud**: `192.168.1.2`
- **Main Switch**: The backbone for distributing connectivity across all core infrastructure and servers.
- **IoT Server**: `192.168.1.10` (Static IP) - The centralized intelligence providing unified control and telemetry aggregation.
- **Administration PC**: `192.168.1.100` (DHCP) - Facilitates secure web access to the IoT Server for administrative monitoring and policy configuration.
- **DHCP Scope (End Devices)**: `192.168.1.100` - `192.168.1.200`.

### Device Connectivity Matrix
| Zone | Primary Gateway | Wireless Devices | Wired Connections |
|---|---|---|---|
| **Director Office** | `DLC100 Director` | Fan, RFID Reader, Door, MCU (Sensor Control) | Fire Monitor, Sprinkler (Ethernet) |
| **Conference Rooms** | `DLC100 Conf` | Fans, MCUs (per room) | Fire Sprinkler, Fire Monitor (via dedicated Switch) |
| **Work Area** | `DLC100 Work` | Furnace, Thermostat, Air Conditioner, MCUs (Lighting) | None |
| **Break/Toilets** | `DLC100 Break` | Fans (Ventilation), MCUs, Motion Sensors | Fire Sprinkler, Fire Monitor (via dedicated Switch) |

## Implementation Details

### IoT Server Setup & Automation Protocols
The central IoT Server operates as the primary logic and coordination brain of the environment.
- **Device Registration**: All remote IoT devices securely authenticate and register via `192.168.1.10` allowing extensive centralized monitoring and control.
- **Automation Logic (Conditions)**: Implements complex Boolean "If-This-Then-That" parameter-driven rules:
  - **Fire Countermeasures**: `IF Smoke Level > 0.1 THEN Turn ON Sprinkler`
  - **Thermostat Regulation**: `IF Temp < 18 THEN Turn ON Furnace`
  - **Lighting Operations**: `IF Motion NOT Detected THEN Turn Light OFF`

### Microcontroller (MCU) Edge Computing
To minimize latency and ensure highly reliable local operations, specifically requested logic layers are implemented via Python scripts directly on embedded MCUs, rather than relying solely on the central server.

*Reference Edge Logic: Motion-Activated Lighting Routine*
```python
from gpio import *
from time import *

def main():
    while True:
        # Read signal from discrete motion sensor connected to D0
        motion = digitalRead(0)
        
        if motion == HIGH:
            # Trigger corresponding LED actuator
            customWrite(1, '2')
        else:
            customWrite(1, '0')
            
        delay(1000)

if __name__ == "__main__":
    main()
```

## Operational Scenarios
The implemented programmatic logic and network architecture have been rigorously tested against strict operational workflows:

- **Scenario 1: Secure Access Control**. Validated general office ingress using standard employee RFID cards, whilst strictly verifying isolated, localized authorization for the Director's Office.
- **Scenario 2: Fire Safety Integrity**. Simulated extreme particulate (smoke) events successfully triggered the primary Fire Monitors, seamlessly and automatically deploying localized overhead Sprinkler suppression systems.
- **Scenario 3: Smart HVAC Automation**. Environmental thermostats dynamically read ambient temperatures, autonomously engaging the Furnace (Heating Mode) or Air Conditioning (Cooling Mode) across predefined, optimal temperature threshold parameters.
- **Scenario 4: Motion-Activated Illumination**. Workspace LEDs successfully initialized exclusively upon active movement detection by proximity sensors, automatically shifting to dormant states upon vacancy to ensure maximized energy conservancy.
- **Scenario 5: Smart Hygiene (Occupancy Ventilation)**. Restroom environmental subsystems engaged ceiling ventilation units reliably and strictly during active occupancy parameters.

## Repository Structure
```text
.
├── README.md                           # Comprehensive documentation
├── assets/
│   └── images/
│       └── global topology picture ... # Simulation topology diagrams
├── docs/
│   └── report_link.txt                 # Link to the detailed project report (Google Drive)
└── simulation/
    └── simulation_link.txt             # Link to the Packet Tracer topology file (Google Drive)
```

## Contributors
- **Badr LAKLACH**
- **Alae RHAZOUANI**
- **Imane AIT BOUKDIR**

## Acknowledgments
- **Mr. Brahim BAKKAS** - For supervising and providing guidance throughout this project at the National School of Arts and Crafts (ENSAM) - Meknes.
