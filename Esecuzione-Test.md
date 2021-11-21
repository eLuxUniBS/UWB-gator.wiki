# Architettura

## Tag Master 1

### file di comodo `launcher.sh`

Crea un file `launcher.sh` contenente le seguenti istruzioni

```bash
#!/usr/bin/bash

cd /home/pi/UWB-gator

/home/pi/env_uwbgator/bin/python3 -m agent_py --mode pub_raspi_gpio -wb 0 -wa 0.1 -sp /dev/serial/by-id/usb-SEGGER_J-Link_000760029246-if00 -si tm_one -st 1
```