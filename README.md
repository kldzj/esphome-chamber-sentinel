# Chamber Sentinel

An ESPHome-based air quality monitor with automatic fan control, designed for 3D printer enclosures (particularly Bambu Lab P1/X1 printers).

## Features

- **VOC Monitoring** - Supports SGP40 or ENS160 air quality sensors
- **Temperature & Humidity** - BME280 sensor for environmental monitoring
- **Automatic Fan Control** - PWM fan control with configurable VOC/AQI thresholds
- **Home Assistant Integration** - Native API integration with auto-discovery
- **Web Interface** - Built-in configuration portal
- **OTA Updates** - Over-the-air firmware updates

## Hardware

This project is designed to work with the Chamber Sentinel hardware:

🔗 **MakerWorld Project**: [Chamber Sentinel on MakerWorld](https://makerworld.com/de/models/1906907-chamber-sentinel-smart-voc-fan-mod-p1-x1#profileId-2044388)

### Supported Boards

- ESP32-C3 Super Mini
- ESP32-S3 Super Mini

### Supported Sensors

- **SGP40** - VOC Index sensor (0-500 scale)
- **ENS160** - AQI/TVOC/eCO2 sensor (1-5 AQI scale)
- **BME280** - Temperature, humidity, and pressure

## Installing the Firmware

### Option 1: Web Flasher (Easiest)

Flash prebuilt firmware directly from your browser:

🔗 **Web Flasher**: [flash.kolo.design/chamber-sentinel](https://flash.kolo.design/chamber-sentinel)


### Option 2: Build from Source

The configuration is split into modular YAML files that need to be merged before compiling with ESPHome.

#### Configuration Structure

```
configs/
├── base.yaml                    # Core configuration (sensors, fan control, etc.)
├── secrets.yaml.example         # Template for credentials
├── boards/
│   ├── esp32-c3-super-mini.yaml # ESP32-C3 pin definitions
│   └── esp32-s3-super-mini.yaml # ESP32-S3 pin definitions
└── variants/
    ├── sgp40.yaml               # SGP40 VOC sensor configuration
    └── ens160.yaml              # ENS160 AQI sensor configuration
```

#### Build Steps

1. **Create your secrets file**
   
   Copy the example secrets file and fill in your credentials:
   ```bash
   cp configs/secrets.yaml.example configs/secrets.yaml
   ```

2. **Create a merged configuration file**
   
   Create a new YAML file that imports the required configurations using ESPHome's `packages` feature:

   ```yaml
   # chamber-sentinel.yaml
   packages:
     secrets: !include configs/secrets.yaml
     board: !include configs/boards/esp32-c3-super-mini.yaml  # or esp32-s3
     base: !include configs/base.yaml
     sensor: !include configs/variants/sgp40.yaml  # or ens160.yaml
   ```

3. **Compile and flash**
   
   ```bash
   esphome compile chamber-sentinel.yaml
   esphome upload chamber-sentinel.yaml
   ```

### Configuration Options

The following parameters can be adjusted via Home Assistant or the web interface:

| Setting | Description | Default |
|---------|-------------|---------|
| VOC Min Threshold | VOC level where fan starts | 100 |
| VOC Max Threshold | VOC level for full speed | 200 |
| Min Fan Speed | Minimum fan speed (%) | 75 |
| Max Fan Speed | Maximum fan speed (%) | 100 |
| Fan Control Enabled | Master on/off for fan control | On |
| VOC Auto Control | Enable automatic VOC-based control | On |
| Manual Override | Force fan to max speed | Off |

## License

MIT License
