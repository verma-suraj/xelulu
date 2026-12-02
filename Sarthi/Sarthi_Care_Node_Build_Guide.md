# Sarthi Care Nodes: what to buy, how to build, how to reach an MVP

_Prepared 2026-11-25. Follows `KuboCare_Research_and_Implementation_Plan.md` (same folder), which holds the background, the cloud contract (§4.1) and the full validation targets (§6). New sources are tagged `[N#]` (list at the end). Old tags `[S#]` point to `KuboCare_Sources.md`. Prices come from search snippets: **re-check them before you order.** Anything marked _estimate_ is my own guess._

---

## 0. The short answer

1. **The "fixed node" goes 2.6–2.8 m above the floor, not 3–4 m.** No low-cost fall radar is rated above about 3.0 m (§1). If the ceiling is 3–4 m high, hang the node on a short rigid **drop rod**, the way a fan hangs on its downrod. Then the same node works in any room.
2. **One node design, two jobs.** XIAO ESP32-C6 + a 60 GHz radar module + USB-C 5 V + a 3D-printed case.
   - **Ceiling Fall Node:** points straight down, on the ceiling or a drop rod. Detects falls, presence, someone lying still, and a long stay in the bathroom.
   - **Bedside Node:** on the wall 1 m above the mattress, tilted 45°. Gives breathing and heart rate during sleep, and bed enter/exit.
3. **The prototype hardware is the MVP hardware.** You buy production-grade modules once. Only the case, the mount and the software get better between prototype and MVP. The first part you would throw away is the carrier board, which a custom PCB replaces **after** the MVP (§10).
4. **Hub:** use your PC (NanoMQ is already set up in `C:\xelulu\.tools`) for the prototype. For the MVP, the same Python rules script moves to a **Raspberry Pi 5** in the senior's home. If you pick Linux for decision D1, that Pi later becomes Sarthi's brain.
5. **Alerts for the MVP:** a Telegram bot to the family group, escalating if nobody taps "I'm on it". The robot's spoken check-in comes later, once the robot exists.
6. **Cost, one pilot home:** about **₹23–25k** for the prototype, including a two-vendor bake-off, test gear and power backup. Add about **₹9k** for the Pi hub. After the bake-off, one node costs about **₹5.7–6.7k** including its UPS, and the bedside node costs the same (_estimates_ built from the prices in §3).
7. **Time:** about 5–6 weeks to an MVP running in one real home, for one person part-time (_estimate_, §6).

---

## 1. The height question (why not 3–4 m)

| Module | Rated mounting | Coverage | Src |
|---|---|---|---|
| Seeed MR60FDA2 | Ceiling, 2.2–3.0 m | radius ≈ 2 m | [S13] |
| ESPHome driver for the MR60FDA2 | Lets you pick only **2.4, 2.5 … 3.0 m** | — | [N1] |
| DFRobot C1001 | Height set in **cm** in code; the example uses 270 cm | DFRobot test at 2.7 m: ≈ 4 m diameter fall zone | [N2][S20] |
| Hi-Link HLK-LD6002C | Ceiling, 2.2–3.0 m | radius ≤ 2 m | [N3] |
| Milesight VS373 (finished product) | 2.3–3.0 m | — | [N4] |
| Creatrol eldercare radar (finished product) | 2.0–3.2 m | 5×6 m at 3 m | [N5] |

None of them is rated for 3.5–4 m. Above the rated range the radar sees the body from further away with fewer reflections, so fall detection gets worse.

**What Indian rooms look like:** the minimum clear height for habitable rooms is 2.75 m. Bathrooms and WCs can be as low as 2.0–2.2 m, depending on the local bye-law [N6]. So most bedrooms fit the 2.6–2.8 m sweet spot with a flush ceiling mount. Old houses with 3–4 m ceilings need a drop rod. Low bathrooms (below about 2.3 m) are **below** the range. That is a test item (§9), not something to assume.

**Rule for every Ceiling Fall Node:** radar face at **2.6–2.8 m above the floor**, pointing straight down. Then enter that measured height into the node.

| Ceiling height | Mount | Rod length (ceiling − 2.7 m) |
|---|---|---|
| 2.4–3.0 m | Flush on the ceiling (enter the real height) | 0 |
| 3.0–3.3 m | Short rod | 0.3–0.6 m |
| 3.3–4.0 m | Rod. Use metal (GI/aluminium) above 1 m: PVC sways | 0.6–1.3 m |
| > 4.0 m | Rod > 1.3 m sways. Use a false-ceiling panel or a wall bracket arm instead | — |

TI says high wall mounts (above 2.5 m, tilted down) can also do fall detection in small rooms with its raw-data radars [N7]. That needs your own algorithm, so it stays in Phase 4 of the main plan.

---

## 2. What the MVP does (and doesn't)

**MVP features (all from the nodes + hub, no robot needed):**

| # | Feature | Comes from | Reliability (my judgement) |
|---|---|---|---|
| M1 | **Fall alert** (bedroom, bathroom) | Ceiling node: fall event + "person still there after N s" | Needs tuning; this is the bake-off item |
| M2 | **Bathroom too long** (e.g. > 40 min, setting) | Ceiling node presence | High. Catches falls the radar misses |
| M3 | **Lying still on the floor** | C1001 "static residency" [N2] | To be tested |
| M4 | **Night bed exit, not back in 20 min** | Bedside node bed in/out | High |
| M5 | **No activity** (nobody seen by a set hour of the day) | All nodes' presence | High |
| M6 | **Node offline / power lost** | Missing heartbeat | High |
| M7 | **Nightly sleep card** (time in bed, exits, average breathing/heart rate) | Bedside node | Breathing fair-good, heart rate fair [S39] |
| M8 | **Family alert + escalation** | Hub → Telegram group, escalates if nobody taps "I'm on it" in 3 min | High (needs internet) |

**Left out of the MVP:** the voice check-in ("are you okay?"), which needs the robot. Also phone calls (Exotel needs business KYC [S54]), a 4G fallback, the app UI, gait and fall risk, and certification. Add them in that order after the MVP.

---

## 3. Everything you need

### 3.1 Electronics (prototype = MVP parts)

| # | Item | Qty | Role | Price seen | Src |
|---|---|---|---|---|---|
| 1 | **DFRobot C1001 (SEN0623)** 60 GHz | 2 | One ceiling (fall mode), one bedside (sleep mode). Same part, different mode | ₹2,044 + GST at Evelta (in stock, ships from Mumbai) | [N8] |
| 2 | **Seeed XIAO ESP32-C6** | 3 | Brain of each C1001 node (+1 spare) | ₹619 incl. GST at Robocraze (stock varies, ₹500–800 elsewhere) | [N9] |
| 3 | **Seeed MR60FDA2 kit** (radar + XIAO ESP32-C6 + LED + light sensor + button, ready-made) | 1 | Fall bake-off vs the C1001 | ₹3,166 at Fabtolab (₹3,333 in another snippet) | [N10] |
| 4 | **Seeed MR60BHA2 kit** | 1 | Vitals bake-off vs C1001 sleep mode | ₹3,250 incl. GST at Robu | [S29] |
| 5 | Branded 5 V / 2 A USB adapter | 3 | Node power. Seeed lists poor power supplies as an interference source [S10] | ~₹400 each (_estimate_) | — |
| 6 | USB-C cable, 3 m | 3 | Ceiling run | ~₹300 each (_estimate_) | — |
| 7 | **5 V mini UPS** (router type, USB out) | 2 | Keeps nodes alive in power cuts | ₹1,398–2,451 (Starwatt 5 V); Resonate CRU5V also fits | [N11] |
| 8 | Active 5 V buzzer + BC547 + 1 kΩ | 3 | Local beep when a fall is confirmed (optional) | ~₹30 each (_estimate_) | — |
| 9 | Small perfboard, female headers, JST/Dupont wire | — | C1001 ↔ XIAO carrier | ~₹200 (_estimate_) | — |

Why the C1001 is the main pick and the Seeed kits are the challengers:
- **C1001:** one SKU for both jobs (fall mode or sleep mode), cheapest, in stock in India. It has a fall-confirm delay, a lying-still timer and height in cm [N2]. Downside: no ESPHome driver yet [N12], so you write Arduino code. That is your stack anyway.
- **MR60FDA2:** zero wiring and ESPHome out of the box. It can mask an **alarm area** (`setAlamArea`), which keeps the bed out of the fall zone [N13]. Downside: a forum report of missed falls, false falls, and still people reported as "not present" [S15].
- Whichever wins the bake-off becomes the MVP part. **Both run on the same XIAO ESP32-C6**, so the firmware and case design carry over either way.

### 3.2 Hub

| Stage | Hub | Cost |
|---|---|---|
| Prototype (bench + first home tests) | Your PC: NanoMQ (already in `C:\xelulu\.tools`) + Python rules script | ₹0 |
| MVP (lives in the pilot home) | **Raspberry Pi 5 4 GB** (₹5,799–6,149 at Robocraze [N14]) + official 27 W PSU + 32 GB microSD + case with fan + USB speaker. Runs Mosquitto + the same script | ~₹9k total (_estimate_ apart from the Pi) |
| Pilot home's router | Mini UPS on the router if it has none [N11] | ₹1.4–2.5k |

### 3.3 Mechanical

| Item | For |
|---|---|
| 20 mm PVC electrical conduit + coupler + round PVC junction box (the "fan box" kind) + 2× 6 mm rawl plugs and screws | Drop rod. The USB cable runs inside the rod |
| GI/aluminium tube instead of PVC | Rods longer than 1 m |
| PVC cable raceway (casing-capping), 3–4 m | Cable from the ceiling down the wall to the socket |
| 3D-printed case in **PETG or ASA, not PLA**. PLA softens around 55–60 °C, and a top-floor ceiling slab in summer gets close (my judgement) | Each node |
| Bedside tilt bracket (printed, 45°) | Bedside node |

### 3.4 Tools and test gear

- Soldering iron, multimeter, USB-C data cable
- Measuring tape or laser distance meter (you must enter the true height)
- Drill with a 6 mm masonry bit, ladder
- **Test rig:** a 2.8–3 m photo light stand with a boom arm. It holds a node 2.2–3.0 m above any floor without drilling, so you can test in any room. Clamp it well: the radar must not wobble [S15]. About ₹2k (_estimate_)
- Crash mat or an old mattress for scripted falls (healthy young testers only, **never the senior**)
- Pulse oximeter + stopwatch (ground truth for heart and breathing rate)
- A 3D printer, or a local printing service

### 3.5 Software and accounts

- `arduino-cli` + ESP32 core 3.x (already on your PC). Board `esp32:esp32:XIAO_ESP32C6`
- Libraries: `DFRobot_HumanDetection` [N2], Seeed `Seeed-mmWave-library` [N13], ESP-IDF `mqtt_client.h` (already used in `xelulu_fw/src/net/Net.cpp`)
- ESPHome (web flasher is enough) for the Seeed kits on day 1
- Python 3 + `paho-mqtt` + `requests` on the hub
- A Telegram bot (free, from @BotFather) + a family group
- Later: Exotel account (KYC) for phone calls [S54]

### 3.6 People

- You: firmware + rules script
- An electrician, for one visit per home: ceiling anchor, raceway, a socket near the bathroom **outside the wet zone**
- A pilot family with written consent **from the senior**, not only the children [S48]
- 2–3 friends for scripted falls

---

## 4. The node: how to make it

### 4.1 Wiring (C1001 + XIAO ESP32-C6)

```
 USB-C 5 V ─► XIAO ESP32-C6
               5V  ──────────► C1001 VIN (5 V, ≤ 100 mA [S19])
               GND ──────────► C1001 GND
               D7 (RX) ◄───── C1001 TX      UART 115200 8N1
               D6 (TX) ──────► C1001 RX
               D0 ◄────────── C1001 IO1     fall line, 3.3 V (backup signal)
               D1 ◄────────── C1001 IO2     presence line, 3.3 V
               D2 ─ 1 kΩ ─► BC547 base ─► 5 V buzzer (optional)
```
- Power use: about 1 W per node (C1001 ≤ 0.5 W + ESP32-C6 on Wi-Fi). A 5,800 mAh mini UPS (~21 Wh) should last roughly 15–18 h (my arithmetic).
- The MR60FDA2 and MR60BHA2 kits need no wiring. They come assembled with their own XIAO [S13][S10].
- Mount the radar on the carrier **flat and rigid**. Vibration and wobble show up as motion [S10].

### 4.2 Case and radar window

- Radar window: flat, no paint, no metal, no foil.
  - Make it **≈ 1.5 mm thick** (half a wavelength in plastic at 60 GHz), or very thin (< 0.3 mm). Avoid ~0.75 mm: a quarter wavelength reflects the most [S37][S38].
  - Keep it parallel to the radar face and a few mm away.
- **Check it:** log presence distance and the fall test with and without the lid. If the lid changes the results, change its thickness.
- Seeed publishes a case STL for its kits [S13]. Draw your own for the C1001 carrier, with one shell and two lids: a ceiling lid with a rod socket and a bedside lid with the 45° bracket.
- Bathroom: cable enters from the top with a drip loop, silicone at the rod joint, and the node away from the shower's direct spray. Water flow and water film are listed interference sources [S13].
- LED: **off by default.** A light in the bedroom at night is a bug.

### 4.3 Firmware (one sketch, `sarthi_node`, Arduino)

Reuse from `xelulu_fw`:
- `Net.cpp` (esp-mqtt client)
- `Portal.cpp` (setup hotspot + web page; still untested on hardware)
- `Ota.cpp`

Add:
1. **Radar driver, chosen at compile time:** `RADAR_C1001` / `RADAR_MR60FDA2` / `RADAR_MR60BHA2`.
2. **Role, chosen in config:** `ceiling` → C1001 fall mode, `bedside` → C1001 sleep mode.
   - After changing C1001 settings, the code **must call `sensorRet()`**, or the sensor may stop working [N2].
3. **Settings over MQTT `cmd` (all calibration knobs):**

   | Setting | Default | Range | Note |
   |---|---|---|---|
   | `install_height_cm` | measured | — | Enter the real measured height |
   | `fall_sensitivity` | — | 0–3 | |
   | `fall_confirm_s` | 5 s | — | DFRobot example uses 5 s [N2] |
   | `residence_s` | 200 s | — | DFRobot example uses 200 s [N2] |
   | `unmanned_s` | — | — | |
   | Bed exclusion area | — | — | MR60FDA2 only |

4. **Topics** `sarthi/<device_id>/status|event|cmd|ack` (main plan §4.1):
   - `status` every 15 s: fw, rssi, uptime, `radar_ok`, role, height.
   - `event` only on change:

     | Event | Values / fields | Note |
     |---|---|---|
     | `presence` | | |
     | `fall` | `suspected` / `cleared` | |
     | `still` | | C1001 residency |
     | `bed` | `enter` / `exit` | |
     | `vitals` | 1-min median of hr, rr, distance | Only while the person is in bed and still |

5. **Watchdog:** if the radar UART goes quiet for more than 60 s, report `radar_ok:false` and re-init the radar. If that fails, reboot.
6. **Local fallback:** if MQTT is down when a fall is confirmed, beep the buzzer pattern anyway.

### 4.4 Hub software (`care_rules.py`, about 200 lines)

```
 fall:suspected ──► wait fall_confirm (20 s) ──► still present / still? ──no──► log only
                                                       │yes
                                                       ▼
                         Telegram to family group: "Possible fall – Bathroom 10:42"
                         buttons [I'm on it] [False alarm]   ← labels = your dataset
                                                       │ no tap in 3 min
                                                       ▼
                         Re-alert everyone every 2 min until acked (+ Exotel call later)
```
Other rules:

| Rule | Trigger | Action |
|---|---|---|
| Bathroom dwell | > 40 min | Alert |
| Night bed exit | `bed:exit` 22:00–06:00, no `bed:enter` and no presence anywhere for 20 min | Alert |
| No activity | No presence from any node by 10:00 | Alert |
| Node offline | No `status` for 60 s | Alert ("Bathroom sensor offline") |
| Nightly sleep card | 08:00 | Send the card. Wellness wording only, no medical thresholds (main plan §4.4) |

- All timers are per-home settings in one JSON file.
- The same script runs on your PC (against NanoMQ) and on the Pi (against Mosquitto). The only change is the broker address.

---

## 5. Installing in a home

| Node | Where | Rules |
|---|---|---|
| Bathroom Ceiling Node | Over the floor between toilet and shower, 2.6–2.8 m above the floor (rod if needed) | **Geyser:** keep the big metal tank out of the radar's view; metal and mirrors are listed interference [S13]. **Exhaust fan:** moving blades must be out of view. **Power:** adapter + UPS on a socket **outside** the bathroom; only 5 V goes in. |
| Bedroom Ceiling Node | Over the **floor beside the bed**, not over the bed | A person lying on a 0.5 m bed is close to the default 0.6 m "fallen" height threshold [N1]. Mask the bed (MR60FDA2 alarm area) or move the node off the bed. |
| Bedside Node | Wall above the bed head, 1 m above the mattress, 45° down, chest ≤ 1.5 m [S10] | One sleeper per node. Curtains, plants and fans out of the beam [S10]. |

**Ceiling fan rule** (my geometry, from the radar's ~100° field of view [S19]):
- If the blades are below the radar face, the horizontal gap from the node to the nearest blade tip must be **more than 1.7× the vertical gap**.
- Keep the node out of the fan's air column: the downdraft can make a rod swing.
- Always run the 72 h empty-room test **with the fan on**.

**Radar spacing:** never run two 60 GHz radars next to each other ("multiple radars close together" is listed interference [S13]). During the bake-off, test one module at a time on the same rig.

**Height step (every node):**
1. Measure floor to radar face with a tape or laser meter.
2. Set `install_height_cm` to that value.
3. On the C1001, compare against `dmAutoMeasureHeight()` [N2].
4. Do 5 scripted falls and 5 "lie on the bed / sit on the floor" moves, then adjust sensitivity.

---

## 6. The process, step by step

| Stage | Time (_estimate_) | What you do | Done when |
|---|---|---|---|
| **0. Order** | days 1–4 | Buy §3.1 items 1–9, the test rig, PETG prints, mount parts | Parts on the bench |
| **1. Bench** | days 3–7 | Seeed kits: power up, join ESPHome, watch readings live. C1001: flash DFRobot's `fall.ino` and `sleep.ino` examples on a XIAO, watch Serial [N2]. Wire the C1001 carrier (§4.1) | Each radar reports presence and distance on your desk |
| **2. Rig tests** | week 2 | Node on the light stand at 2.7 m, crash mat underneath. Run the scripted falls + false-alarm activities from main plan §6 for **each** fall radar, one at a time. Bedside: 3 nights on yourself with a pulse oximeter + breath counts | **Bake-off winner chosen** for fall and for vitals |
| **3. Firmware + rules** | weeks 2–3 | `sarthi_node` (§4.3) on the winner; `care_rules.py` (§4.4) on the PC; Telegram bot | Fall on the mat → Telegram on your phone in ≤ 30 s |
| **4. Case + mount** | week 3 | Print the cases, check the lid (§4.2), build the drop rod for the real ceiling height | The lid doesn't change the results; the rod passes a tap test (no sway) |
| **5. Install** | week 4 | Electrician visit; bathroom + bedroom ceiling nodes, bedside node, Pi hub, UPS on nodes + router | All nodes `status` green for 24 h |
| **6. Pilot + tune** | weeks 4–6 | 2 weeks of real life. The family labels every alert. Tune height, sensitivity and timers per room. Empty-room 72 h with fan + geyser + shower | Main plan §6 targets met; ≤ 1 false escalation per week |
| **MVP freeze** | end of week 6 | Tag the firmware + script, write the per-home settings file, record the install photos | **MVP = this exact hardware, firmware and script** |

---

## 7. MVP acceptance checklist

| Check | Target |
|---|---|
| Scripted falls in the coverage zone | ≥ 90% raise `suspected` |
| Fall → Telegram | ≤ 30 s |
| Bathroom dwell, bed-exit, no-activity rules | Fire correctly in scripted tests |
| False escalations in real life | ≤ 1 / week / home |
| Empty room, 72 h (fan, geyser, shower) | 0 escalations |
| Night breathing rate | MAE ≤ 2 /min (vs counting) |
| Night heart rate | MAE ≤ 5 bpm (vs oximeter) |
| Power cut | Nodes keep reporting ≥ 30 min on UPS |
| Unplug a node | "Offline" alert ≤ 90 s |

These are my proposed targets, not standards. The detail is in main plan §6.

---

## 8. Safety, legal, privacy (minimum for a pilot)

- **Electrical:** only 5 V goes onto the ceiling and into the bathroom. No mains inside the node. Use branded adapters.
- **Words:** call it a "safety assistant", never a medical device. No diagnosis, no medical thresholds on vitals [S46][S47]. DFRobot itself says the C1001 is not a certified medical device [N12].
- **Consent** from the senior. Data stays as summaries; raw radar data never leaves the node [S48].
- **Selling** (not needed for the pilot): radar ETA scrutiny and the open India 60 GHz question; see main plan §0 and decision D4 [S44][S45].

---

## 9. Risks specific to this build

| Risk | What to do |
|---|---|
| Bathroom ceiling below ~2.3 m (out of range) | Test on the rig at 2.2 m first. If the C1001 fails at 2.2 m, try the MR60FDA2 (rated from 2.2 m [S13], though ESPHome only offers 2.4+ [N1]; the Arduino library takes any value [N13]) |
| Rod sways (long rod, fan downdraft) | Metal tube above 1 m, keep out of the fan column, tap test, empty-room test |
| Still person reported "not present" (seen on the MR60FDA2 [S15]) | Bathroom-dwell rule M2 still fires. C1001 residency is the second signal |
| Wi-Fi weak at ceiling level / through bathroom walls | Check `rssi` in `status` during the install; aim for better than −75 dBm (my rule of thumb); add a repeater if needed |
| Internet down = no Telegram | MVP: buzzer + hub speaker siren. Next: 4G dongle on the Pi, Exotel call |
| India stock churn | Buy 2× the bake-off winner as soon as it wins |

---

## 10. What carries over (prototype → MVP → product)

| Part | Prototype | MVP | Product (after the MVP) |
|---|---|---|---|
| Radar module | C1001 / MR60 kit | **same** (winner) | same, or a 24 GHz variant if the regulatory route needs it (D4) |
| MCU | XIAO ESP32-C6 | **same** | XIAO soldered onto a custom PCB, or an ESP32-C6 module |
| Carrier | Perfboard | Perfboard (tidy) | Custom PCB (radar + MCU + buzzer + USB-C + hold-up cap) |
| Firmware | Examples → `sarthi_node` | **same** `sarthi_node` | Same + signed OTA |
| Case / mount | PETG print, rod | Refined print, same rod | Moulded case, same mount |
| Hub | PC | Raspberry Pi 5 | Sarthi robot (Linux brain) + cloud |
| Alerts | Telegram | Telegram + escalation | Family app + Exotel calls + robot voice check-in |

---

## 11. Sources (new in this guide)

| ID | Source | Status | Used for |
|---|---|---|---|
| N1 | ESPHome `seeed_mr60fda2` source: https://github.com/esphome/esphome/blob/dev/esphome/components/seeed_mr60fda2/seeed_mr60fda2.cpp | READ (source code) | `INSTALL_HEIGHT` = 2.4…3.0 m; `HEIGHT_THRESHOLD` 0.0–0.6 m (default 0.6 m per docs); sensitivity 3/15/30 |
| N2 | DFRobot_HumanDetection library + `examples/fall/fall.ino`: https://github.com/DFRobot/DFRobot_HumanDetection | READ (source code) | `dmInstallHeight(270)` in cm, `dmFallTime(5)` s, `eResidenceTime` 200 s, sensitivity 0–3, `sensorRet()` required after settings, `dmAutoMeasureHeight()`, fall/sleep modes |
| N3 | Openelab, HLK-LD6002C: https://openelab.io/products/detection-radar-module-hlk-ld6002c | SNIPPET | 2.2–3.0 m ceiling, radius ≤ 2 m |
| N4 | Milesight VS373 datasheet: https://resource.milesight.com/milesight/iot/document/vs373-datasheet-en.pdf | SNIPPET | 2.3–3.0 m install height |
| N5 | Creatrol 60G eldercare radar: https://creatrolsensor.com/products/60506208 | SNIPPET | 2.0–3.2 m ceiling, 5×6 m at 3 m |
| N6 | NBC-based bye-law summaries: https://infralens.in/code/NBC-2016-Part-3-2016 , https://www.studiomatrx.org/guides/bathroom-building-regulations-india | SNIPPET | Habitable rooms 2.75 m; bathrooms 2.0–2.2 m by bye-law |
| N7 | TI SWRA758, mounting guide for mmWave people sensing: https://www.ti.com/document-viewer/lit/html/SWRA758 | SNIPPET | Wall mounts typically above 2.5 m; ODS layout best for fall detection in small rooms; overhead = middle of the room |
| N8 | Evelta, DFRobot brand page: https://evelta.com/dfrobot/ | SNIPPET | C1001 ₹2,044 ex GST, 11 in stock, ships from Mumbai |
| N9 | Robocraze, XIAO ESP32-C6: https://robocraze.com/products/seeed-studio-2-4ghz-wi-fi-6-xiao-esp32-c6-development-board | SNIPPET | ₹619 incl. GST (stock 0 on that listing) |
| N10 | Fabtolab, MR60FDA2 kit: https://fabtolab.com/seeed-mr60fda-60ghz-mmwave-fall-detection-sensor-kit-xiao-esp32c6 | SNIPPET | ₹3,166, in stock |
| N11 | 5 V mini UPS listings: https://www.flipkart.com/starwatt-wifi-router-mini-ups-5v-usb-power-adaptor-uninterrupted-backup/p/itm4f2dc976be6f1 , https://st.robu.in/?p=2083144 | SNIPPET | Starwatt 5 V ₹1,398–2,451 (5,800 mAh); Resonate CRU5V 5 V/2 A, 4,000 mAh |
| N12 | Home Assistant forum, C1001 thread: https://community.home-assistant.io/t/new-dfrobot-mmwave-sensor-not-working/833268?page=2 ; DFRobot selection guide https://www.dfrobot.com/blog-22042.html | SNIPPET | No finished ESPHome component for the C1001; DFRobot's verified ESPHome YAML is for the C4002; "not a certified medical device" |
| N13 | Seeed mmWave Arduino library: https://github.com/Seeed-Projects/Seeed-mmWave-library (`src/SEEED_MR60FDA2.h`) | READ (source code) | `setInstallationHeight(float)`, `setThreshold`, `setSensitivity`, `setAlamArea(XL, XR, ZF, ZB)`, `getFall`, `getHuman` |
| N14 | Robocraze, Raspberry Pi 5 4 GB: https://robocraze.com/products/raspberry-pi-5-4gb | SNIPPET | ₹5,799 (sold out) / ₹6,149 on the category page |
