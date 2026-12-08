# Model Rocket Payload: Imaging and GPS Telemetry

An academic project where I led the payload subsystem and designed and built a payload for a model rocket.

## Mission

Create a compact, lightweight payload that is located within the nose cone of the rocket and reliably collects images and GPS telemetry during ascent, with built-in redundancy to safeguard mission success.

## System Overview

| Part | Details |
|---|---|
| Flight computer | STM32F411 Black Pill |
| Camera | ESP32-CAM with OV2640 |
| GPS | NEO-M8N module |
| Telemetry | Ebyte E32T20D LoRa module |
| Power | 3.7 V, 2000 mAh LiPo battery |
| Structure | 3D-printed PETG |

## My Role

**Payload Subsystem Lead**

- Designed the structure and component layout to make the most of a 5 × 11 cm payload space
- Monitored the subsystem's progress and reported to the project leader and course professors

## Results

- The camera captured and stored images at 10 fps
- The payload provided a working backup GPS for the rocket
- The system did not interfere with the avionics subsystem's communications

## What I Learned

- **Redesign the supports:** the structure, especially the PCBs that mount and support the components, needs a full redesign
- **Choose smaller components:** space inside the payload is very limited

## Gallery
![Payload 3D - Model](AssemblyPayload.PNG)
![Payload Drawing](PayloadDWG.PNG)
![Payload Fabricated](Fabricated.png)
![Rocket](RocketProject.png)
