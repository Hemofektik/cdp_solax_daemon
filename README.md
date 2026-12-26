# CDP SOLAX Daemon

This program connects to a CDP solar inverter / charger through the serial port and reads out its telemetry. A REST service is running to provide that information to a consumer such as [Home Assistant](https://www.home-assistant.io/).

## Hardware Setup

This is an example setup that this program has been developed for. 

 * Raspberry Pi 2B @ Rasbian 12
 * Altered OIKWAN Console Cable USB-C TO RJ45 (RS-232)
 * CDP ES-6548 SOLAX solar inverter / battery charger

## Building

### Installing dependencies

Run the following commands to install the dependencies.

```
sudo apt install libcpprest-dev binutils-dev cmake

cd /tmp
git clone https://github.com/gbmhunter/CppLinuxSerial.git
cd CppLinuxSerial
mkdir build
cd build
cmake -DSERIAL_BUILD_SHARED_LIBS=ON ..
make -j4
sudo make install
```

### Compiling solax daemon

```
git clone https://github.com/Hemofektik/cdp_solax_daemon.git
cd cdp_solax_daemon
mkdir build
cd build
cmake ..
make -j4
```

## Configuration

Update the REST server settings and the serial device path(s) for the CDP SOLAX UART interface in [solax.cfg](solax.cfg) (installed to `/opt/solax/solax.cfg`).

- **REST bind address (`rest.address`)**: Defaults to `"0.0.0.0"` so the daemon binds cleanly at boot even before Wi-Fi or DHCP assigns a static IP address (avoiding `bind: Cannot assign requested address` restart loops).
- **Persistent serial device paths (`serial_adapter.device_paths`)**: When running multiple USB-serial devices or daemons on the same host, pin `device_paths` to the adapter's persistent `/dev/serial/by-id/...` symlink instead of `/dev/ttyUSB0` / `/dev/ttyUSB1`. This prevents port renumbering across reboots and avoids boot-time baud-rate collisions between services probing the same `ttyUSB*` ports simultaneously. Find your adapter's ID with:
  ```
  ls -l /dev/serial/by-id/
  ```
  Then set `device_paths` in `/opt/solax/solax.cfg`, for example:
  ```
  device_paths : ["/dev/serial/by-id/usb-FTDI_FT232R_USB_UART_<SERIAL>-if00-port0"]
  ```

### Serial communication & robustness

- During startup probing, incoming chunks are accumulated in a buffer so a `(NAKss` protocol response split across reads is still detected.
- Before each `QPGS` query, stale unread bytes in the serial receive buffer are drained.
- Telemetry framing guards start/end token extraction (`(` ... `\r`) and retries up to 3 times (with a 200 ms pause and buffer flush between attempts) on transient timeouts or incomplete frames before resetting the adapter.

## Running as a service/daemon

Once compilation has been completed successfully run the following commands in the build directory to enable the solax service.

```
sudo make install
sudo ldconfig
sudo systemctl daemon-reload
sudo systemctl enable solax
sudo systemctl start solax
```

Note: `solax.service` places `StartLimitIntervalSec=0` and `StartLimitBurst=0` in the `[Unit]` section so systemd allows unlimited restarts on failure without logging unknown-key warnings.

# Home Assistant Integration

Extend the [configuration.yaml](https://www.home-assistant.io/docs/configuration/) as follows and [restart Home Assistant](https://www.home-assistant.io/docs/configuration/#reloading-the-configuration-to-apply-changes).

```
rest:
  - scan_interval: 1
    resource: http://localhost:5074/telemetry/aggregated
    sensor:
      - name: "Solar Power"
        unique_id: "SOLAX_SOLAR_POWER"
        value_template: "{{ value_json['solarPower_W'] }}"
        device_class: power
        unit_of_measurement: "W"
      - name: "AC Power"
        unique_id: "SOLAX_AC_POWER"
        value_template: "{{ value_json['acPower_W'] }}"
        device_class: power
        unit_of_measurement: "W"
      - name: "Battery Power"
        unique_id: "SOLAX_BATTERY_POWER"
        value_template: "{{ value_json['batteryPower_W'] }}"
        device_class: power
        unit_of_measurement: "W"
```
