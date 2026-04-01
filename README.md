# Computer Club - Hands-On Physical Computing

A static educational website for a school Computer Club focused on hands-on physical computing projects. Students build real-world IoT and robotics projects using microcontrollers (Micro:bit, ESP32, Raspberry Pi), sensors, motors, wireless communication, and solar power.

## Project Strands

The club is organised around six progressive strands that groups rotate through:

| Strand | Hardware | Focus |
|--------|----------|-------|
| **MB Radio Network** | Micro:bit | Wireless sensor networks, Node-RED dashboards |
| **MB Vehicle** | Micro:bit | Motors, H-bridges, remote control |
| **ESP32 Sensing** | ESP32 | Environmental sensors, Wi-Fi, MQTT |
| **ESP32 Actuators** | ESP32 | Servos, relays, feedback loops, automation |
| **Solar Power** | ESP32 | Photovoltaic cells, charge controllers, battery management |
| **LoRa Agritech** | ESP32 + LoRa | Long-range IoT, precision agriculture |

Four **Specialist Projects** (Air Quality, Heart Rate, UV Exposure, Water Quality) are available for groups who complete the core strands.

## Programming Tools

- **FlowCode** — A visual node-based logic designer that outputs pseudocode, Python, or MicroPython. Students design their program logic here before touching hardware.
- **ArduinoFlow** — A hardware block designer with board pin diagrams that generates Arduino C code. Maps FlowCode logic onto real GPIO pins, sensors, and motors.

## Teaching Approach

- **Logic before syntax** — Students design flowcharts before writing any code.
- **Scaffolding ladder** — Five levels from flowchart design through blocks, reading code, modifying code, to independent text coding.
- **Rotation model** — Groups cycle through strands and teach the next cohort ("baton pass").

## Site Structure

```
index.html                  Landing page and quick links
strands/
  mb-radio.html             Micro:bit Radio Network strand
  mb-vehicle.html           Micro:bit Vehicle strand
  esp32-sensing.html        ESP32 Sensing strand
  esp32-actuators.html      ESP32 Actuators strand
  solar-power.html          Solar Power strand
  lora-agritech.html        LoRa Agritech strand
cross-curricular.html       Links to Science, Maths, Geography, DT, English, Art
specialist-projects.html    Advanced projects for experienced groups
teaching-approach.html      Pedagogical framework and session structure
project-card.html           Digital portfolio card builder (localStorage)
flowcharts.html             FlowCode visual programming tool
arduinoIDE.html             ArduinoFlow hardware code generator
css/
  styles.css                Site-wide styles and design system
```

## Tech Stack

Plain **HTML5**, **CSS3**, and **vanilla JavaScript** — no frameworks or build tools. The site runs entirely in the browser with no server-side dependencies. Project cards are stored in `localStorage`.

## Running Locally

Open `index.html` in a browser. No build step required.
