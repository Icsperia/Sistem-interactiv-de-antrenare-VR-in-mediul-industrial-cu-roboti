# Virtual Reality Digital Twin for a 4-DOF Robot

An immersive VR interface for operating, monitoring, and training on a 4-DOF industrial robotic arm in real time. The project bridges spatial computing and industrial automation by pairing a high-fidelity Unity simulation with a lightweight MQTT messaging layer, so a virtual robot in VR and its physical counterpart stay continuously in sync.

## Demo


https://github.com/user-attachments/assets/f047009f-6369-417f-b3d0-efc79b66793f






## Overview

Operators put on a headset, step into a 3D replica of the robot's workspace, and control the real arm using VR controllers. Every joint movement is streamed to the physical robot over MQTT, and the robot's real-world state is streamed back into the simulation — giving a continuous, bidirectional feedback loop between the physical and digital robot. This makes it possible to train on machine operation and safety procedures without any risk to hardware, operators, or the surrounding environment.

## Key Features

- **Real-Time Bidirectional Feedback** — joint angles and tool state flow continuously between the physical robot and its virtual twin, so either side reflects the other within milliseconds.
- **Lightweight IoT Messaging** — an MQTT broker (Mosquitto) handles all communication, giving an event-driven, low-latency channel instead of constant polling.
- **Inverse Kinematics-Driven Control** — VR controller movement is translated into target end-effector positions and solved into joint angles in Unity.
- **High-Fidelity Mechanical Simulation** — the robot's 3D model was built in Autodesk Fusion 360, exported as a URDF file, and imported directly into Unity so the Digital Twin matches the physical arm's real joint constraints and range of motion.
- **Hands-On Training Scenarios** — a guided, step-by-step tutorial mode lets new operators learn machine operation inside VR before ever touching the physical hardware.
- **Live Camera Feed in VR** — a physical camera feed is rendered inside the headset so operators can see the real workspace alongside the simulated one.
- **Vacuum End-Effector Control** — a vacuum suction nozzle on the physical arm lets the robot pick up and manipulate objects, controllable from within the VR scene.

## Architecture

<img width="1042" height="522" alt="Screenshot 2026-08-06 170016" src="https://github.com/user-attachments/assets/8f593629-efd8-4d99-8785-d57bb9691d9f" />


**Data flow in short:**
1. The operator, wearing a Meta Quest 3S headset connected to Unity via the XR Interaction Toolkit, interacts with the Digital Twin — a 3D arm model built in Fusion 360 and imported into Unity as a URDF file, driven by property and control scripts.
2. Unity's connectivity scripts parse the resulting control/action data, serialize it into packets, and publish it to the MQTT broker; a separate script keeps Unity subscribed to feedback topics.
3. The ESP32 firmware on the physical robot subscribes to the broker, and its own connectivity/control scripts drive the lateral and internal motors via PWM and serial, and actuate the vacuum suction end-effector used to manipulate objects.
4. The ESP32 publishes state feedback back to the broker, which Unity consumes to update the Digital Twin scene — closing the loop between the physical and virtual robot.

## Tech Stack

| Layer | Tools |
|---|---|
| VR Hardware | Meta Quest 3S |
| Simulation & VR | Unity 3D, C#, XR Interaction Toolkit |
| CAD & 3D Modeling | Autodesk Fusion 360, exported as URDF and imported into Unity |
| Messaging / IoT | MQTT protocol, Mosquitto broker |
| Robot Firmware | MicroPython on ESP32 |
| Hardware Interfacing | Python (Paho-MQTT), serial communication, PWM motor control |
| End Effector | Vacuum suction nozzle for object manipulation |

## Project Structure

```
├── Robot Scripts/                       # Unity project scripts
│   ├── IK Scripts/                      # Inverse kinematics for arm targeting
│   ├── XR Controls Scripts/             # VR controller input & interaction
│   ├── Camera Scripts/                  # Live camera feed rendering in VR
│   ├── Robot Properties and Constraints Scripts/  # Per-joint limits & properties
│   └── MiniTutorial/                    # Guided in-VR training scenario
│
├── Robot Firmware/                      # ESP32 MicroPython control code
│   ├── main.py                          # Main control loop
│   ├── RobotControl.py                  # Action sequences & threaded execution
│   ├── esp32MqttHandler.py              # MQTT subscribe/publish handling
│   ├── connectToWifiEsp32.py            # WiFi connection
│   └── ...                              # Servo, sensor, and peripheral drivers
│
└── README.md
```

> *Note: rename the firmware folder to reflect what it actually contains (this is MicroPython/MQTT, not ROS2) if it's currently named otherwise in your repo.*

## Getting Started

### Prerequisites
- Unity 2021 LTS or later, with the XR Interaction Toolkit package
- A compatible VR headset (e.g. Meta Quest, Valve Index) and its Unity SDK
- An MQTT broker — either self-hosted [Mosquitto](https://mosquitto.org/) or a cloud broker
- ESP32 microcontroller flashed with MicroPython
- Python 3.9+ with `paho-mqtt` for any host-side bridging scripts

### Setup

1. **Clone the repo**
   ```bash
   git clone https://github.com/Icsperia/Virtual-Reality-Digital-Twin-for-a-4-DOF-Robot.git
   ```

2. **Unity simulation**
   - Open the project folder in Unity Hub.
   - Install the XR Interaction Toolkit and any headset-specific SDK via Package Manager.
   - Open the main scene and press Play to test in-editor, or build to your headset.

3. **MQTT broker**
   - Run Mosquitto locally, or point to your existing broker.
   - Update the broker address/port in Unity's MQTT client config and in `esp32MqttHandler.py`.

4. **Robot firmware**
   - Flash MicroPython onto the ESP32.
   - Copy the firmware scripts onto the board.
   - Create a `config.py` (gitignored) with your WiFi and MQTT credentials:
     ```python
     WIFI_SSID = "your-network"
     WIFI_PASSWORD = "your-password"
     MQTT_SERVER = "your-broker-address"
     MQTT_PORT = 1883
     ```
   - Update `main.py` to import from `config.py` instead of hardcoded values.

5. **Run**
   - Power on the physical arm and ESP32.
   - Put on the headset and start the Unity scene — controller movement should now drive the physical robot, with live feedback synced back into VR.

## Known Limitations & Future Work

- Feedback loop latency depends on broker location/network — a local broker minimizes lag versus a cloud-hosted one.
- Currently supports a single 4-DOF arm configuration; joint constraint scripts would need adjustment for other robot geometries.
- No persistent logging/analytics of training sessions yet — a natural next step for an operator-training use case.
- Collision detection between the virtual model and real-world obstacles is not yet implemented.



