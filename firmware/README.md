# Firmware Files

Put the compiled ESP32 firmware binary in this folder with this exact name:

```text
simple_ota_v3.bin
```

Keep `version.txt` newer than the version inside the ESP32 sketch.

Current ESP32 sketch version:

```text
1.0.2
```

Example update version:

```text
1.0.3
```

In Arduino IDE, after compiling/exporting the binary, copy the generated `.bin` file here and rename it to:

```text
simple_ota_v3.bin
```
