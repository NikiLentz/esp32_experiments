# ESP32 Blink

Simple ESP32 blink project with LVGL and SSD1306 display support.

## Prerequisites

- ESP-IDF v5.0 or later
- ESP-IDF environment configured and sourced

## Build Process

### Configure the project

```bash
idf.py menuconfig
```

### Build the project

```bash
idf.py build
```

### Flash to device

```bash
idf.py flash
```

### Monitor output

```bash
idf.py monitor
```

To exit the monitor, press `Ctrl+]`.

### Flash and monitor (combined)

```bash
idf.py flash monitor
```

## Clean build

To clean the build directory:

```bash
idf.py fullclean
```

## Dependencies

Dependencies are managed automatically via `idf_component.yml`:
- LVGL (graphics library)
- espressif/ssd1306 (display driver)
