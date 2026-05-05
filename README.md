# ESP32 OTA Firmware Repository

This folder is prepared for the GitHub repository:

https://github.com/AnusornRMUTL/ESP32_OTA

Upload the contents of this folder to the root of that repository.

Required GitHub structure:

```text
ESP32_OTA/
└── firmware/
    ├── version.txt
    └── simple_ota_v3.bin
```

The ESP32 sketch checks:

```text
https://raw.githubusercontent.com/AnusornRMUTL/ESP32_OTA/main/firmware/version.txt
```

If the version is newer than the firmware currently running on the ESP32, it downloads:

```text
https://raw.githubusercontent.com/AnusornRMUTL/ESP32_OTA/main/firmware/simple_ota_v3.bin
```

Do not upload a dummy `.bin` file. Use the real compiled firmware binary from Arduino IDE.
