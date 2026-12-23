# haier-monoblok-modbus
Script for monitoring modbus communication between Haier AU082FYCRA(HW)  -  Haier YR-E27 for  ESP32 that listens modbus via RS485 M5Stack


Cudos to [HaierPi](https://github.com/ktostam/HaierPi) that did outstanding work regarding Haier heat pump and its internals. It inspired me and has been
an initial source of knowledge especially deciphering modbus communication, registers, etc.


This code has been used for fun only, use this code at your own risk, but messing with pump modbus communication may / will violate  void your warranty.

## Configuration (`secrets.yaml`)

Create a `secrets.yaml` file next to `haier-modbus.yaml` (never commit it):

```yaml
wifi_ssid_preferred: "..."
wifi_password_preferred: "..."
wifi_ssid_backup: "..."
wifi_password_backup: "..."
ota_password: "..."
api_encryption_key: "..."
```

The ESP connects to the **preferred network** first and falls back to the **backup network**. ESPHome applies network priority only while connecting, so once an hour (`wifi_preferred_check_interval`) the ESP checks which network it is on and, if it is not the preferred one, reconnects (a few seconds without data).

Only one network? Set it as preferred and remove the backup entry from the `wifi:` section.

**Upgrading:** the former `wifi_ssid` / `wifi_password` secrets were replaced by the names above.
