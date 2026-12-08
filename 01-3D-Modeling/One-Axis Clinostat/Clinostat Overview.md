# One-Axis Clinostat for Microgravity Simulation

**Undergraduate thesis · BS Aerospace Engineering · Ateneo de Davao University · 2026**
Cesar David M. Montalvo and Marie Francess F. Urgel · Adviser: Dr. Rogel Mari Sese

Access to spaceflight research is limited in the Philippines. We designed and built a ground-based clinostat that slowly rotates plants 
so the direction of gravity averages out over time, then tested it by growing radish microgreens.

## What We Built

- **Mechanical:** welded steel frame, hexagonal rotating chamber, and geared NEMA 23 stepper drive
- **Electronics:** NodeMCU ESP8266 and Arduino with a web dashboard and SD data logging
- **Plant support:** automated 16/8-hour LED lighting, passive wick watering, and temperature and humidity monitoring

## How We Tested It

1. Measured time-averaged simulated microgravity (taSMG) with an ADXL345 accelerometer at seven speeds (0.3–3.0 RPM)
2. Used 4th-order polynomial regression (R² = 0.998) to find the optimal speed
3. Grew radish microgreens for 7 days on the clinostat and in a stationary 1 g control

## Key Results

The optimal speed was about **1.3 RPM**, with a measured taSMG of **0.019 g**.

| Mean length | Control (1 g) | Clinostat | Change |
|---|---|---|---|
| Shoot | 54.19 mm | 36.89 mm | **−31.9%** |
| Root | 27.09 mm | 19.95 mm | **−26.4%** |

Both differences were statistically significant (Welch's t-test, p < 0.001). Clinostat plants also showed root coiling and growth in multiple directions.

*Note: a clinostat simulates microgravity and does not reproduce true spaceflight conditions. The plant results come from one experimental run.*

## Tools and Skills

SOLIDWORKS · Mechanical fabrication · Embedded C++ (Arduino, ESP8266) · Sensor calibration · Regression and statistical analysis · ImageJ

## Gallery
![One-Axis Clinostat 3D-Model](ClinostatPicture.PNG)
![One-Axis Clinostat Drawing](ClinostatDWG.PNG)
![One-Axis Clinostat Fabricated](One-AxisClinostatFabri.png)

