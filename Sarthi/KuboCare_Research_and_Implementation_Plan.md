# KuboCare → Sarthi: research, verdict, hardware realization and implementation plan

_Prepared 2026-11-22. Every fact carries a source tag `[S#]`; the full list with links, what was taken from each, and how well each was checked is in **`KuboCare_Sources.md`** (same folder). Anything without a tag is my own engineering judgement and says so._

---

## 0. Final verdict (read this first)

**What KuboCare is:** a mains-powered, Wi-Fi, wall/ceiling-mounted **60 GHz mmWave radar** box for seniors. It has no camera and no wearable. It detects falls, presence and bed exits. It measures heart and breathing rate without contact, tracks sleep, and senses temperature, humidity, air quality and light. It also has a mic and speaker for SOS and two-way voice. Alerts go to a caregiver dashboard and a family app [S1][S2][S7]. It is sold mainly B2B to senior-living facilities, and "Aging in Place" is marked "Coming Soon" [S1].

**Can Sarthi do the same?** **Yes, but not from inside the desk robot alone.** Three findings decide this:

1. **Radar fall detection needs the sensor on the ceiling.** Seeed's fall radar is "top-mount only" [S13][S15]. DFRobot's C1001 must be "directly above the test area … facing down" [S21]. Hi-Link's fall module family is also specified at 2.2–3.0 m [S25]. A robot on a table at ~0.75 m cannot be a radar fall detector.
2. **Contactless heart and breathing rate only works while the person is asleep in bed.** Seeed says: _"refrain from utilising the radar's respiratory and heart rate functions whilst seated at a desk or during exercise, as this may result in significant inaccuracies"_ [S10]. The documented geometry is 1 m above the bed head, tilted 45° down, with the chest within 1.5 m [S10].
3. **The radar must not move.** _"All current millimeter wave radar solutions are required to be mounted in a fixed position"_ [S15]. Sarthi pans its base and nods its head [S57], so any radar inside it is only usable while the robot is still.

**Recommendation: copy KuboCare's architecture, not its box.**

> **Sarthi robot = the brain, voice and response layer** (SOS, check-in dialogue, 4G calling, escalation chain, which are already in the Sarthi spec [S57])
> **+ 1 bedside Care Node** (vitals, sleep, bed exit)
> **+ 1–2 ceiling Fall Nodes** (bathroom and bedroom)
> **+ presence radar and room sensors inside the robot.**

This is the same split KuboCare itself shipped: room units plus "bedside modules" in Gen 2 [S2]. Sarthi adds things KuboCare only has on its roadmap: battery backup and a cellular uplink. KuboCare says those are planned for "next-gen" units, and its current device stops working without power or internet [S1][S2].

**Buy the radar algorithms; don't build them (yet).** Start with modules that run fall and vital-sign algorithms on the module itself: Seeed MR60BHA2 and MR60FDA2, DFRobot C1001. Each is a ₹3–4k part with ESPHome or Arduino support [S10][S12][S13][S19][S29]. KuboCare's real moat is its own AI, which "reconstructs a human skeleton from radar data alone" [S7]. Its team includes hardware, data-science and ML engineers [S3], and Gen 2 took about a year (Aug 2024 → Aug 2025) [S2]. Treat that as an optional Phase 4, not the starting point.

**Three things must be cleared before you sell anything (not needed for the prototype):**
- **Radio approval:** India's Equipment Type Approval (ETA) self-declaration route excludes radar [S44]. I could not confirm that 57–64 GHz is licence-exempt in India; TRAI was still consulting on V-band licence exemption in 2025 [S45]. A 24 GHz fallback exists: 24.00–24.25 GHz is in the 2024 short-range-device rules [S43], and Seeed's MR24BSD1 sleep radar works at 24.0–24.25 GHz [S28].
- **Medical-device scope:** CDSCO's medical-device software guidance covers software that "alerts, monitors" a disease or condition [S46][S47]. Market Sarthi as a wellness/assistance product, as the Sarthi catalogue already does for safety features [S57], and never interpret vitals. Get a regulatory opinion.
- **Data protection:** vitals and sleep data are personal data under the DPDP Act 2023 / Rules 2025, and health data raises the stakes [S48][S49][S50]. Consent must come from the senior, not only from the family.

**Rough prototype cost:** about **₹12–15k** in parts for one test home. This is my estimate from the prices in §5.1, and some of those prices are unverified.

---

## 1. How KuboCare works

### 1.1 What is verified (from their site and press)

| Aspect | What they say | Source |
|---|---|---|
| Sensing | "low-power millimeter-wave radar"; "Radar-based sensing for motion and vitals"; 60 GHz | [S1][S4][S7] |
| Form | Devices "mounted on walls or ceilings" in bedrooms and bathrooms; Gen 2 adds "Bedside modules" | [S1][S2] |
| No camera / no wearable | "without wearables or cameras"; "No Cameras, Just Smart Signals" | [S1][S4] |
| Audio | "two-way communication via an inbuilt mic and speaker"; Gen 2 "Audio-based module" | [S1][S2] |
| Falls | Bed, seated and standing falls; "Nuanced fall detection" (real vs suspected) since Nov 2024 | [S2] |
| Vitals | Heart rate and respiratory rate (Dec 2024), "No Contact Vitals", night resting HR | [S2] |
| Sleep | Bed enter/exit counts, toss and turn, restless nights; FAQ names REM/deep/light stages | [S2][S1] |
| Environment | AQI, humidity, temperature, light exposure | [S2] |
| Longitudinal | Activity score, wellness score, sleep quality, fall-risk assessment, gait analysis | [S1][S2] |
| Prediction | Pre-fall alerts / prevention are described in the FAQ as "actively working on", so this is **roadmap** | [S1] |
| Connectivity | Wi-Fi; "requires both external power and internet to function"; 5G SIM + UPS are next-gen | [S1] |
| Setup | "Set-up in 10 minutes", paired to dashboard + app | [S1] |
| AI claims | "reconstructs a human skeleton from radar data alone"; "99% reduction in false positives" (company claim, no method given) | [S7] |
| Company | Kubo Care Pvt Ltd, Bengaluru + San Francisco; founded 2024 out of Antler; AngelSpark investment in 2026 | [S5][S6][S7] |
| Certifications | Claims SOC 2; no medical certification is mentioned anywhere | [S1] |
| Pricing | Not published ("Pricing Inquiry" form) | [S1] |

### 1.2 How the technology works (general radar physics, not KuboCare-specific)

```
 FMCW chirps (60 GHz, wavelength ≈ 5 mm)
        │
        ▼
 Range FFT ──► which distance bins hold a person ──► PRESENCE / distance
        │
        ├─► Doppler + angle (multiple antennas) ──► point cloud (x, y, z, velocity)
        │        └─► height of the body's centre over time ──► standing → lying fast = FALL
        │        └─► ML on the point cloud (KuboCare: "skeleton") ──► posture, gait, fall type
        │
        └─► phase of the chest's range bin over time
                 chest moves mm (breathing) and sub-mm (heartbeat) → phase changes
                 band-pass ~0.1–0.5 Hz = breathing, ~0.8–2 Hz = heart ──► RR, HR
```
- TI's mmWave white paper describes the same two pipelines on one chip: fall detection, and splitting chest movement into heartbeat and breathing signals [S34].
- The fall logic in TI's people-tracking demo sat in the PC visualizer, not on the chip, so a "fall radar" is really radar plus a classifier [S35].
- Skeleton-from-radar is an established research line: mm-Pose (IEEE Sensors 2020) reports more than 15 joints from mmWave reflections [S36]. That is very likely what KuboCare means by "reconstructs a skeleton" [S7]. This link is my inference; they don't name their method.
- The band-pass frequency ranges above are textbook values, not from a cited source.

### 1.3 What is inferred (not stated by KuboCare)
- **Edge vs cloud split:** not disclosed. Likely layout: point-cloud and vitals DSP on the device, with classification and trends in the cloud. Their privacy policy only mentions AWS, and only for website data [S5].
- **Sensors per home:** not disclosed. Fall radars cover roughly a 2 m radius from the ceiling [S13][S20], so a bedroom plus a bathroom probably means at least 2 units.

### 1.4 Accuracy reality check
- Module vendors claim about 90% for fall recognition and for breathing/heart measurement, and label these as beta datasheet figures [S11][S16].
- A user forum thread documents unreliable falls and false falls on a ceiling-mounted MR60FDA2. False falls came from people walking upstairs, with a wooden ceiling flexing about 1 mm. No fix was posted [S15].
- A peer-reviewed sleep-lab study in older adults found contactless devices within MAE < 2.12 bpm for heart rate, and a bedside radar gave **breathing rate only** [S39]. A 120 GHz FMCW study reached 90.48% within ±2 breaths/min at 1 m, with 8 volunteers [S40].
- **Takeaway:** expect breathing rate to be solid, heart rate to be fair, and falls to need tuning plus a second signal. This is why §4.4 fuses radar with audio and a spoken check-in.

---

## 2. Gap analysis: KuboCare features vs Sarthi as specified

Sarthi spec reference = Product Feature Catalogue §7 [S57].

| KuboCare feature | Already in Sarthi spec? | How to add it | Where the sensor lives |
|---|---|---|---|
| Fall detection (radar) | Only **SR-S05 fall-sound check** (P1) | Ceiling Fall Node + fusion with fall-sound + spoken check-in | Ceiling (bathroom, bedroom) |
| Presence / no-activity | **SR-S04** (presence radar already planned) | 24 GHz presence radar in robot + presence from every node | Robot + nodes |
| Bed exit / night alerts | **SR-S06** night path light (radar) | Bedside node `bed: exit` event → path light + "not back in N min" rule | Bedside wall |
| Heart rate, breathing rate | — | Bedside vitals radar, **only while in bed and still** | Bedside wall |
| Sleep (duration, exits, restlessness) | SR-M08 sleep routine (reminders only) | Computed in the cloud from bed enter/exit + motion + vitals | Cloud |
| Environment (T, RH, light, AQI) | **SR-S09** weather/AQI alerts (from internet) | T/RH + light sensor in robot; optional PM2.5 | Robot base |
| SOS + two-way voice | **SR-S01/S02/S03** (better than KuboCare: 4G, escalation chain) | Reuse; radar falls trigger the same chain | Robot |
| Power/internet loss | **SR-S07** battery + 4G | Nodes need a small USB UPS (see §5.4) | Nodes |
| Caregiver dashboard / family app | App "Home", "Safety", "Health log" | Add a "Sleep & activity" card + trend charts | App |
| Gait, fall risk, pre-fall | — | Phase 4 only (raw point-cloud radar + ML) | Ceiling/wall |

---

## 3. Target architecture

```
 BEDROOM                               BATHROOM                    LIVING ROOM / BEDSIDE TABLE
 ┌──────────────────────┐   ┌─────────────────────────┐   ┌──────────────────────────────────┐
 │ Bedside Care Node    │   │ Ceiling Fall Node       │   │ SARTHI robot                     │
 │ 60 GHz vitals radar  │   │ 60 GHz fall radar       │   │ 24 GHz presence radar (head)     │
 │ (1 m above bed head, │   │ (2.2–3.0 m, facing down)│   │ T/RH + light (+PM2.5) in base    │
 │  45° down)           │   │ ESP32-C6, USB 5 V       │   │ mics, speaker, SOS button, 4G    │
 │ ESP32-C6, USB 5 V    │   └───────────┬─────────────┘   │ battery (SR-S07)                 │
 └──────────┬───────────┘               │                 └───────────────┬──────────────────┘
            │  Wi-Fi, MQTT 5/TLS (same gateway contract as Xelulu [S58]) │
            └──────────────────────────┬─────────────────────────────────┘
                                       ▼
                         CLOUD (existing gateway + broker)
          rules engine: fall fusion · no-activity · bed-exit · node-offline
          daily/weekly summaries: sleep, activity, night RR/HR trend, environment
                │                                       │
                ▼                                       ▼
   cmd → Sarthi "checkin" (speaks)          escalation chain SR-S03: push → voice call
                                            (e.g. Exotel connect-two-numbers API [S54]) → 112 option
                                       │
                                       ▼
                             Family app / caregiver view
```

**Phase 2 offline path:** a fall must still reach Sarthi when home internet is down, so the nodes also need a local link to the robot. There are two options, and the choice depends on decision D1 in §8:
- If Sarthi's main computer is Linux, run a local MQTT broker on the robot and have nodes publish to both brokers.
- If it is ESP32-class, use ESP-NOW from node to robot. ESP-NOW must share the router's Wi-Fi channel when used alongside Wi-Fi [S52][S53].

---

## 4. Implementation plan (software)

### 4.1 Contract delta (reuse the Xelulu gateway, add event types only)
The Xelulu spec already says the other products reuse "the same platform, gateway and cloud" [S58]. Each node is just another `device_id` (`kind: care_node`), bound to the senior's `household_id` at pairing. Topics stay `{product}/{device_id}/status|event|cmd|ack|ota` [S58].

New `event.type` values (device → cloud, same envelope as [S58] §3.3):
```json
{ "proto_ver":1, "ts":1764000000, "type":"presence", "data":{ "room":"bedroom", "present":true } }          // on change only
{ "proto_ver":1, "ts":1764000000, "type":"bed",      "data":{ "state":"enter" } }                          // enter | exit
{ "proto_ver":1, "ts":1764000000, "type":"vitals",   "data":{ "hr_bpm":64, "rr_bpm":14, "dist_cm":82, "n":60 } } // 1-min median, only in bed + still
{ "proto_ver":1, "ts":1764000000, "type":"fall",     "data":{ "room":"bathroom", "state":"suspected" } }   // suspected | cleared
{ "proto_ver":1, "ts":1764000000, "type":"env",      "data":{ "t_c":29.1, "rh":61, "lux":3, "pm25":48 } }  // every 5 min
```
New `cmd.action` (cloud → Sarthi): `checkin` → `{ reason:"fall"|"no_activity"|"bed_exit", room, timeout_s:30 }`. Sarthi asks "Are you okay?" and replies through the existing `ack` with `detail: "ok" | "help" | "no_response"`.

Rules:
- Raw radar data never leaves the node. Only these summaries are sent, which mirrors the "no raw audio stored" rule [S58].
- Events carry device timestamps and are deduped by `event_id`, as in [S58].

### 4.2 Node firmware
- **Phase 1 (zero custom code):** the Seeed kits ship with ESPHome on their XIAO ESP32-C6 [S10][S13], and ESPHome has the `seeed_mr60bha2` and `seeed_mr60fda2` components [S12][S14].
  - Add ESPHome's `mqtt:` block and remove `api:` or set `reboot_timeout: 0s`, otherwise the device reboots [S51].
  - Publish in the §4.1 envelope with `on_value` → `mqtt.publish_json`, or use a small cloud-side adapter that maps ESPHome state topics to envelopes.
  - **C1001** has no ESPHome component. Use DFRobot's Arduino library `DFRobot_HumanDetection` on any spare ESP32 [S19].
- **Phase 3 (own node PCB):** write the firmware in the same Arduino stack as `xelulu_fw`. A radar UART reader, the MQTT client from the robot firmware and OTA cover it.

### 4.3 Robot firmware additions
1. **Presence radar driver** (LD2410C, UART, parity NONE / 1 stop bit [S26]).
   - Publish `presence` on change.
   - **Discard readings while the base or head is moving, plus about 2 s after** (calibration knob), because a moving radar sees everything as motion [S15].
   - This feeds SR-S04 (no-activity) and SR-S06 (night light).
2. **Env sensor driver** (I2C T/RH + light; optional PM2.5 over UART). Publish every 5 min.
   - PM2.5 modules with fans make noise. Keep them away from the mics or duct them out of the back (my judgement).
3. **`checkin` command handler.** Reuses the SR-S05 dialogue ("Did you fall? Say 'I'm okay' or I will call Ravi" [S57]).
   - Max volume if the event's `room` ≠ the robot's room.
4. **Local fall path** (Phase 2): subscribe to node `fall` events locally (§3) so check-in and escalation work offline.

### 4.4 Cloud rules engine (the part that makes it trustworthy)
Fall fusion state machine. All timers are calibration knobs stored per household:
```
radar fall=suspected ──► wait 10 s ──► node still reports person present & no "cleared"?
   │                                     │no → log only (counts toward per-node false-alarm stats)
   │                                     ▼yes
   │                       +1 confidence if Sarthi heard a thud (SR-S05) within ±15 s
   ▼                                     ▼
 SOS button / voice "help" ──────► SEND cmd checkin (timeout 30 s)
 (skips straight to escalate)            ├─ "ok"          → log, notify family "fall-like event, said OK"
                                         ├─ "help"        → ESCALATE (SR-S03 chain)
                                         └─ no_response   → ESCALATE (SR-S03 chain)
```
Other rules:
- **No activity** (SR-S04): no `presence:true` from any node by HH:MM, or for > N h in the daytime → `checkin` → escalate.
- **Night bed exit:** `bed:exit` between 22:00 and 06:00 → robot turns on the night light. If there is no `bed:enter` and no presence in any room for 20 min → `checkin`.
- **Node offline:** a node misses `status` for > 45 s (existing gateway rule [S58]) → tell the family "Fall sensor in bathroom offline". KuboCare stops monitoring when power or internet drops [S1], so this must be visible.
- **Vitals:** **no medical thresholds.** Build a 14-night personal baseline (median ± band). If night-average RR or HR stays outside the baseline 3 nights running → wellness notice to family: "breathing at night is higher than usual, consider a check-up". Sarthi "never interprets readings" (SR-M06 [S57]).
- **Summaries:** nightly sleep card (in-bed time, exits, restless minutes, avg RR/HR, room temp) and a weekly trend. These feed SR-C05 "all well" status [S57].

### 4.5 App
Add to the Sarthi app's Home/Safety/Health tabs [S57]:
- a sleep and activity card
- 7- and 30-day trends
- per-node status and battery/UPS state
- false-alarm feedback buttons ("this was not a fall"); these labels are the training data for Phase 4
- a "what the family can see" switch for vitals, set by the senior (already in the spec's "Senior's privacy" [S57])

---

## 5. Hardware realization plan

### 5.1 Phase 1 prototype kit (one test home + bench)

| Item | Qty | Role | Price seen (verify at order) | Src |
|---|---|---|---|---|
| Seeed MR60BHA2 kit (60 GHz + XIAO ESP32-C6) | 1 | Bedside vitals, sleep, bed exit | ₹3,250 incl. GST at Robu ("Very Low Stock") | [S29] |
| Seeed MR60FDA2 kit (60 GHz + XIAO ESP32-C6) | 1 | Ceiling fall (candidate A) | ~₹3,333 at Fabtolab (**unverified** snippet) | [S30] |
| DFRobot C1001 (SEN0623) | 1 | Ceiling fall + sleep (candidate B) | ~US$29 at DFRobot; India price not found | [S22] |
| ESP32 board for the C1001 | 1 | Host | Spare from Xelulu stock | — |
| Hi-Link HLK-LD2410C (24 GHz presence) | 1 | Presence radar for the robot | ₹419 + GST at Probots (out of stock) | [S31] |
| Plantower PMS5003 | 1 | PM2.5 → indoor AQI (optional) | ₹1,769 (Hubtronics) to ₹2,022 (Robocraze) | [S32][S33] |
| I2C T/RH (SHT40 or AHT20) + light (BH1750) | 1 each | Temperature, humidity, light | Not priced (cheap commodity modules) | — |
| Good 5 V / ≥1 A USB adapters | 3 | Node power; Seeed lists "low-quality power supplies" as an interference source | Not priced | [S10] |
| Pulse oximeter + stopwatch (breath count) | 1 | Ground truth for the validation in §6 | Not priced | — |

Run the MR60FDA2 and the C1001 side by side. The forum reliability report [S15] is the reason to test two vendors before committing.

**Premium environment option:** Sensirion SEN66, a single I2C module covering PM, RH/T, VOC, NOx and CO₂ [S55]. Its little brother SEN55 has no CO₂ [S56].

### 5.2 Module facts you will design around

| Module | Band | Power | Interface | Function and range | Mounting | Src |
|---|---|---|---|---|---|---|
| MR60BHA2 | 60 GHz | 5 V/1 A in; 0.5 W standby / 0.8 W active (kit) | UART 115200 8N1 | HR/RR ≤ 1.5 m; presence 1.5–6 m; up to 3 people in presence (fw 1.6.4) | 1 m above bed head, 45° down, chest ≤ 1.5 m; **sleep only** | [S10][S11][S12] |
| MR60FDA2 | 60 GHz | same as above | UART 115200 8N1 | Fall + presence; 3×3×3 m; settings: install height, threshold, sensitivity | **Ceiling only**, 2.2–3.0 m, radius ≈ 2 m | [S13][S14][S15] |
| C1001 | 61–61.5 GHz, 6 dBm | 5 V, ≤ 100 mA | UART + IO1 (fall) / IO2 (presence) at 3.3 V | Sleep mode: chest 0.4–2.5 m; HR/RR 0.4–1.5 m (HR 60–100 bpm, RR 10–25/min); fall mode; 11 m max | Fall: directly above, facing down; DFRobot test at 2.7 m ≈ 4 m diameter fall zone | [S19][S20][S21] |
| HLK-LD6002 | 60 GHz | 3.1–3.5 V | UART | HR/RR ≤ 1.5 m (cheaper raw-module alternative) | Not documented | [S23][S24] |
| HLK-LD2410C | 24 GHz | per datasheet | UART (parity NONE, 1 stop) | Moving + still presence ≈ 6 m | Any; must be static while reading | [S26][S27] |
| MR24BSD1 | 24.0–24.25 GHz | 5 V | UART | Sleep ≤ 2.75 m, breathing ≤ 1.5 m (**no HR**) | Flat, non-metal housing | [S28] |

Firmware caveats:
- Seeed radar firmware can be bricked by a bad flash, and Seeed does not support bricked units [S10].
- Point-cloud output and custom detection ranges on the Seeed modules are a paid service [S10]. You get events, not raw data. This is fine for Phases 1–3 and is the reason Phase 4 needs a different radar.

### 5.3 Placement guide (per home)

| Node | Where | Rules |
|---|---|---|
| Bedside Care Node | Wall above the bed head, 1 m above the mattress, tilted 45° to the middle of the bed [S10] | One sleeper per node (couples = degraded vitals, document it). Keep curtains, plants and fans out of the beam: moving objects are listed interference [S10]. |
| Ceiling Fall Node, bathroom | Ceiling centre over the floor area between toilet and shower, 2.2–3.0 m [S13] | Measure the real height and enter it (`install_height`), then tune `height_threshold` [S15]. Splash-protect the node. Use a USB socket outside the wet zone (an electrician's job). |
| Ceiling Fall Node, bedroom | Ceiling, centred on the floor beside the bed (bed falls are a KuboCare category [S2]) | **Keep it away from the ceiling fan.** Rotating metal blades are moving objects in the beam (my judgement, based on the vendor's moving-object/vibration warnings [S10]). Test with the fan on. |
| Sarthi robot | Living room or bedside table, as already specified [S57] | Presence radar faces the room. It only gives presence, not falls or vitals. |

Why the bedroom and bathroom: studies consistently rank the bedroom, bathroom and stairs as the riskiest areas at home [S42], and 1 in 4 older adults fall each year (CDC, US data) [S41].

### 5.4 Robot integration (Sarthi body)

Sarthi's main computer isn't chosen yet (decision D1). The care layer needs very little from it:

| Part | Power | Bus | Placement in Sarthi |
|---|---|---|---|
| LD2410C presence radar | per datasheet | 1 × UART | **Head bezel, beside the camera**, so it faces where Sarthi faces. Not behind the display glass or a metal mesh. |
| T/RH + light sensor | 3.3 V | I2C (shared) | Base, near a vent, away from the speaker amp and battery heat. Light sensor gets a small window. |
| PM2.5 (optional) | 5 V supply (check datasheet) | 1 × UART | Back of base with its own inlet and outlet. Fan noise must not reach the mics. |
| (Option B only) vitals radar | 5 V | 1 × UART | Head bezel; used only while Sarthi is parked and still at the bedside. |

Mechanical rules:
- **Radome:** the plastic window over any radar should be about λ/2 thick in the material, or a whole multiple of it. An odd multiple of λ/4 gives maximum reflection [S37][S38].
  - At 60 GHz in plastic with εr ≈ 2.6, that is about **1.5 mm**. TI's lab used 2 mm ABS around 62 GHz [S37].
  - At 24 GHz it is about **3.9 mm**. Both figures are my arithmetic from λ = c/f; confirm with your plastic's εr.
  - The window must be flat, with no metallic paint and no foil.
- **Vibration:** the radar must not share a rigid mount with the speaker. Vibration is a listed interference source [S10], and Sarthi's speaker is in the base, so the radar goes in the head.
- **Radar spacing:** keep radars apart. "Multiple radars close together" is a listed interference source [S10].
- **Node power:** nodes are mains USB. Add a small USB UPS or a pass-through power bank per node so they survive short power cuts. Sarthi itself already has SR-S07 battery mode [S57].

### 5.5 Phase 3 custom "Sarthi Care Node" (productization)
- **One PCB, two variants:** ceiling (fall) and bedside (vitals).
- **Parts:** ESP32-C6 module, radar module (winner of the Phase 1 bake-off), T/RH sensor, status LED, USB-C 5 V in, LiPo or supercap hold-up for about 1 min to send a "power lost" event.
- **Optional:** mic + speaker so the check-in happens in the bathroom itself. KuboCare's units include mic and speaker [S1]. This is decision D3.
- **Enclosure:** flat radome per §5.4, ceiling mount with a tilt bracket for the bedside variant.
- **Certification:** WPC ETA (scrutiny route, since radar is excluded from self-declaration [S44]). Check BIS/EMC needs with a certification consultant.

---

## 6. Validation plan (exit criteria per phase)

The acceptance targets below are **my proposed targets**, not industry standards. Tighten them after the bake-off.

| Test | Method | Proposed pass target |
|---|---|---|
| Night breathing rate | 10 nights; 3× per night count breaths for 60 s and compare to the node's 1-min median | MAE ≤ 2 breaths/min |
| Night heart rate | Same nights; pulse oximeter on the finger, logged | MAE ≤ 5 bpm (the sleep-lab study got < 2.12 bpm with commercial devices [S39]) |
| Bed enter/exit | 50 scripted get-ups and lie-downs | ≥ 95% detected within 10 s |
| Scripted falls | Crash mat; forward, backward, sideways, slide off bed, slide off chair, slow collapse; 3 people × 10 each, in the coverage zone | ≥ 90% raised as `suspected` (vendor claims ~90% [S11][S16]) |
| False falls, activities | Sit, lie on bed, bend to pick up, sit on the floor deliberately, pet in room, **ceiling fan on**, shower running | Fusion-level false escalations ≤ 1/week/home |
| Empty-room false falls | 72 h with nobody in the room, fan cycling, people walking in other rooms | 0 escalations |
| End-to-end latency | Fall `suspected` → robot speaks the check-in | ≤ 15 s (10 s settle + transport) |
| Offline | Router unplugged → fall → robot check-in via the local path | Works (Phase 2 gate) |
| Power cut | Mains off → nodes on UPS keep reporting; Sarthi on battery | Works for ≥ 30 min |

Log every `suspected` / `cleared` / family "not a fall" label from day one. This is your dataset.

---

## 7. Phased roadmap

Durations are estimates for 1 embedded and 1 backend/app engineer, part-time on this.

| Phase | Weeks | Deliverables | Exit gate |
|---|---|---|---|
| **0 Buy + bench** | 1 | §5.1 kit ordered; broker up (existing NanoMQ stack); kits on ESPHome + MQTT | Live readings on a laptop |
| **1 Off-the-shelf pilot** | 2–5 | Nodes installed in one real home (team member's parent, with consent); cloud script for fall fusion + no-activity + phone call via Exotel [S54]; nightly summary email or JSON | §6 vitals and fall targets met by at least one fall radar; vendor chosen |
| **2 Sarthi integration** | 6–11 | Contract delta (§4.1); robot `checkin` + presence + env; local offline path; app cards; node-offline alert | All §6 rows pass, including offline + power cut |
| **3 Own Care Node** | 12–24 | PCB + enclosure + radome; firmware on the robot's stack; WPC/ETA + regulatory opinion; 5–10 home pilot | Certification route confirmed; pilot false-alarm rate in target |
| **4 (Optional) own radar AI** | 6+ months | Raw-data radar (TI IWR6843AOP: fall + vital-sign + people-tracking demos [S34][S35]); point-cloud posture/gait model (mm-Pose line [S36]); trained on Phase 1–3 labels | Beats the vendor module on your own dataset |

---

## 8. Open decisions (yours to make)

| # | Decision | Options | My default |
|---|---|---|---|
| D1 | Sarthi's main computer | ESP32-class (like Xelulu/Parth) vs a Linux board. The Sarthi spec's 7" screen, camera, video calls and 4G VoLTE [S57] point to Linux, and the Parth notes already say ESP32-S3 can't do camera/video [S59]. | Decide separately. The care layer only needs 1–2 UARTs + I2C, and it fits either. |
| D2 | Single device vs nodes | A: robot + bedside + ceiling nodes (full KuboCare parity). B: robot-only at the bedside (vitals, sleep, presence; **no radar falls**, only fall-sound) | **A** |
| D3 | Speaker/mic in the bathroom node | Yes (KuboCare does [S1]) vs rely on the robot's volume + SOS pendant SR-S08 | Pilot without; decide from Phase 1 check-in audibility |
| D4 | 60 GHz vs 24 GHz for the product | 60 GHz gives HR + better modules; 24 GHz is in India's notified SRD band [S43] (MR24BSD1: breathing + sleep, no HR [S28]) | Prototype on 60 GHz; let the regulatory opinion pick the product band |
| D5 | Market | Homes (Sarthi's plan) vs senior-living B2B (KuboCare's main market [S1]) | Homes |

---

## 9. Risk register

| Risk | Evidence | Mitigation |
|---|---|---|
| Radar falls are unreliable out of the box | Forum report: missed and false falls, no fix [S15] | 2-vendor bake-off; fusion with audio + check-in (§4.4); per-home tuning knobs |
| Vitals wrong when the person isn't lying still | Vendor warning [S10] | Only publish vitals when `bed=in` and no motion for 60 s |
| Two people in bed | Vitals modules target one chest (my judgement; presence counts up to 3 [S10]) | Document; flag "shared bed" in setup; trends only |
| Ceiling fans, curtains, upstairs footfall | Moving objects / vibration interference [S10][S15] | Placement rules §5.3; empty-room 72 h test |
| 60 GHz not licence-exempt in India; radar ETA scrutiny | [S44][S45] | Early consultant opinion; 24 GHz fallback [S28][S43] |
| Medical-device classification | [S46][S47] | Wellness wording; no diagnosis; baseline-change notices only |
| Health-data privacy | [S48][S49][S50] | Senior's own consent; summaries only, no raw radar; deletion/export (already a platform rule [S57]) |
| Supply / stock churn | Robu "Very Low Stock" [S29]; existing note that stock churns [S59] | Buy 2× of the winning module early; second-source the LD6002 [S23] |
| Vendor lock-in / no raw data | Point cloud is a paid service [S10] | Phase 4 path on TI raw-data radar |

---

## 10. What you need (summary checklist)

- **Parts:** §5.1 kit (about ₹12–15k, estimate). Later, a node PCB + enclosure.
- **Skills:**
  - Embedded: ESPHome/Arduino, UART drivers, MQTT
  - Backend: rules engine + summaries on the existing gateway
  - App: cards + trends
  - Later: an ML engineer (Phase 4), a certification/regulatory consultant (Phase 3), an electrician for ceiling sockets
- **Test gear:** crash mat, pulse oximeter, a willing pilot home, 2–4 weeks of nights.
- **Documents to update once you approve:** Sarthi catalogue §7.3 (add radar fall nodes, vitals and sleep features); a Sarthi software delta spec (event types §4.1); a Sarthi BOM.
