# Raspberry Pi Stratum 1 time server with GPS and PPS

Build a local NTP server with a Raspberry Pi, a satellite receiver, gpsd and chrony. The receiver sends the date and time over a serial connection. A separate pulse per second (PPS) marks the second boundary. gpsd pairs them and sends timestamped pulses to chrony.

When chrony selects PPS, the Pi serves **Stratum 1** time. An OPNsense firewall or TrueNAS SCALE system that selects the Pi normally reports **Stratum 2**. Stratum describes the source hierarchy. A small offset on the Pi alone cannot establish the accuracy of a clock elsewhere on the network.

[Hardware](#hardware) · [Wiring](#wiring--environment) · [Pi setup](#raspberry-pi-os-setup) · [gpsd](#gpsd--pps) · [chrony](#chrony-configuration-pi) · [Network](#network--security) · [OPNsense](#opnsense-as-an-ntp-client) · [TrueNAS](#truenas-scale-as-an-ntp-client) · [Validation](#validation) · [Troubleshooting](#troubleshooting) · [Plots](#data-collection-scripts-csv--plots) · [NTS](#why-nts)

## Hardware

The reference build uses a **Raspberry Pi 3 Model B**, UART serial data and a dedicated GPIO pulse input. Before buying a receiver, check its pinout for **both** a serial transmit pin and a usable PPS output. A satellite fix or a blinking LED alone cannot confirm that the Pi receives pulses.

| Part | What to check |
| --- | --- |
| Raspberry Pi | A Pi 3 Model B with Ethernet and a 40-pin header. On another model, check the UART mapping and PPS overlay before wiring. |
| Power and storage | A regulated supply suitable for the Pi and receiver, and a microSD card large enough for Raspberry Pi OS Lite and logs. |
| GPS or GNSS receiver | A module or HAT that provides UTC time messages such as NMEA over UART and a pulse output labelled PPS, 1PPS or a configurable TIMEPULSE. Check the pulse polarity and its behaviour before satellite lock. |
| Antenna | An integrated antenna or a compatible external antenna. Check the receiver’s active antenna power requirements and choose a position with a clear view of the sky. |
| Connections | Short signal leads and a common ground for a breakout module, or a compatible HAT. Use Ethernet for the time server. |

The two signal paths meet in gpsd.

```text
Receiver TX  ── UART ──► /dev/serial0 ─┐
                                       ├─► gpsd ──► chrony PPS socket ──► chronyd ──► NTP clients
Receiver PPS ── GPIO ──► /dev/pps0 ────┘
```

**Already have a USB receiver?** Check whether its driver exposes both a serial device and a working PPS source. If it exposes serial time only, look for a separate 3.3 V compatible pulse output or choose a receiver with accessible PPS. The steps below use UART and GPIO. A USB serial device with its own working PPS source needs its actual device paths and can skip the GPIO overlay.

## Wiring & Environment

Power down and disconnect the Pi before wiring. Follow the receiver’s datasheet for its supply voltage and current. **Pi GPIO inputs use 3.3 V logic. Applying 5 V or RS-232 levels directly can damage the Pi.** Use an appropriate interface if the voltages differ. For a HAT, check its fixed pin assignments before adding any jumper wires. [Raspberry Pi GPIO reference](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)

| Receiver connection | Pi signal (BCM) | Physical header pin | Purpose |
| --- | --- | ---: | --- |
| GND | Ground | 6 | Shared reference |
| TX | GPIO 15 (RXD) | 10 | UTC messages from receiver to Pi |
| PPS | GPIO 18 | 12 | Pulse into the Pi for the example below |
| RX (optional) | GPIO 14 (TXD) | 8 | Commands from the Pi if the receiver requires configuration |

GPIO 18 is an **example**. If the board routes PPS to another pin, use its BCM number in `gpiopin`. Keep the signal wires short and the antenna away from electrically noisy equipment. [40-pin header map](https://pip-assets.raspberrypi.com/categories/685-app-notes-guides-whitepapers/documents/RP-006553-WP-2-A%20history%20of%20GPIO%20usage%20on%20Raspberry%20Pi%20devices%2C%20and%20current%20best%20practices.pdf#page=6)

## Raspberry Pi OS Setup

These instructions assume Raspberry Pi OS Lite based on Debian Bookworm and a dedicated time server. Reserve a stable Ethernet address for the Pi. Throughout this guide, `192.0.2.10` and `192.0.2.0/24` are documentation examples. Replace them with the Pi’s address and the smallest client range you intend to serve.

```bash
sudo apt update
sudo apt install chrony gpsd gpsd-tools pps-tools
sudo raspi-config
```

In the serial port settings, disable the serial login shell and enable the serial hardware. This frees the UART for the receiver. On the Pi 3, `/dev/serial0` identifies the primary UART. Check the [Raspberry Pi UART guide](https://www.raspberrypi.com/documentation/computers/configuration.html#configure-uarts) for other boards.

## GPSD & PPS

### 1. Check the kernel pulse input

Edit `/boot/firmware/config.txt` (`/boot/config.txt` on older images). In the section that applies to your board, check these settings and avoid duplicate entries.

```ini
enable_uart=1
dtoverlay=pps-gpio,gpiopin=18
```

Reboot once when ready. The overlay uses the BCM pin number from the wiring table. [Raspberry Pi overlay reference](https://github.com/raspberrypi/firmware/blob/master/boot/overlays/README)

```bash
ls -l /dev/serial0 /dev/pps*
cat /sys/class/pps/pps0/name
sudo ppstest /dev/pps0
```

Watch several consecutive `assert` timestamps. Once the receiver has a valid time fix, the sequence should advance once per second. Press Ctrl+C to stop. If multiple PPS devices exist, identify the correct device and substitute its number in both gpsd and chrony.

### 2. Give gpsd both inputs

On a fresh installation, set these values in `/etc/default/gpsd`. Preserve other package settings. The `-n` option keeps gpsd reading the receiver when no interactive monitor is open.

```ini
DEVICES="/dev/serial0 /dev/pps0"
GPSD_OPTIONS="-n"
```

The next step starts chrony before gpsd so that the PPS socket exists when gpsd looks for it. Once both services are running, use `cgps -s` locally to confirm a valid fix and plausible UTC date and time. First acquisition can take several minutes. GPS diagnostics can reveal the antenna location. Redact coordinates, receiver identifiers and host details before sharing output.

## Chrony configuration (Pi)

Back up your configuration first. Edit `/etc/chrony/chrony.conf` and retain the distribution’s drift file, clock discipline and other package defaults. Review any existing `refclock` lines and included files. Use a single source for this pulse input.

```conf
# gpsd sends UTC-labelled pulses to this socket, created by chronyd.
refclock SOCK /run/chrony.pps0.sock refid PPS prefer poll 4

# Replace this documentation subnet with your authorised clients.
allow 192.0.2.0/24
```

The socket basename follows the PPS device, so `/dev/pps1` uses `/run/chrony.pps1.sock`. This example assumes gpsd can supply complete timestamps there. Check the actual path and privileges on your distribution. Avoid copying a fixed NMEA offset from another receiver. Serial latency can change even while the physical pulses stay regular. [GPSD time service guide](https://gpsd.gitlab.io/gpsd/gpsd-time-service-howto.html) · [chrony reference clocks](https://chrony-project.org/doc/4.3/chrony.conf.html#refclock)

For an independent time check, see [Why NTS?](#why-nts). Review the configured network sources before relying on the Pi.

Check syntax, then apply these changes during setup or a maintenance window. Restarting the services briefly interrupts time service.

```bash
sudo chronyd -p -f /etc/chrony/chrony.conf >/dev/null &&
  sudo systemctl enable chrony.service gpsd.service &&
  sudo systemctl restart chrony.service &&
  sudo test -S /run/chrony.pps0.sock &&
  sudo systemctl restart gpsd.service
```

If the sequence stops, resolve the failing step before continuing. Use `systemctl show gpsd.service -p After` to inspect startup dependencies. Check service ordering again after the next normal boot. A manual restart alone cannot verify cold-start recovery.

## Network & Security

Allow **UDP 123** to the Pi only from approved clients. The `allow` directive controls which clients chrony serves. Apply matching limits to any host or network firewall. Keep NTP access private and restrict administration to a trusted management path.

On a Pi already using UFW, review the intended rule with a dry run first. Substitute your client range before running the commands.

```bash
sudo ufw status verbose
sudo ufw --dry-run allow proto udp from 192.0.2.0/24 to any port 123
```

If the preview is correct, apply the rule by removing `--dry-run`. Before enabling a firewall or changing SSH authentication remotely, verify a separate working administration session and recovery path. Use SSH keys and check a new login before disabling password access.

## Disable Wi-Fi on the Pi

This step is optional. Verify Ethernet connectivity and administrative access first. To disable the built-in Wi-Fi radio on a supported Pi, add this line to the applicable section of `config.txt` and verify the result with `ip -br link` after the next reboot.

```ini
dtoverlay=disable-wifi
```

## OPNsense as an NTP client

1. Open **Services → Network Time → General** and add the Pi’s Ethernet address to the time servers.
2. Enable **IBurst** and optionally **Prefer**. Retain independent upstreams if required by your availability policy.
3. Select the interfaces that should serve time to downstream clients. Save and apply.

Run `ntpq -pn` on the firewall. An asterisk beside the Pi indicates selection. The `st` column describes the upstream Pi. Check `ntpq -c rv` for the firewall’s own stratum and reference time. Configure the GPS hardware on the Pi only. [OPNsense Network Time](https://docs.opnsense.org/manual/ntpd.html)

## TrueNAS SCALE as an NTP client

In the TrueNAS **NTP Servers** settings, add the Pi’s Ethernet address. Enable **IBurst** and optionally **Prefer**. Save through the management UI so that generated configuration remains consistent. Menu locations vary by release.

On releases using chrony, check the selected source and the NAS clock independently.

```bash
chronyc -n sources -v
chronyc tracking
chronyc ntpdata 192.0.2.10
```

If the NAS uses an OPNsense firewall as its upstream instead, expect one additional stratum in that chain.

## Validation

Check each stage in order. A GPS fix, a working pulse and a selected time source are separate observations.

| Check | Expected result |
| --- | --- |
| `cgps -s` | A valid fix and correct UTC date and time |
| `sudo ppstest /dev/pps0` | Increasing pulse sequence at one-second intervals |
| `chronyc -n sources -v` on the Pi | `#* PPS` with fresh samples. Reach `377` means the last eight polls succeeded. |
| `chronyc tracking` on the Pi | PPS as reference, Stratum 1, normal leap status and a reference time that advances between polls |
| `ntpq -pn` or `chronyc -n sources -v` on a direct client | The Pi is selected and advertises Stratum 1. The client’s own clock normally reports Stratum 2. |

Compare the time with an independent trusted source to catch a whole-second error. Repeat after the receiver has settled and again following a normal reboot. [Understanding chronyc output](https://chrony-project.org/doc/4.3/chronyc.html)

## Troubleshooting

| Symptom | Check next |
| --- | --- |
| Serial device missing or silent | Confirm the UART mapping, serial console setting, common ground, receiver TX to Pi RX and compatible baud rate. |
| No PPS device | Check the overlay, BCM pin number and active boot configuration. A USB serial port alone does not confirm PPS support. |
| PPS device exists but no pulses arrive | Check receiver lock, timing output configuration, polarity, wiring and logic levels. |
| Pulses continue but chrony shows `#?` | Verify the UTC fix, both gpsd device paths and the SOCK path. Check `systemctl status chrony gpsd` and `journalctl -u chrony -u gpsd -b` locally. If chrony recreated its socket, restart gpsd after the socket exists. |
| A source shows `x` | Chrony considers it inconsistent with other sources. Check the UTC second, source offsets and independent references before trusting it. |
| Clients time out | Check the route, return path, chrony access list, UDP 123 firewall rules and `sudo ss -lunp` on the Pi. |
| NTS has cookies but no valid samples | Check the negotiated time server and UDP port, then confirm that authenticated replies increase. |

## Data collection scripts (CSV + plots)

The following examples are inline. Save them under `scripts/` in your working directory. Keep the resulting `data/` directory private because source reports may contain network identifiers.

```bash
mkdir -p scripts
```

### `scripts/collect.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 077
export LC_ALL=C
cd "$(dirname "$0")/.."
mkdir -p data
ts=$(date -u +%Y-%m-%dT%H:%M:%SZ)
chronyc tracking | awk -v ts="$ts" '
  /^Last offset/     { last = $4 }
  /^RMS offset/      { rms = $4 }
  /^Frequency/       { freq = ($5 == "slow" ? -1 : 1) * $3 }
  /^Skew/            { skew = $3 }
  /^Root delay/      { delay = $4 }
  /^Root dispersion/ { dispersion = $4 }
  END {
    if (last == "" || rms == "" || freq == "" || skew == "" ||
        delay == "" || dispersion == "") exit 1
    print ts "," last "," rms "," freq "," skew "," delay "," dispersion
  }
' >> data/tracking.csv
for report in sources sourcestats; do
  chronyc -c "$report" | awk -v ts="$ts" '{print ts "," $0}' >> "data/$report.csv"
done
```

The tracking columns are UTC sample time, last offset (s), RMS offset (s), frequency (ppm, positive for fast), skew (ppm), root delay (s) and root dispersion (s). Collect several samples at different times before plotting.

### `scripts/plot_offset.gp` (gnuplot)

```gnuplot
set datafile separator ","
set xdata time
set timefmt "%Y-%m-%dT%H:%M:%SZ"
set format x "%H:%M\n%m-%d"
set grid
set title "Chrony last offset"
set xlabel "UTC"
set ylabel "Offset (seconds)"
set terminal pngcairo size 1200,600
set output "data/offset.png"
plot "data/tracking.csv" using 1:2 with linespoints title "Last offset"
```

Run from the directory containing `scripts/`. The plot needs gnuplot with PNG support.

```bash
bash scripts/collect.sh
# Repeat the collection command later, then plot the samples.
gnuplot scripts/plot_offset.gp
```

## Why NTS?

Network Time Security (NTS) lets chrony authenticate an independent network time source. It can provide a cross-check while GPS is healthy and a backup if the receiver loses lock. Client access to the Pi in this example uses ordinary NTP.

For example, add this line to the Pi’s chrony configuration if you choose Netnod.

```conf
server nts.netnod.se iburst nts
```

NTS key exchange normally uses TCP 4460. The provider can return a different server and port for the authenticated time packets. Netnod uses **UDP 4123** for this step. Other services may use UDP 123. Check the provider’s requirements before configuring outbound access. [Netnod NTS instructions](https://www.netnod.se/netnod-time/how-to-use-nts)

```bash
sudo chronyc -N authdata
sudo chronyc -n ntpdata
chronyc -n sources -v
```

Look for successful key exchange, authenticated replies and an increasing number of good samples across polls. Confirm that the network source remains selectable while PPS is preferred. Actual failover requires its own maintenance test.

## License

[MIT](LICENSE)

## Credits

Thanks to the maintainers of [chrony](https://chrony-project.org/), [GPSD](https://gpsd.gitlab.io/gpsd/), [OPNsense](https://opnsense.org/) and [TrueNAS](https://www.truenas.com/), and to the operators of public time services.
