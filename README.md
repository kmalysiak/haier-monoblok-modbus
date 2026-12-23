# haier-monoblok-modbus
Script for monitoring modbus communication between Haier AU082FYCRA(HW)  -  Haier YR-E27 for  ESP32 that listens modbus via RS485 M5Stack


Cudos to [HaierPi](https://github.com/ktostam/HaierPi) that did outstanding work regarding Haier heat pump and its internals. It inspired me and has been
an initial source of knowledge especially deciphering modbus communication, registers, etc.


This code has been used for fun only, use this code at your own risk, but messing with pump modbus communication may / will violate  void your warranty.

## How it works

The YR-E27 wired controller and the heat pump talk **Modbus RTU over RS485**. The controller is the master: it polls the pump (slave address `17` / `0x11`, function `0x03`) roughly every 0.34 s. This project adds a third, **listen-only** device to the same two wires. It never sends anything, so the controller keeps working as before.

```
 Haier AU082FYCRA  <======= RS485 A/B, Modbus RTU =======>  YR-E27 controller
     (slave 17)                     |                            (master)
                                    | A, B  (short stub, no terminator)
                                    v
                     isolated RS485 -> UART converter
                                    |
                                    | RX only (3.3 V logic)
                                    v
                          ESP32 GPIO16, ESPHome
                                    |
                                    | Wi-Fi, encrypted native API
                                    v
                             Home Assistant
```

The firmware:

1. Reads raw bytes from the UART every 20 ms into a buffer.
2. Looks for a controller request (`11 03 ...`) with a valid CRC16.
3. Finds the matching reply and accepts it only if the function code, byte count and CRC16 all agree. Modbus exceptions are recognised too.
4. Decodes the registers and publishes them to Home Assistant (every 2 s for states, every 10 s for measured values).

Register blocks decoded:

| Start register | Registers | Examples |
|---|---|---|
| 101 | 6 | temperature setpoints, DHW state |
| 141 | 16 | mode, operating status, water and DHW tank temperatures, backup heater, defrost, circulation pump |
| 201 | 1 | energy mode |
| 241 | 22 | error code, outdoor temperature, compressor, EEV, pressures, refrigerant temperatures |

## Hardware

| Part | Notes |
|---|---|
| ESP32 board (classic ESP32, 4 MB flash) | any board that exposes GPIO16 and GPIO17 |
| RS485 to UART converter, **galvanically isolated**, 3.3 V logic | an M5Stack unit is used here; the M5Stack Isolated RS485 Unit (U094) is a suitable model |
| 5 V USB power supply | power the ESP32 separately, not from the heat pump |
| 2 LEDs with series resistors (optional) | bus activity and Wi-Fi status |

### Wiring

| ESP32 | Connects to |
|---|---|
| GPIO16 (RX) | converter output (data received from the bus) |
| GPIO17 (TX) | **leave unconnected** |
| 5V / GND | converter supply (check what your converter needs) |
| GPIO4 | LED: Modbus activity (optional) |
| GPIO18 | LED: Wi-Fi connected (optional) |

On the bus side, connect converter `A` and `B` in parallel with the `A` and `B` lines between the pump and the YR-E27.

UART settings: **9600 baud, 8 data bits, even parity, 1 stop bit (8E1)**.

### Good to know

- **Leave TX unconnected.** This is what guarantees that the sniffer cannot transmit on the bus and disturb the pump.
- **Use an isolated converter.** It keeps the pump electronics and the ESP32 power supply electrically separate.
- **Do not add a 120 ohm terminator.** The sniffer is only a short stub on an existing bus.
- **The ESP32 is not 5 V tolerant.** Check that the converter output idles at about 3.3 V before connecting it to GPIO16.
- **No valid frames?** Swap `A` and `B` first; labelling differs between manufacturers. Then check the parity setting.
- Switch off the power to the heat pump before opening it or touching its wiring. If you are not qualified, ask an electrician.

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

`api_encryption_key` is a random 32-byte key in base64. You can generate one with:

```
python -c "import base64, os; print(base64.b64encode(os.urandom(32)).decode())"
```

## Platform

- **Firmware:** [ESPHome](https://esphome.io/) with the ESP-IDF framework, running on an ESP32. Everything is in one file, `haier-modbus.yaml`: configuration plus short C++ lambdas.
- **Data goes to:** [Home Assistant](https://www.home-assistant.io/) through the encrypted ESPHome native API. No cloud and no MQTT broker.
- **Tested with:** ESPHome 2026.8.2 and ESP-IDF 5.5.5. ESPHome 2026.3 or newer is required.

## Build and flash

You can use the ESPHome Device Builder add-on in Home Assistant, or the command line as below.

1. Install ESPHome. Version 2026.8 needs Python 3.12 to 3.14:

   ```
   python -m venv venv
   venv/bin/pip install esphome          # Linux / macOS
   venv\Scripts\pip install esphome      # Windows
   ```

   Activate the environment before the next steps: `source venv/bin/activate` (Linux / macOS) or `venv\Scripts\activate` (Windows).

2. Create `secrets.yaml` as described above, then check and compile. The first build downloads the toolchain and takes much longer than later ones:

   ```
   esphome config haier-modbus.yaml
   esphome compile haier-modbus.yaml
   ```

   `esphome config` may print your secrets, so do not paste its output in public.

3. **First flash: over USB.** Connect the ESP32 to the computer and choose its serial port:

   ```
   esphome upload haier-modbus.yaml
   ```

   If the upload does not start, hold the BOOT button on the board while it is connecting.

4. **Later updates: over Wi-Fi (OTA).** Use the IP address of your ESP32:

   ```
   esphome compile haier-modbus.yaml
   esphome upload haier-modbus.yaml --device <IP address>
   ```

5. Check that it works:

   ```
   esphome logs haier-modbus.yaml --device <IP address>
   ```

6. In Home Assistant open **Settings > Devices & services**. The device is usually discovered automatically; otherwise add the **ESPHome** integration with the IP address. Enter `api_encryption_key` when asked.

**Windows:** use PowerShell or cmd, not Git Bash. With Git Bash the build and the upload looked successful, but the ESP32 kept running the old firmware.

## Disclaimer

**You do this at your own risk.** Working with electronics and connecting anything to a heat pump can void your warranty, damage the equipment, or injure you: there is mains voltage inside. The setup described here works fine for the author, but that is no guarantee it will work or be safe in your installation. The author accepts no responsibility for any damage, injury or loss of warranty. If in doubt, ask a qualified electrician or the heat pump service.
