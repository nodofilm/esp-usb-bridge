# ESP-Prog-2 for NODO Staff

The NODO Staff profile omits the UF2 USB drive. It keeps CDC UART, JTAG,
the ESP-Prog-2 USB vendor and product IDs, and hardware BOOT recovery.
It reports the product name NODO PROGRAMMER. USB device revision `0x9001`
identifies the first NODO profile. Its upstream base is ESP USB Bridge
v1.2.1, which includes Espressif's target reset-release fix.

Use ESP-IDF v5.4 and an ESP32-S3 toolchain. Use a clean build configuration
so an existing sdkconfig cannot override the Staff defaults. If reproducing
a published image, restore its accompanying dependencies.lock before building.

```sh
. /path/to/esp-idf/export.sh
export SDKCONFIG_DEFAULTS="sdkconfig.defaults.esp_prog2;sdkconfig.defaults.esp32s3;sdkconfig.defaults.nodo_staff"
idf.py -D PROJECT_VER=nodo-staff-1.0.0 -D SDKCONFIG=build/sdkconfig build
idf.py -D PROJECT_VER=nodo-staff-1.0.0 -D SDKCONFIG=build/sdkconfig merge-bin -o esp-prog2.bin
```

The release image is `build/esp-prog2.bin`. The Staff updater installs the
merged image on the programmer's own ESP32-S3 from ROM download mode.
Keep the target AUX cable disconnected while updating the programmer.
