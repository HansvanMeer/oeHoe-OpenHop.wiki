What oeHoe-OpenHop needs, what it changes, what it runs and what it sends, so that you know before you install it.

## What you need

- A Raspberry Pi with the 64-bit Raspberry Pi OS: see [Which Raspberry Pi](Hardware-and-channels#which-raspberry-pi).
- A supported board: see [Hardware and channels](Hardware-and-channels).
- OpenHop 1.1.5 or newer, installed with its own installer.

## What it changes on the Pi

The first time, the plugin page asks for one step as root, with the exact command. That step:

- switches SPI and I2C on in `config.txt`, and on a Pi 4 fixes the VPU clock (`core_freq_min`, in a `[pi4]` section), so that the SPI clock stays stable;
- on a board whose side radio has its chip select on another pin than CE1: adds the overlay that moves CE1 there;
- on a board with a GPS on the UART (the Seeed WM1302 Pi HAT): switches the UART on, removes the serial console from it and adds OpenHop's user to the group `dialout`, so that OpenHop can read the GPS;
- loads `i2c-dev` at boot and adds a small service that tunes the SPI at every boot (CPU governor `performance`, SPI polling, real-time priority for the SPI thread);
- adds OpenHop's user (`repeater`) to the groups `spi`, `i2c` and `gpio`.

Then the Pi needs a reboot. These changes stay when you remove the plugin. Before its first change to `config.txt` or `cmdline.txt`, the step keeps a copy of the file next to it, ending in `.before-oehoe`.

## What it changes in OpenHop

- It writes the radio part of OpenHop's configuration (`radios`, `fabric`, `radio_type`, `modem_tcp` and `radio`), one sensor entry for itself and one per sensor of the board, and on a board with a GPS the GPS source (`enabled`, `source`, `device` and `baud_rate`). Everything else in the file stays as it is, also the sensor entries of other services: oeHoe-OpenHop recognises its own by the address of its status API.
- Before every change it makes a backup of OpenHop's configuration in the plugin's data folder, readable only by its owner: the file holds the node's private key and passwords.
- After a change it restarts OpenHop, through the sudo rule that OpenHop itself installs for its restart. oeHoe-OpenHop adds no sudo rights of its own.
- A new name for a radio on the plugin page also renames that radio in OpenHop.
- Before you remove the plugin, choose "Give OpenHop its own radio settings back" on the Settings tab: OpenHop gets its radio settings back from the backup.

## What it runs

The plugin runs as OpenHop's user, like every OpenHop plugin. It starts `lora_pkt_fwd`, built from Semtech's SX1302 HAL with the oeHoe-OpenHop changes and shipped in the plugin, to drive the concentrator.

## Network

- oeHoe-OpenHop only listens on `127.0.0.1`: one TCP port per modem for OpenHop (5055 and up), a status API on port 5065, and UDP port 1730 for `lora_pkt_fwd`.
- It uses no external service and no account, and sends nothing off the Pi. The plugin page loads its scripts, fonts and images from the plugin itself.
- The offset of the clock in the frame log comes from the Pi's own time service (`timedatectl` or `chrony`).

## Login and data

- The plugin page uses your OpenHop login in the same browser; it has no login of its own.
- The plugin's data folder holds its settings, its status, the backups of OpenHop's configuration and, only when you switch it on, the frame log (one line per received frame; off by default).

## What it transmits

- Only what OpenHop asks it to send, with the settings OpenHop chooses per radio. Before a transmission OpenHop can ask for a CAD: a short listen on the channel.
- The TX power is set in OpenHop. oeHoe-OpenHop does not limit it to what the law allows: the rules of your country, with your antenna and cable, are up to you.
- The switch "Receive only" on the plugin page refuses every transmission.

## License

oeHoe-OpenHop is noncommercial: the code is under the PolyForm Noncommercial License 1.0.0 and the documentation under CC BY-NC 4.0. Commercial use needs a separate written agreement, see [COMMERCIAL.md](https://github.com/HansvanMeer/oeHoe-OpenHop/blob/main/COMMERCIAL.md). Parts made by others keep their own licenses, see [LICENSE](https://github.com/HansvanMeer/oeHoe-OpenHop/blob/main/LICENSE).
