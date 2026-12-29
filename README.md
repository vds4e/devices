# VDS4E device models

Start with a package that uses the same Linux interface as your application.

| Example | What to try |
| --- | --- |
| [AT24C256](atmel-at24c256/) | Read and write EEPROM data over I²C. |
| [MT25QL256](micron-mt25ql256aba8esf-0sit/) | Read a JEDEC ID over SPI. |
| [UART responder](generic-uart-responder/) | Send a request through a Linux PTY. |
| [BME280](bosch-bme280/) | Read calibration and measurement data, and inject a bus error. |
| [I²C sensor](i2c-sensor-drdy/) | Set the data-ready bit, then read the sample. |

This repository is a copy of [`device-models/examples`](https://github.com/vds4e/vds4e/tree/main/device-models/examples) in the core repository; report problems and contribute there. Use the matching release tag when reproducing a test.

From this repository root, with the VDS4E CLI installed, validate a package before editing its model.

```bash
vds-cli device-package validate ./atmel-at24c256
```

Start with `device-package.yaml` for package metadata and file references. Look under `model/` for device behavior. The available scenarios and documentation vary by package.

The repository uses the Apache License 2.0. Each manifest names the license of its package; datasheet-derived packages say so.
