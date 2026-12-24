3D-PRINTED BENCH ROBOTIC ARM WITH CAMERA - ARM SOFTWARE
=======================================================
v.2 cobot-style arm (in Italian): https://www.emgi.it/2026/12/24/braccio-robotico-stile-cobot-telecamera-raspberry-pi-v2/
v.1 arm, electronics and setup (in Italian): https://www.emgi.it/2026/10/19/braccio-robotico-telecamera-raspberry-pi-stampato-3d/
Last modified: 24/12/2026

The easiest way to install everything is to let Claude guide you (claude.ai or Claude Desktop):
attach this zip, or the single files, and ask for the procedures one step at a time.
Claude reads the files, tells you what to type and checks the result with you.
Examples:
  - "I have a Raspberry Pi 4 with Raspberry Pi OS: help me install CamUI and this software, one step at a time."
  - "Help me test the arm: one joint at a time, with simple questions."
  - "Explain how to create an SSH key on my PC and authorise it on the Raspberry."
  - "Connect the arm MCP server to my Claude Desktop."
  - "Set up the daily backup to my NAS."
  - "Install go2rtc and connect the arm camera to Home Assistant."

Note: file names, API paths, configuration keys and MCP tool names are kept in Italian as in the
running system (e.g. spalla = shoulder, gomito = elbow, rotazione = rotation, luce = light).

WHAT'S INSIDE
-------------
raspberry/opt/braccio/braccio_web.py   web server + motor control (port 8091)
raspberry/opt/braccio/ui/index.html    the web page: video, controls, zoom, photos, video, light, positions, calibration
raspberry/camui/app.py                 CamUI with autofocus and full field of view for the Camera Module 3 (see CAMERA)
raspberry/systemd/*.service            automatic start: braccio-web, camui, go2rtc
raspberry/go2rtc/go2rtc.yaml           go2rtc: H.264 video (hardware encoder), RTSP, recording
raspberry/braccio_mcp/mcp_braccio.py   MCP server for Claude (standard library only)
raspberry/braccio_mcp/mcp.json         joints locked for Claude, e.g. {"bloccati": ["spalla","gomito"]}
raspberry/maintenance/                 daily backup (local + NAS), watchdog, security updates
claude_desktop/                        Claude Desktop configuration (Windows): two ways, see below

Options with their own package: 16x2 LCD display (display_lcd.py) and joystick controller (controller_braccio.py).

WHAT TO REPLACE (UPPERCASE placeholders)
----------------------------------------
YOUR_USER               the Raspberry user (the one you log in with over SSH, e.g. pi)
PI_IP                   the Raspberry IP address (better fixed, set in the router)
YOUR_WINDOWS_USER       your Windows user (folder C:\Users\...)
YOUR_FOLDER             where you put avvio_braccio.py on the PC
NAS_IP, SHARE_NAME, NAS_FOLDER_NAME   backup copy on the NAS (if you have no NAS, ignore)
NAS_USER / NAS_PASSWORD only in the file /etc/braccio-nas.cred on the Pi (chmod 600, owner root).
Type the passwords yourself: do not put them in scripts and do not paste them in a chat.

WHERE EACH FILE GOES ON THE RASPBERRY
-------------------------------------
/opt/braccio/                        braccio_web.py, ui/index.html
/home/YOUR_USER/braccio_mcp/         mcp_braccio.py, mcp.json
/etc/systemd/system/                 the .service and .timer files
/etc/go2rtc/go2rtc.yaml              + the go2rtc program in /usr/local/bin/go2rtc (linux_arm64 from
                                       https://github.com/AlexxIT/go2rtc/releases)
/usr/local/bin/backup-braccio.sh     (chmod 755)
/etc/systemd/system.conf.d/watchdog.conf
/etc/apt/apt.conf.d/                 20auto-upgrades and 52braccio-unattended (from maintenance/updates/)
/etc/braccio-nas.cred                from maintenance/braccio-nas.cred.example, with your NAS data

PACKAGES (Raspberry Pi OS Bookworm or later)
--------------------------------------------
sudo apt install -y git python3-flask python3-picamera2 python3-pil python3-lgpio python3-spidev \
                    python3-smbus2 i2c-tools ffmpeg smbclient unattended-upgrades
CamUI:  git clone https://github.com/monkeymademe/CamUI.git ~/CamUI   (service: raspberry/systemd/camui.service)
Enable I2C and SPI (sudo raspi-config -> Interface Options). In /boot/firmware/config.txt, [all] section:
  dtparam=spi=on
  core_freq=500
  core_freq_min=500
(a fixed core_freq is needed by the LED ring on SPI.)

SERVOS AND PCA9685
------------------
The servos are driven by the PCA9685 board (I2C 0x40): CH0 shoulder, CH1 elbow, CH2 tilt, CH3 rotation.
Test: "i2cdetect -y 1" must show 40. Use 180-degree MG996R servos, NOT the continuous rotation ones (360).
Without the PCA9685 the servos can also be driven from the GPIOs: in /opt/braccio/dati/config.json, for each servo,
"tipo": "hw" (hardware PWM on GPIO12/13, needs dtoverlay=pwm-2chan,pin=12,func=4,pin2=13,func2=4 in config.txt)
or "tipo": "sw" with "gpio": number (software pulses, the servos jitter a little).

CAMERA
------
The program recognises the connected sensor and offers the right resolutions:
  - Camera Module 3, standard or Wide (IMX708, 16:9, autofocus): the one used on v.2;
  - Camera Module 2 (IMX219, 4:3, fixed focus).
With the Camera Module 3 copy raspberry/camui/app.py over ~/CamUI/app.py (keep a copy of the original) and restart
the camui service: it adds the autofocus cycle before every photo, the "Focus" button and the full field of view in
the video. It is the CamUI file by James Mitchell (MIT licence, see raspberry/camui/LICENSE) with the changes made for
the arm. Without this file photos still work, but without the autofocus cycle.

VIDEO
-----
Recommended video resolution (arm page -> Image -> Video): 1920x1080 with the Camera Module 3, 1640x1232 with the
Camera Module 2. At full sensor the CamUI JPEG encoding takes all 4 cores of the Pi 4.
Photos stay at full sensor with "High quality".
Recording (Record button, or the "registra" tool for Claude) saves MP4 files in /opt/braccio/dati/video
taking the video from go2rtc without re-encoding. Videos are not included in the backup.

CLAUDE DESKTOP (Windows)
------------------------
Two ways, choose one and put it in claude_desktop_config.json:
 1. claude_desktop_config_ssh.json: Claude Desktop starts ssh to the Pi. Simple, but if the Pi is off
    Claude Desktop reports an error at startup.
 2. claude_desktop_config_avvio.json + avvio_braccio.py (needs Python on the PC): answers at once with the list of
    tools and connects to the Pi only when Claude uses them. Pi off = no error, just a message.
The SSH key (id_ed25519_pi) is created on the PC and authorised on the Pi: ask Claude for the procedure.

TESTING
-------
Open http://PI_IP:8091 -> press "Home base" to zero the base with the Hall sensor, then the Calibration section:
for each servo set zero, direction and limits with small movements. The STOP button (or Esc) stops everything.
Tips from testing (in /opt/braccio/dati/config.json):
  - Hall sensor 2-3 mm from the magnet, KY-024 trimmer set so the signal is clean (steady 1 away from
    the magnet, steady 0 over it). At 1 cm the signal is unreliable and Home fails.
    Home crosses the magnet and stops in the middle of the zone where it sees it.
  - "angolo_hall" (base section) moves the zero. If the base is not straight after Home, turn it straight
    and enter how many degrees the magnet is from the straight position: from then on 0 = base straight.
  - Base limits (min/max) and "ricerca_max": always stay within 180 degrees of the magnet, for the cables.
  - "rilascia_dopo": false for every servo: with the PCA9685 they don't jitter and keep holding (with true,
    tilt and roll drop under the weight of the camera).
  - Electronics box zone: with the base within +-25 degrees of the straight position, shoulder and elbow stay
    at least at 70 and 60 degrees, and the arm lifts by itself before passing over the box (values in
    braccio_web.py, function _zona: adapt them to your build).
  - If a servo doesn't move but gets hot, the mechanics is blocking it (tight pivot, rubbing horn): release it
    at once (Release button) and free the movement before trying again.
  - To change the box zone add to config.json: "zona_scatola": {"base": 25, "spalla": 70, "gomito": 60}.

SAFETY OF THE MOVEMENTS (last modified 15/11/2026)
--------------------------------------------------
  - STOP stops the base (also while it waits for the arm to lift), the lift for the box zone and HOME.
  - The box zone is checked at every base step: a new destination given while the base turns cannot make it
    cross the zone with the arm low.
  - After "Release" (and after every restart of braccio-web) shoulder and elbow are "unknown position": before
    the base enters the zone they are powered again (a small jerk to the last stored angle) and lifted.
  - Only one owner of the base motor: a second HOME answers 409 "HOME already in progress"; during HOME base
    commands are refused and the base is "not zeroed" until HOME succeeds.
  - /api/config refuses wrong values (e.g. vel 0, min > max, segno other than 1/-1) without changing anything;
    changing the base "segno" requires a new HOME. A wrong light colour is refused (400).
  - config.json unreadable: it is renamed .corrotto_<date> and config.json.bak (written at every start and save)
    or the newest config.json.bak_* is used; with no valid backup the service does not start.
  - stato.json is saved every 2 s while the base turns (atomic write).
  - /api/prova moves the servo within its limits and the box zone; /api/scatta never goes beyond the sensor.
  - Idle mode: light off after 5 min, "casa" preset after 60 min, Raspberry shutdown after 120 min without
    commands (not while recording). Change it in config.json: "riposo": {"luce_min": 5, "casa_min": 60,
    "spegni_min": 120}.
  Bench tests after an update: STOP while the arm lifts for the zone, change of destination while the base
  turns, Release + base movement (hold the arm by hand), HOME pressed twice.

SECURITY
--------
Claude's SSH access with passwordless sudo gives full control of the Raspberry: use a dedicated key,
do not share it, and remove it when not needed (delete the file in /etc/sudoers.d/ and the line in
~/.ssh/authorized_keys). The MCP server respects the joints listed in mcp.json as "bloccati" (locked).
