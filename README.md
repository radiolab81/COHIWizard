# COHIWizard

> **Branch `cohiwizard_v2.4` – current stable and recommended version is v2.3.**
> This branch contains COHIWizard v2.4 developer/feature branch.
>

COHIWizard is an application for the playback, recording, analysis and processing of broadband RF
signals. Its main purpose is archiving AM radio bands like LW, MW, SW and VLF in the context of
[COHIRADIA](https://www.cohiradia.org/en/), but other purposes can be thought of. Recordings are
stored as IQ data files with 32 bits per sample (2 x 16 bit complex) and an extended wav header in
the format used by most software defined radios (SDR).

Suitable recordings can be played back into historic radio receivers with an external antenna jack:
all transmitters active at the time of the recording can then be tuned through and listened to on
the radio. 

## Supported hardware

| Device | Playback | Recording |
|---|---|---|
| [STEMLAB 125-14 / 125-10](https://redpitaya.com/stemlab-125-14/) (Red Pitaya), via LAN/WLAN | yes | yes |
| FL2000 USB-VGA dongle ([osmo-fl2k](https://osmocom.org/projects/osmo-fl2k/wiki)), 8 bit | yes | no |
| [ADALM2000](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/adalm2000.html) (Analog Devices), USB | yes | no |
| [parlioSDR](https://github.com/radiolab81/parlioSDR)/[smiSDR](https://github.com/radiolab81/smisdr) (FPGA or ESP32-P4 with software DUC), via LAN, 8-14 bit | yes | no (at this time; possible later) |

Each device is operated by a driver in `sources/dev_drivers`:

- **Universal drivers (recommended):** `fl2k_universal`, `stemlab_universal`, `ADALM2000_universal`,
  `smisdr_iq_universal`, `smisdr_raw_universal`.
  Besides plain IQ playback they can add AM carriers generated from audio sources (web radio streams,
  local audio files, m3u/pls playlists) to the IQ band or synthesize a band from audio sources only
  ("modulator types" *IQ band only*, *IQ band and audio modulator*, *audio modulator only*).
  The stations are defined in a station list, either a csv file or one extended m3u file.
  The computationally expensive parts run in C++ libraries.
- **Reference drivers:** `fl2k_stream`, `stemlab_125_14`, `ADALM2000`, the drivers of v2.2
  (IQ playback only).
- **smiSDR / parlioSDR drivers:** `smisdr_iq` (IQ data with in-band signalling, up-conversion in the
  FPGA or in the software DUC of the ESP32P4) and `smisdr_raw` (finished RF samples, up-conversion on
  the PC). Play only. Settings, operating modes of parlioSDR (v2) and tests: [`sources/dev_drivers/smisdr_common/README.md`](sources/dev_drivers/smisdr_common/README.md).

## What is new in v2.4

In this context the following new feature appear:

- **smiSDR / parlioSDR settings in the Configuration dialog:** the options of these drivers can be set
  with the mouse (address, ports, operating mode, soft DUC, RAW format, offset, limiter, upconverter) and are
  saved into `config_wizard.yaml`; see `sources/dev_drivers/smisdr_common/README.md`.


Details are given in the user manual (see [Documentation](#documentation)).


##### Installation of COHIWizard and its dependencies from several different Git repositories; makes it easier to install multiple different forks and test environments 

Download the setup tool for Early Users and Developers
[`cohi_setup_multirepo.py`](https://raw.githubusercontent.com/radiolab81/COHIWizard/cohiwizard_v2.3/sources/cohi_setup_multirepo.py)
and start it with the system Python (3.10 – 3.13):

```bash
wget https://raw.githubusercontent.com/radiolab81/COHIWizard/cohiwizard_v2.4/sources/cohi_setup_multirepo.py
python3 cohi_setup_multirepo.py
```

The tool asks for the installation directory (default `~/COHIWizard`), creates the virtual
environment, installs the Python packages and opens the setup window. Missing system packages
(python3-venv, ffmpeg, osmo-fl2k, udev rules for the FL2K dongle and the ADALM2000) are installed with
apt after a query (root rights via sudo or pkexec). For the drivers `smisdr_raw` and
`smisdr_raw_universal` it builds the up-conversion tool with `make` (g++ required). It creates the launchers `COHIWizard.sh` and
`COHIWizard_setup.sh` and a menu entry.

**Raspberry Pi 5:** the installation works the same way; the setup tool compiles the C++ libraries
of the universal drivers on the Pi itself, which takes longer than on a PC. Use skin 2 or 3
(`skinindex` in `config_wizard.yaml`, see the user manual). The Raspberry Pi 4 is not suitable for
COHIWizard.

Without a graphical desktop the setup tool can be used from the command line, e.g.

```bash
python3 cohi_setup.py --no-gui --modules synthesizer,annotator --drivers fl2k_universal,smisdr_iq
python3 cohi_setup.py --help
```

### Updating, adding or removing modules and drivers

Start the setup tool again: start menu entry *COHIWizard Setup*, `COHIWizard_setup.bat` /
`COHIWizard_setup.sh` in the installation directory, or in the running COHIWizard via the menu
*Setup → Install / remove modules and drivers ...*. Only new or changed files are downloaded; your
settings in `config_wizard.yaml` are kept. The GitHub branch can be selected in the setup window:
`cohiwizard_v2.3` (current, recommended version; default), `main` (previous version v2.2) or
another development branch.

### Developers: working with a clone of the repository

1. Install Python 3.10 – 3.13 (development is done with 3.10.11) and ffmpeg support. 
   ```bash
   sudo apt update
   sudo apt install git python3 python3-venv python3-pip ffmpeg
   ```
2. Clone the branch and create a virtual environment:

   ```bash
   git clone -b cohiwizard_v2.4 https://github.com/radiolab81/COHIWizard.git
   cd COHIWizard
   python3 -m venv venv
   ```

3. Activate the virtual environment – Windows: `venv\Scripts\activate`,
   LINUX: `source venv/bin/activate` – and install the packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Start the program:

   ```bash
   cd sources
   python COHIWizard.py
   ```

In a git checkout the setup tool does not change any files (it only performs a dry run, unless it is
called with `--allow-git-tree`). The external software for the drivers (ffmpeg, osmo-fl2k, libm2k,
Zadig under Windows) then has to be installed manually; see the user manual, section *Device
drivers*. The Windows installer itself is built from `installer/` (Inno Setup, `build_installer.ps1`).

## Documentation

- **User manual (v2.3):**
  [`documentation/User_Manual_COHIWizard_v2.3_en.pdf`](https://github.com/hermy-sf/COHIWizard/blob/cohiwizard_v2.3/documentation/User_Manual_COHIWizard_v2.3_en.pdf).
  The setup tool installs it into the `documentation` folder of the installation; in COHIWizard it
  is opened with the menu *Documentation → open pdf*. It describes installation, all tabs, the device
  drivers and the configuration files.
- **smiSDR / parlioSDR drivers:** [`sources/dev_drivers/smisdr_common/README.md`](sources/dev_drivers/smisdr_common/README.md)
  (settings in `config_wizard.yaml`, operating modes, level, build of the up-conversion tool, tests);
  these drivers are not yet part of the user manual.
- **Experimental versions:** description on the COHIRADIA webpage,
  [Software – Experimental Versions](https://www.cohiradia.org/en/docs/documentation/software/#experimental-versions).
- **Versions and installation:** description on the COHIRADIA webpage,
  [Software – COHIWizard](https://www.cohiradia.org/en/docs/documentation/software/#cohiwizard).
- **COHIRADIA project, hardware setup and recordings:** [www.cohiradia.org](https://www.cohiradia.org/en/).
- **Source code documentation** (Sphinx, work in progress): folder [`docs/`](docs/).
- **Interface of the tab modules:** [`documentation/standard_module_methods.md`](documentation/standard_module_methods.md).

## Branches

- `cohiwizard_v2.3`: current, recommended version v2.3; default branch of the setup tool.
- `cohiwizard_v2.4`: new development / feature branch

## License

GNU General Public License v3.0, see [LICENSE](LICENSE).
