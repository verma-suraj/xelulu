# Sources for `KuboCare_Research_and_Implementation_Plan.md`

All accessed **2026-11-22**. The `[S#]` tags match the plan.

**How each source was checked**
- **READ:** the page was fetched and read. Quotes in the plan come from it.
- **PARTIAL:** the page was fetched but cut off, so part of it came from an automated summary.
- **SNIPPET:** only a search-engine extract was seen. **Open the link and verify before relying on it.**
- **FAILED:** the fetch was blocked. Only the search snippet was used.

---

## A. KuboCare: primary (company's own claims, unaudited)

| ID | Source | Status | Used for |
|---|---|---|---|
| S1 | KuboCare home page: https://kubocare.com/ | READ | Product overview, "Ambient Care. Always On.", "without wearables or cameras", features, FAQ (mmWave radar, mic + speaker, needs power + internet, 5G/UPS are next-gen, prediction is "actively working on"), 10-min setup, segments (Aging in Place "Coming Soon"), SOC 2 claim, SOS "under a second", "1 in 4 seniors" claim, San Francisco + Bangalore |
| S2 | KuboCare product page: https://kubocare.com/product/ | READ | Fall types (bed, seated, standing), "Nuanced fall detection", timeline Aug 2024 → Gen 2 Aug 2025, Gen 1/Gen 2 feature lists ("Bedside modules", "Audio-based module"), vitals, sleep, environment (AQI, humidity, temperature, light) |
| S3 | KuboCare about page: https://kubocare.com/about-us/ | READ | Founders, team roles (hardware, data scientist, ML engineer, embedded engineer), vision |
| S4 | KuboCare lab page: https://kubocare.com/lab-and-innovation/ | READ | "Radar-based sensing for motion and vitals", "No Cameras, Just Smart Signals" |
| S5 | KuboCare privacy policy: https://kubocare.com/privacy-policy/ | READ | Legal entity "Kubo Care Private Limited", Bengaluru registered office, AWS (website/project data), no device-data retention terms |

## B. KuboCare: third-party coverage

| ID | Source | Status | Used for |
|---|---|---|---|
| S6 | Antler, "Investing in Kubo Care" (27 Jun 2024): https://www.antler.co/blog/investing-in-kubo-care-disrupting-age-old-elder-care | READ | Antler residency origin, founders' background, pivot to hardware fall detection, 2024–25 install targets |
| S7 | MENA Startup Digest, "UAE's AngelSpark invests in healthtech startup Kubo Care" (May 2026): https://menastartupdigest.com/uaes-angelspark-invests-in-healthtech-startup-kubo-care/ | READ | "proprietary 60GHz mmWave radar", "reconstructs a human skeleton from radar data alone", "99% reduction in false positives" (claim), India/Japan/US presence, founded 2024 |
| S8 | YourStory Tech30, "Kubo Care uses radar technology…" (Oct 2026): https://yourstory.com/2026/10/tech30-kubo-care-mmwave-radar-senior-fall-detection-bengaluru | FAILED (HTTP 403) | Snippet only: wall/ceiling mount, 60 GHz, Tech30 2026 cohort. Not relied on |
| S9 | Caplight company profile: https://www.caplight.com/company/kubocare | SNIPPET | "$900,000 total raised". Unconfirmed, not used in the verdict |

## C. Radar modules

| ID | Source | Status | Used for |
|---|---|---|---|
| S10 | Seeed wiki, MR60BHA2 getting started: https://wiki.seeedstudio.com/getting_started_with_mr60bha2_mmwave_kit/ | READ | **Verbatim warning:** "Please refrain from utilising the radar's respiratory and heart rate functions whilst seated at a desk or during exercise, as this may result in significant inaccuracies" (caution under "Installation method and sensing range"). Also: sleep mounting (1 m above bed head, 45° down, chest ≤ 1.5 m), 5 V/1 A, 0.5/0.8 W, interference list (nearby radars, curtains/plants, water, metal/mirrors, glass/wood, vibration, poor PSUs), up to 3 people (fw 1.6.4), point cloud = paid service, brick warning |
| S11 | MR60BHA2 module datasheet (beta, hosted by Kamami): https://download.kamami.pl/p1195721-MR60BHA2_Breathing_and_Heartbeat_Module.pdf | SNIPPET | 0.4–1.5 m vitals range, "90%" accuracy (beta), ADT6101P chip, FMCW |
| S12 | ESPHome `seeed_mr60bha2` component: https://esphome.io/components/seeed_mr60bha2/ | PARTIAL | UART 115200 / parity NONE / 1 stop; entities `has_target`, `breath_rate`, `heart_rate`, `distance`, `num_targets` |
| S13 | Seeed wiki, MR60FDA2 getting started: https://wiki.seeedstudio.com/getting_started_with_mr60fda2_mmwave_kit/ | READ | "Top-mounted hanging height 2.2-3.0m, maximum sensing radius 2m", 3×3×3 m, power, Arduino API |
| S14 | ESPHome `seeed_mr60fda2` component: https://esphome.io/components/seeed_mr60fda2/ | PARTIAL | Entities `people_exist`, `fall_detected`; selects `install_height` (3 m default), `height_threshold` (0.6 m), `sensitivity` (1–3); "only supports top mounting" |
| S15 | Seeed forum, "MR60FDA2 – not reliably detecting fall…" (Oct–Nov 2024): https://forum.seeedstudio.com/t/mr60fda2-two-issues-1-not-reliably-detecting-fall-and-2-device-says-that-a-still-person-is-not-present/283603 | READ | Missed and false falls, upstairs footfall; staff: top-mount only; staff quote "All current millimeter wave radar solutions are required to be mounted in a fixed position"; no fix posted |
| S16 | MR60FDA2 fall module datasheet (beta, Kamami): https://download.kamami.pl/p1195722-MR60FDA2_Fall_Detection_Module_Datasheet.pdf | SNIPPET | "90%" fall recognition (beta); suited to single-person bathrooms/toilets |
| S17 | CNX Software, Seeed ESP32-C6 60 GHz kits launch (21 Oct 2024): https://www.cnx-software.com/2024/10/21/seeed-studio-esp32-c6-60ghz-mmwave-human-fall-detection-and-breathing-heartbeat-detection-sensor-kits/ | SNIPPET | Second source for the 1 m / 45° bed mounting |
| S18 | Hackster.io news on the same kits: https://www.hackster.io/news/seeed-adds-home-assistant-ready-breathing-fall-detection-sensors-to-its-mmwave-range-c97eeb97b8d9 | SNIPPET | US$24.90 launch price |
| S19 | DFRobot wiki, C1001 (SEN0623): https://wiki.dfrobot.com/SKU_SEN0623_C1001_mmWave_Human_Detection_Sensor | READ | 61–61.5 GHz, 6 dBm, 5 V ≤ 100 mA, UART + IO1/IO2, sleep 0.4–2.5 m, HR/RR 0.4–1.5 m, HR 60–100 bpm, RR 10–25/min, 11 m, 100×100°, Arduino library `DFRobot_HumanDetection` |
| S20 | DFRobot C1001 functional test report (DigiKey Maker.io, Aug 2025): https://www.digikey.com/en/maker/tutorials/2025/functional-test-report-of-dfrobot-c1001-mmwave-sensor | SNIPPET | Fall test top-mounted at 270 cm; fall zone ≈ 4 m diameter. Vendor-run test, not independent |
| S21 | DFRobot C1001 fall example page: https://wiki.dfrobot.com/sen0623/docs/21571 | SNIPPET | "installed directly above the test area, with the front of the sensor facing down"; install height must be set in code |
| S22 | DFRobot product page C1001: https://www.dfrobot.com/product-2861.html | SNIPPET | ~US$29; "up to 11 meters" at 2.7 m ceiling |
| S23 | LCSC, Hi-Link HLK-LD6002: https://www.lcsc.com/product-detail/C37897213.html | SNIPPET | HR/RR ≤ 1.5 m, 3.1–3.5 V, UART |
| S24 | PlatformIO community, HLK-LD6002 ESP32 library: https://community.platformio.org/t/hlk-ld6002-esp32-60ghz-radar-sensor-for-heart-breath-rate-monitoring/47929 | SNIPPET | Arduino/PlatformIO library exists (HR, RR, distance) |
| S25 | HLK-LD6002C fall radar retailer listings: https://www.fruugo.us/ld6002c-60g-millimeter-wave-radar-sensor-fmcw-noncontact-sensor-for-fall-detection/p-387270385 and https://openelab.io/de/products/detection-radar-module-hlk-ld6002c | SNIPPET | Fall module; "<2 m range when mounted at 2.2–3 m", ~90% (retailer claim, unofficial) |
| S26 | ESPHome LD2410 component: https://esphome.io/components/sensor/ld2410/ | SNIPPET | UART parity NONE / 1 stop; `has_target`, `has_moving_target`, `has_still_target` |
| S27 | DFRobot wiki, LD2410 (SEN0557): https://wiki.dfrobot.com/SEN0557 | SNIPPET | ~6 m presence range, 0.75 m gates |
| S28 | Seeed wiki, MR24BSD1 24 GHz sleep module: https://wiki.seeedstudio.com/Radar_MR24BSD1/ | SNIPPET | 24.0–24.25 GHz, 6 dBm, sleep ≤ 2.75 m, breathing ≤ 1.5 m, 5 V, flat non-metal housing |

## D. Indian prices (change often, so re-check at order time)

| ID | Source | Status | Used for |
|---|---|---|---|
| S29 | Robu.in, Seeed MR60BHA2: https://robu.in/?p=2428306 | SNIPPET | ₹3,250 incl. GST, "Very Low Stock" |
| S30 | Fabtolab, MR60BHA2: https://www.fabtolab.com/seeed-studio-xiao-60ghz-mmwave-human-breathing-heartbeat-sensor-mr60bha2 | SNIPPET | ₹3,332.65; MR60FDA2 kit ~₹3,332.62 seen only as a related-product snippet (**unverified**) |
| S31 | Probots, HLK-LD2410C: https://probots.co.in/hlk-ld2410c-24ghz-mmwave-human-presence-sensor-bluetooth.html | SNIPPET | ₹419.49 + GST, out of stock |
| S32 | Hubtronics, PMS5003: https://hubtronics.in/sensors/pms5003-pm2.5-sensor | SNIPPET | ₹1,499 + GST (≈ ₹1,769) |
| S33 | Robocraze, PMS5003: https://robocraze.com/products/pms5003-pm2-5-air-quality-sensor-by-plantower | SNIPPET | ₹2,022 |

## E. Radar technology and design

| ID | Source | Status | Used for |
|---|---|---|---|
| S34 | TI white paper SWRA810 (IWR6843AOP fall detection + vital signs): https://ti.com/lit/pdf/swra810 | SNIPPET | Fall detection on IWR6843AOP; splitting chest movement into heartbeat and breathing |
| S35 | TI E2E, "mmWave radar solution for human fall detection": https://e2e.ti.com/support/sensors-group/sensors/f/sensors-forum/1181380/mmwave-radar-solution-for-human-fall-detection | SNIPPET | Fall logic of the people-tracking demo lives in the PC visualizer (older thread) |
| S36 | Sengupta et al., "mm-Pose" (IEEE Sensors J. 2020), arXiv: https://arxiv.org/pdf/1911.09592 | SNIPPET | Skeleton (>15 joints) from mmWave point clouds with CNNs |
| S37 | TI SWRA705, mmWave Radar Radome Design Guide: https://ti.com/lit/swra705 | SNIPPET | Wall = integer multiple of λ/2 in material; lab used 2 mm ABS around 62 GHz; off-boresight error |
| S38 | Acconeer A121 radome and mechanical design: https://docs.acconeer.com/en/latest/hw_integration/a121/radome_and_mechanical_design.html | SNIPPET | Multiple of λ/2; odd multiple of λ/4 = maximum reflection |

## F. Accuracy evidence

| ID | Source | Status | Used for |
|---|---|---|---|
| S39 | JMIR mHealth 2024, "Reliable Contactless Monitoring of Heart Rate, Breathing Rate, and Breathing Disturbance During Sleep in Aging": https://mhealth.jmir.org/2024/1/e53643 (also https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11387924/) | SNIPPET | Older adults vs polysomnography; HR MAE < 2.12 bpm (under-mattress devices); the bedside radar gave breathing rate only |
| S40 | 120 GHz FMCW vital-signs study (PMC): https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8070581/ | SNIPPET | 90.48% within ±2 breaths/min at 1 m, 8 volunteers |

## G. Falls epidemiology

| ID | Source | Status | Used for |
|---|---|---|---|
| S41 | CDC, Older Adult Falls facts: https://www.cdc.gov/falls/data-research/facts-stats/index.html | SNIPPET | "over 14 million, or 1 in 4 older adults report falling every year" (US) |
| S42 | "Fall Types and Home Hazards: Insights into Risk Factors Among Korean Older Adults" (PMC): https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12761049/ | SNIPPET | Bedroom, bathroom and stairs are the highest-risk home areas |

## H. Regulation (India)

| ID | Source | Status | Used for |
|---|---|---|---|
| S43 | DoT, GSR 271(E) dated 24-05-2024 (amendment, low-power SRD exemption rules): https://dot.gov.in/sites/default/files/GSR%20271(E)%20dated%2024-05-2024.pdf | SNIPPET | 24 GHz SRD entry changed to 24.00–24.25 GHz. Read the full gazette before relying on it |
| S44 | DoT, Equipment Type Approval (ETA): https://eservices.dot.gov.in/equipment-type-approval-eta | SNIPPET | ETA by self-declaration for delicensed bands **except radar**, jammers, drones, satellite |
| S45 | IEEE 802.18 response to TRAI consultation (Jul 2025): https://www.trai.gov.in/sites/default/files/2025-07/IEEE_03072025.pdf | SNIPPET | TRAI asked whether V-band (57–64 / 57–66 GHz) low-power indoor use should be licence-exempt, so the status is **not confirmed** |
| S46 | CDSCO, Guidance Document on Medical Device Software under MDR 2017: https://www.cdsco.gov.in/opencms/export/sites/CDSCO_WEB/Pdf-documents/Guidance-document-on-Medical-Device-Software-under-MDR-2017.pdf | SNIPPET | Final MDSW guidance (CDSCO/MD/GD/MDSW/01/2026); has a "General Wellness Software" section (text not retrieved) |
| S47 | India Briefing, CDSCO draft MDSW guidance summary: https://india-briefing.com/news/cdsco-draft-guidance-medical-software-40691.html | SNIPPET | Software that "screen[s], diagnose[s], alert[s], monitor[s] or manage[s] a disease or medical condition" is in scope |
| S48 | Digital Personal Data Protection Act 2023 (India Code): https://www.indiacode.nic.in/bitstream/123456789/22037/2/a2023-22.pdf | SNIPPET | Data-fiduciary obligations, notice and consent |
| S49 | KPMG, DPDP Act and Rules in healthcare (Dec 2025): https://kpmg.com/in/en/insights/2025/12/the-privacy-prescription-impact-of-dpdp-act-and-rules-in-healthcare-and-life-sciences-sector.html | SNIPPET | 2025 Rules; stricter treatment of health data |
| S50 | EY, DPDP Act placemat: https://ey.com/content/dam/ey-unified-site/ey-com/en-in/insights/cybersecurity/documents/ey-dpdp-act-placemat.pdf | SNIPPET | Penalties up to ₹250 crore |

## I. Integration building blocks

| ID | Source | Status | Used for |
|---|---|---|---|
| S51 | ESPHome MQTT Client Component: https://esphome.io/components/mqtt/ | SNIPPET | MQTT to your own broker; must remove `api:` or set `reboot_timeout: 0s` |
| S52 | Espressif FAQ, ESP-NOW: https://docs.espressif.com/projects/esp-faq/en/latest/application-solution/esp-now.html | SNIPPET | ESP-NOW + Wi-Fi together only on the AP's channel |
| S53 | ESP-IDF RF Coexistence guide: https://docs.espressif.com/projects/esp-idf/en/v5.5.4/esp32/api-guides/coexist.html | SNIPPET | ESP-NOW/Wi-Fi coexistence depends on IDF version and mode |
| S54 | Exotel, Connect Two Numbers API: https://developer.exotel.com/api/make-a-call-api | SNIPPET | Automated escalation call (calls From, then bridges To); India endpoint `api.in.exotel.com` |

## J. Environmental sensors

| ID | Source | Status | Used for |
|---|---|---|---|
| S55 | Sensirion SEN66: https://sensirion.com/products/catalog/SEN66 | SNIPPET | PM + RH/T + VOC + NOx + CO₂ in one I2C module |
| S56 | Sensirion SEN5x datasheet (SparkFun mirror): https://cdn.sparkfun.com/assets/b/0/3/c/0/Sensirion_Datasheet_Environmental_Node_SEN5x.pdf | SNIPPET | SEN55 = PM + VOC + NOx + RH/T, no CO₂ |

## K. Internal project files (ZivikaLabs repo)

| ID | File | Used for |
|---|---|---|
| S57 | `../xelulu .docx`, Product Feature Catalogue §7 "Sarthi" | Sarthi's existing features: SR-S01…S09 (SOS, escalation, presence radar, fall-sound, night light, power-cut mode), SR-C05, SR-M06, motion spec (base pan ±170°, head nod), app tabs, "assistance not guaranteed" wording |
| S58 | `../Xelulu_Software_Spec.md` §3 | MQTT 5/TLS gateway, topics, envelopes, 15 s heartbeat / 45 s offline, back-dated events, "no raw audio stored", reuse statement for Sarthi |
| S59 | `../summary.md` | "Sarthi = Parth platform + ears"; ESP32-S3 Parth can't do camera/video; stock churn note |

---

### Claims I could NOT verify (treat as open)
- Whether India has delicensed 57–64 GHz (S45 shows it was still under consultation in 2025).
- KuboCare's funding amount, unit counts, pricing, accuracy method, and edge/cloud split.
- Independent (non-vendor) accuracy data for MR60BHA2, MR60FDA2, C1001 or LD6002.
- The MR60FDA2 India price (S30 snippet only) and any India price for the C1001.
