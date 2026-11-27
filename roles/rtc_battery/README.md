# rushwilt.pi.rtc_battery

Sets the **Raspberry Pi 5 RTC battery's trickle charger**: on for the
official rechargeable battery (Panasonic ML-2020), off otherwise.

The Pi 5 keeps its real-time clock running from a battery on the J5 socket
while the board is unpowered, but it does not charge that battery unless the
boot configuration says so. An ML-2020 left uncharged drains, and the board
then boots at a stale date.

The battery is **stated, not detected**: the battery voltage cannot tell a
flat ML-2020 from an empty socket (both about 0 V with the charger off),
nor a non-rechargeable CR2032 from a charged ML-2020 (both about 3 V), and
a non-rechargeable cell must never be charged.

## How it works

- `rushwilt_rtc_battery: ml2020` ensures
  `dtparam=rtc_bbat_vchg=3000000` in the boot configuration, under `[all]`;
  `none` (the default) removes such a line.
- The firmware applies it at the next boot. By default the role reboots the
  board in place, as `rushwilt.pi.tpm` does, waits for it to come back and
  checks the charger runs at the configured voltage. A run that changes
  nothing does not reboot.
- It reports the charger and battery voltages. With the charger on, an
  empty socket reads the charging voltage (about 3 V), so the reading does
  not show whether a battery is fitted; one fitted later starts charging
  with nothing to re-run.

Boards without the Pi 5 RTC (`/sys/class/rtc/rtc0/charging_voltage`) come
back as a clean no-op.

## Requirements

- `ansible-core >= 2.20`
- a Raspberry Pi 5 on Debian 12/13, Ubuntu 24.04/26.04 or the current
  Raspberry Pi OS
- `become: true`

## Role variables

| Variable                           | Default   | Purpose                                                                 |
|------------------------------------|-----------|-------------------------------------------------------------------------|
| `rushwilt_rtc_battery`             | `none`    | `ml2020`: the official rechargeable battery, charger on; `none`: nothing fitted or a cell that must not be charged (CR2032), charger off |
| `rushwilt_rtc_battery_charge_uv`   | `3000000` | charging voltage for the ML-2020, in microvolts                         |
| `rushwilt_rtc_battery_auto_reboot` | `true`    | reboot the board in place when the charger setting is not the running one; when `false` — or when a dynamically leased interface would lose its address across the reboot — the role reports the pending reboot instead |

## Facts

After the role runs, the play scope carries:

- `rushwilt_rtc_battery_supported` — the host has the Pi 5 RTC charger,
- `rushwilt_rtc_battery_charging_uv` — the running charger voltage (0: off),
- `rushwilt_rtc_battery_uv` — the battery voltage,
- `rushwilt_rtc_battery_reboot_pending` — the configured charger was not the
  running one when the role started.

## Usage

```yaml
- hosts: pi5
  become: true
  roles:
    - role: rushwilt.pi.rtc_battery
      vars:
        rushwilt_rtc_battery: ml2020
```

```
ansible-playbook pi5.yml     # "RTC battery ml2020: charger 3000000 uV, battery 2626493 uV."
```

## License

Apache-2.0 — see the file headers.
