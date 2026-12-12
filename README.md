# AquaSense

AquaSense is an automated plant-watering system that monitors soil moisture and waters plants when needed. Using a BBC micro:bit, a moisture sensor, and a water pump, AquaSense helps maintain healthy soil moisture while reducing unnecessary water usage.

Designed for hobbyist gardeners and plant enthusiasts, AquaSense makes gardening easier and more accessible. AquaSense helps hobbyists spend less time worrying about watering and more time enjoying their plants.

Developed for **HackPeel**.

## Features

- Automatic plant watering based on soil moisture.
- Multiple sensor readings to improve accuracy.
- Moisture percentage calculation.
- Adjustable watering thresholds.
- Controlled watering cycles.
- Wireless data transmission using micro:bit radio.
- LED moisture level display.

## Hardware

| Component | Quantity |
|---|---:|
| BBC micro:bit | 1 |
| Soil moisture sensor | 1 |
| Mini water pump | 1 |
| MOSFET / transistor driver | 1 |
| External power supply | 1 |
| Connecting wires | As required |
| Water tubing and reservoir | 1 |

## Pin Configuration

| Component | micro:bit Pin |
|---|---|
| Moisture sensor signal | P0 |
| Moisture sensor power | P1 |
| Pump driver control | P2 |

**Note:** The water pump requires an external power supply and an appropriate driver circuit. Never connect the pump directly to a micro:bit pin.

## How It Works

1. The moisture sensor measures the soil's moisture level.
2. The micro:bit averages multiple readings to reduce sensor noise.
3. The readings are converted into a moisture percentage.
4. When moisture drops below the set threshold, the pump activates.
5. The system waits for the water to soak into the soil.
6. Moisture is measured again to determine whether more water is needed.

## Configuration

The following settings can be adjusted in `main.py`:

| Setting | Default |
|---|---:|
| Dry soil reading | 850 |
| Wet soil reading | 350 |
| Dry threshold | 30% |
| Target moisture | 45% |
| Watering duration | 1.5 seconds |
| Soak time | 15 seconds |
| Maximum watering cycles | 2 |
| Watering cooldown | 60 seconds |

*Sensor readings should be calibrated for your specific moisture sensor and soil conditions.*

## Software

- **Language:** MicroPython
- **Platform:** BBC micro:bit
- **Editor:** [MicroPython Editor](https://python.microbit.org/)

## Setup

1. Clone or download this repository.
2. Open `main.py` in the [MicroPython Editor](https://python.microbit.org/).
3. Connect your micro:bit through USB.
4. Flash the program onto the micro:bit.
5. Connect the hardware according to the pin configuration.
6. Calibrate the moisture sensor and test the watering system.

## Future Improvements

- Live moisture monitoring dashboard.
- Water usage tracking.
- Support for multiple plants.
- Improved sensor calibration.
- Historical moisture data.

---

Developed for **HackPeel**.
