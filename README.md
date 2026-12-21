# ESP32 Projector Remote (ESPHome + RS-232)

A small Wi-Fi remote that wakes a projector from standby and puts it back to
sleep, using the projector's own RS-232 serial port. Built and proven on an
**Optoma GT2100HDR** with a classic ESP32 dev board, a plug-in MAX3232
level-shifter module, [ESPHome](https://esphome.io), and Home Assistant.

Home Assistant sees one switch — **Projector Power**. ON wakes the projector,
OFF puts it into standby. OFF never cuts mains power, so the projector's
cooling fans always get to run and wake-up stays fast. The ESPHome config
stands alone — Home Assistant and Alexa are optional layers on top.

**Using an AI assistant to set this up?** Hand it
[`AI-ASSISTANT.md`](AI-ASSISTANT.md) — step-by-step setup, verification,
and troubleshooting instructions written for an agent.

```
Home Assistant --Wi-Fi--> ESP32 dev board --UART2, 3.3 V--> MAX3232 module --RS-232--> projector DB9
```

## Does this work with other projectors?

**The strategy generalizes; the commands do not.**

Most projectors (especially home-theater, gaming, and installation models)
have an RS-232 port — usually a 9-pin DE-9 connector — and accept plain-text
serial commands for power, input, mute, and more. The hardware in this repo
(ESP32 + MAX3232 + four jumper wires) works for essentially any of them.

But **every brand speaks its own command language**, and baud rates and
standby behavior vary by model. Examples of power-on commands:

| Brand | Protocol | Power ON | Power OFF | Typical serial settings |
|---|---|---|---|---|
| Optoma (this build) | `~<ID><cmd> <value><CR>` | `~0000 1<CR>` | `~0000 0<CR>` | 9600 8N1, no flow control |
| Epson | ESC/VP21 | `PWR ON<CR>` | `PWR OFF<CR>` | 9600 8N1 (default on most models) |
| BenQ | `*<cmd>=<value>#` | `<CR>*pow=on#<CR>` | `<CR>*pow=off#<CR>` | 9600–115200 depending on model — check the OSD/manual |

Two variants ship in this repo, selected by which top-level config you flash:

| Variant | Config | Status |
|---|---|---|
| **Optoma** | `projector-remote.yaml` | ✅ Proven on GT2100HDR hardware |
| **BenQ** | `projector-remote-benq.yaml` | ⚠️ Untested on hardware — built from BenQ's official RS232 guides (LK936ST/LU935ST-class golf models). Check your OSD baud-rate setting before flashing. |

Brand specifics (baud rate, power on/off/query strings, cool-down) live in
`brands/<brand>.yaml` as ESPHome substitutions; everything else is shared
in `common.yaml`. **Adding a brand = one new file in `brands/`** plus a
6-line top-level config that includes it. To adapt to another projector,
keep the wiring and change the substitutions: baud rate and the power
command strings, taken from your exact model's manual.

**Always check your exact model's manual** for its RS-232 command table,
baud rate, pin assignment, and whether the serial port stays alive in
standby (some projectors need a menu setting like "Standby Mode: Active" /
"Communication On" before they will answer — or wake — over serial).
Command sets vary even within a brand across model generations.

Other things that vary by model:

- **Crossover vs straight-through.** This build needs ESP32 TX to land on
  the projector's RXD pin (DB9 pin 2 on the Optoma). Some plug-in MAX3232
  modules are wired straight-through, some crossover — if the projector
  doesn't respond, swap the two signal jumpers on the module's TTL side.
  (On the original build the wires *did* need swapping.)
- **Standby power for the ESP32.** Powering the board from the projector's
  USB port is tempting, but on the GT2100HDR that port dies in standby even
  with the power mode set to Active — so the board is on external USB power.
  Test yours before relying on it; a board with no power can't send "wake".
- **Cool-down.** After power-off, projectors ignore power-on for several
  seconds while fans run. The config includes a 15-second guard that holds
  an ON command until the projector is ready for it. Adjust to your model.

## Parts

| Part | Search terms | Notes |
|---|---|---|
| Classic ESP32 dev board (ESP32-WROOM-32) | `ESP32 dev board WROOM-32 USB-C` | Any `esp32dev`-compatible board. 2.4 GHz Wi-Fi only. |
| MAX3232 RS-232-to-TTL module, DB9 female | `MAX3232 DB9 female module RS232 TTL` | **Must be MAX3232 (3.3 V).** A MAX232 module needs 5 V and won't work reliably at 3.3 V. Plug-in DB9 style = no cable, no breadboard. |
| Jumper wires (female-female Dupont) | `Dupont jumper wires female female` | 4 needed, ESP32 ↔ module TTL side |
| USB power supply for the ESP32 | `USB wall charger 5V` | External wall wart (see standby-power note above) |

## Wiring

Four jumpers, ESP32 to the module's TTL side. UART2 is the free hardware
UART (UART0 is USB serial; UART1 shares flash pins — avoid both).

| ESP32 pin | GPIO | → Module pin |
|---|---|---|
| TX2 | GPIO17 | Module RXD (TTL input) |
| RX2 | GPIO16 | Module TXD (TTL output) |
| 3V3 | — | Module VCC (3.3 V) |
| GND | — | Module GND |

The module's female DB9 plugs straight onto the projector's male RS-232
port. On the Optoma only three pins are used: **pin 2 = RXD, pin 3 = TXD,
pin 5 = GND**.

> **Never wire the DB9 pins directly to the ESP32.** RS-232 swings roughly
> ±12 V; that will damage the ESP32's 3.3 V pins. The MAX3232 level shifter
> is not optional.
>
> **If nothing responds, swap the two signal jumpers** (ESP32 TX ↔ module
> RXD, ESP32 RX ↔ module TXD). Whether a given plug-in module crosses over
> internally varies, and this is the single most likely wiring issue.

## Setup (new user, start to finish)

> **Do this on your own computer, not in the GitHub web editor.** Editing
> files on github.com puts your Wi-Fi password in a public repo. Clone or
> download the repo first; your secrets only ever exist in a local file
> that git is configured to ignore.

1. **Download the repo** (green "Code" button → Download ZIP, or
   `git clone <repo-url>`) and unzip/open it locally.
2. **Pick your brand config:** `projector-remote.yaml` (Optoma) or
   `projector-remote-benq.yaml` (BenQ — check the baud-rate note in
   `brands/benq.yaml` against your projector's OSD setting first).
3. **Create your secrets file:** copy `secrets.yaml.example` to
   `secrets.yaml` **in the same folder**, and edit the copy locally:
   your 2.4 GHz Wi-Fi SSID + password, a fallback-AP password, and an
   ESPHome API encryption key (generation command is in the example).
   `secrets.yaml` is listed in `.gitignore` — it will not be committed
   or pushed. Never rename it, never paste its contents into chat,
   issues, or the GitHub web editor.
4. **Install ESPHome** (`pip install esphome`, or the Home Assistant
   ESPHome add-on / Device Builder — in the dashboard, create/import the
   device from the variant YAML + your local `secrets.yaml`).
5. **Validate:** `esphome config projector-remote.yaml`
   (or `projector-remote-benq.yaml`) — must print "Configuration is valid".
6. **First flash over USB:** plug the ESP32 into your computer and run
   `esphome run projector-remote.yaml` (dashboard: Install → Plug into
   this computer / USB). First flash must be USB; after that, updates
   go over Wi-Fi (OTA is enabled).
7. **Home Assistant:** add the discovered ESPHome device. You get one
   switch: **Projector Power**.
8. **Test** (warn anyone watching first): toggle OFF — picture dark,
   fans ~10 s, standby LED. Toggle ON — picture returns in ~10 s.
   Projector replies (`P`/`F` on Optoma) show in the ESPHome log:
   `esphome logs projector-remote.yaml`.

**Changed Wi-Fi / wrong password / moved house?** If the board can't
join Wi-Fi it starts its own fallback access point, **"Projector-Remote"**
(password = `ap_password` from your secrets). Join that network with a
phone/laptop and a captive portal opens where you can enter new Wi-Fi
credentials — no reflashing, no code editing. (The very first setup
still needs `secrets.yaml`, because the board has no credentials at all
until its first flash.)

Bench test without the projector: jumper DB9 pins 2–3 on the module
(loopback), toggle the switch, and watch the exact command echo back in
the log. Remove the jumper before connecting to the projector.

## Home Assistant / Alexa (optional)

- **Nightly auto-off:** see `examples/home-assistant-automation.yaml` for a
  "turn the projector off at 23:30 if it's on" automation. Adjust the
  entity ID to yours.
- **Alexa:** expose the switch through whatever HA→Alexa path you already
  use (Home Assistant Cloud, or a local bridge such as Emulated Hue).
  "Alexa, turn on/off the projector" then works natively; "sleep"/"wake"
  wording needs Alexa routines pointing at the same switch. The 15-second
  cool-down guard in the config exists because voice makes rapid
  off→on ("turn it off… no, on again") more likely.

## Safety notes

- Never cut mains power to a projector during its cooling cycle — no smart
  plug on the projector's cord. Standby is the sleep state; use it.
- The switch state in HA is optimistic (the ESP32 doesn't poll projector
  state). If someone uses the IR remote, HA won't know. That's a deliberate
  simplicity trade-off; the serial protocol supports status queries if you
  want to add them.

## License

MIT — see `LICENSE`.
