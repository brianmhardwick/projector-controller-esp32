# Instructions for an AI assistant setting this up

**If you are a person:** give this file (or the repo link) to your AI
assistant and say "set up my projector remote using this." It tells the
assistant what to ask you, what to build, and how to verify it.

**If you are the AI assistant:** follow these steps in order. This project
is an ESP32 + MAX3232 module that controls a projector over RS-232 via
ESPHome, exposed to Home Assistant as one switch. Do not skip the
discovery questions or the verification tests.

## 1. Ask first (discovery)

Ask the user, and wait for answers before flashing anything:

1. **Projector brand and exact model?** (e.g. Optoma GT2100HDR, BenQ
   LK936ST.) This decides the config variant and command strings.
2. **Does it have an RS-232 port?** Usually a 9-pin DE-9 on the back.
   If not, stop — this build doesn't apply (IR/CEC/network control are
   different projects).
3. **Do you run Home Assistant?** If yes, how is ESPHome available
   (HA add-on / Device Builder, or a computer with `pip install esphome`)?
   If no HA, the ESPHome device still works standalone, but they need
   another way to toggle the switch (ESPHome web server can be added).
4. **Do you want Alexa voice control?** If yes, do they already have
   Home Assistant Cloud, or is a local bridge (Emulated Hue) needed?
5. **Hardware on hand?** Classic ESP32 dev board, MAX3232 DB9-female
   module (must be MAX3232 3.3 V, not MAX232 5 V), 4 jumper wires,
   external USB power for the ESP32.
6. **2.4 GHz Wi-Fi network name?** (SSID only — see secrets rule below.)

## 2. Safety rules (non-negotiable)

- **Secrets never go in chat or in the repo.** Wi-Fi password, ESPHome
  API key, and fallback-AP password go only in a local `secrets.yaml`
  copied from `secrets.yaml.example`, filled in by the user on their own
  machine. Never ask the user to paste a password or key into the
  conversation. `secrets.yaml` is git-ignored; verify that before any
  commit/push.
- **Confirm before power actions.** Before toggling the projector switch
  for a test, tell the user what you're about to do and get a yes —
  someone may be watching it. Never cut mains power to the projector
  (no smart plug on its cord); OFF means standby so cooling fans run.
- **Never wire DB9 pins directly to the ESP32.** RS-232 is ±12 V; the
  MAX3232 level shifter is mandatory.
- **Power the ESP32 externally**, not from the projector's USB port,
  unless you've tested that the port stays live in standby. On the
  reference Optoma it dies in standby even in Active power mode — a
  dead board can't send "wake".

## 3. Pick the brand variant

- **Optoma:** use `projector-remote.yaml` (proven on GT2100HDR).
  9600 8N1, `~0000 1<CR>` on, `~0000 0<CR>` off, reply `P`/`F`.
- **BenQ:** use `projector-remote-benq.yaml` (untested on hardware;
  from BenQ's official RS232 guides). `<CR>*pow=on#<CR>` /
  `<CR>*pow=off#<CR>`, status query `<CR>*pow=?#<CR>`.
  **Check the projector's OSD baud-rate setting** (System Setup >
  Serial Port Setting) and set `baud_rate` in `brands/benq.yaml` to
  match — models default to 9600 or 115200 depending on generation.
- **Another brand:** copy a file in `brands/` to `brands/<brand>.yaml`,
  fill in baud rate and power command strings **from that exact model's
  manual** (command sets differ by brand and generation — never guess),
  and copy a top-level `projector-remote-<brand>.yaml` pointing at it.
  That's the whole porting job; `common.yaml` is shared.

Also check the manual for: DB9 pin assignment (usually 2=RXD, 3=TXD,
5=GND), and any standby setting that must be enabled for serial wake
(e.g. "Standby Mode: Active", "Communication On", network standby).

## 4. Wire it

| ESP32 | GPIO | → MAX3232 module (TTL side) |
|---|---|---|
| TX2 | GPIO17 | RXD |
| RX2 | GPIO16 | TXD |
| 3V3 | — | VCC |
| GND | — | GND |

Module DB9 plugs onto the projector's RS-232 port.
**If the projector never responds, swap the two signal jumpers** —
plug-in modules vary in whether they cross over internally. This was
required on the reference build and is the #1 wiring gotcha.

## 5. Configure and flash

1. User downloads/clones the repo **locally**. Never have them edit
   files in the GitHub web editor — that would publish their Wi-Fi
   password.
2. Copy `secrets.yaml.example` → `secrets.yaml` in the repo folder;
   user edits the copy locally (2.4 GHz SSID/password, fallback-AP
   password, API key). Confirm `.gitignore` covers `secrets.yaml`
   before any commit.
3. Validate: `esphome config projector-remote.yaml` (or `-benq` variant).
   Must print "Configuration is valid".
4. First flash over USB: `esphome run projector-remote.yaml`
   (or ESPHome dashboard → Install → USB). Later updates are OTA.
5. Wi-Fi changed/wrong later? The board falls back to its own AP
   ("Projector-Remote", password = `ap_password`) with a captive
   portal for entering new credentials — no reflash needed. First
   setup still requires `secrets.yaml`.
6. Optional bench loopback test before connecting to the projector:
   jumper DB9 pins 2–3 on the module, toggle the switch, confirm the
   exact command echoes in the ESPHome log. Remove the jumper after.

## 6. Home Assistant adoption

1. HA should discover the ESPHome device; add it when prompted (the API
   encryption key comes from `secrets.yaml` — user pastes it into HA
   directly, not into chat).
2. Entity will be named like
   `switch.projector_remote_projector_power`. Keep that naming or rename
   consistently everywhere (automations, voice exposure).
3. Optional nightly auto-off: adapt
   `examples/home-assistant-automation.yaml` (adjust entity ID/time).
4. Optional Alexa: Home Assistant Cloud exposure, or local Emulated Hue
   per `examples/emulated-hue.yaml` (expose only the projector switch).
   Then Alexa discovery, then test "turn on/off the projector".
   "Sleep"/"wake" phrasing needs Alexa routines pointing at the switch.

## 7. Verification tests (all must pass; report each result)

1. **Log check:** toggle the switch; ESPHome log shows the projector
   reply (`P` for Optoma; BenQ echoes/responds, "Unsupported item"
   means wrong command for that model).
2. **Sleep:** confirm with user first. OFF → picture dark, fans run
   ~10 s, standby LED settles.
3. **Wake:** ON → picture returns (~10 s on the reference unit).
4. **Rapid off→on:** OFF then immediately ON; the cool-down guard
   (15 s default) should hold the ON until the projector accepts it —
   it must not be silently dropped.
5. **State honesty:** the HA switch is optimistic; if the IR remote is
   used, HA won't know. Tell the user this limitation explicitly.
6. Report fixed / partial / not-fixed with the exact failing step —
   never claim success from config alone.

## 8. Troubleshooting

- **No reply at all:** baud mismatch (BenQ especially — check OSD),
  TX/RX not crossed (swap signal jumpers), wrong DB9 gender/pins,
  standby setting keeping the serial port asleep, MAX232 instead of
  MAX3232, module powered from 5 V instead of 3V3.
- **Device drops off Wi-Fi / disappears overnight:** check ESP32 power
  first — projector USB ports often die in standby; move to external
  USB power. Then check 2.4 GHz signal strength at the projector
  (often behind a screen/mount), DHCP reservation for the device, and
  the ESPHome log for reboot reasons. A fallback AP
  ("Projector-Remote") appears if Wi-Fi join fails.
- **`F` reply (Optoma) / "Unsupported item" (BenQ):** command reached
  the projector but isn't valid in its current state/model — check
  command strings against the exact manual, projector ID, and whether
  it's still in cool-down/warm-up.
- **Works on bench, fails at projector:** loopback proves ESP32+module;
  remaining suspects are crossover, baud, standby settings, and power.
