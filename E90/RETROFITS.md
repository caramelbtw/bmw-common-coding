# E90 Retrofit Coding Plans

Platform: E90/E91/E92/E93  
Tools: NCS Expert, E-Sys, WinKFP (for flashing)

> Each retrofit requires the physical hardware install first. These are the coding/programming steps to activate the new hardware. Always back up your original coding (NCD/CAFD) before making changes.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM — production date, body style (sedan/touring/coupe/convertible), and LCI status affect fitment. Pre-LCI = 03/2005–08/2008, LCI = 09/2008–2011.

---

## Heated Seats

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Seat heating pad (driver, backrest) | 64 11 6 927 901 | 64 11 6 927 901 | Same across production |
| Seat heating pad (driver, cushion) | 64 11 6 927 903 | 64 11 6 927 903 | |
| Seat heating pad (pass, backrest) | 64 11 6 927 902 | 64 11 6 927 902 | |
| Seat heating pad (pass, cushion) | 64 11 6 927 904 | 64 11 6 927 904 | |
| Seat heating button (driver) | 61 31 9 163 292 | 61 31 9 196 096 | LCI updated switch panel |
| Seat heating button (passenger) | 61 31 9 163 293 | 61 31 9 196 097 | LCI updated switch panel |
| IHKA control unit | 64 11 9 221 854 | 64 11 9 287 340 | Only if base car has no IHKA |
| Wiring harness adapter | 61 11 9 125 037 | 61 11 9 125 037 | Under-seat harness |

### Coding — IHKA (Climate Control)
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Set heating stages | IHKA | SITZHEIZUNG_STUFEN | 3_stufen |

### Coding — FRM (Footwell Module)
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable seat heating button illumination | FRM | SITZHEIZUNG_TASTER_L | aktiv |
| Enable seat heating button illumination R | FRM | SITZHEIZUNG_TASTER_R | aktiv |

---

## Heated Steering Wheel

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Heated steering wheel (standard) | 32 30 6 795 569 | 32 30 6 795 569 | Non-M Sport |
| Heated steering wheel (M Sport) | 32 30 6 795 571 | 32 30 6 795 571 | Thicker grip |
| Slip ring / clockspring | 61 31 9 122 509 | 61 31 9 122 509 | Must support heating circuit |
| Heating button | 61 31 9 163 294 | 61 31 9 196 066 | LCI switch panel style |
| Wiring adapter | 61 12 9 125 036 | 61 12 9 125 036 | Steering column to IHKA |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable steering wheel heating button | FRM | LENKRADHEIZUNG_TASTER | aktiv |

---

## Sport / M Steering Wheel with Paddles

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| M Sport wheel (non-heated) | 32 30 2 165 395 | 32 30 2 165 395 | Standard leather |
| M Sport wheel (heated) | 32 30 6 795 571 | 32 30 6 795 571 | With heating element |
| M Sport airbag | 32 30 6 780 476 | 32 30 6 780 476 | Round M badge |
| Paddle shifter set | 61 31 9 210 592 (L) / 61 31 9 210 591 (R) | Same | Only for auto trans |
| Wiring adapter (paddles) | 61 31 9 229 486 | 61 31 9 229 486 | SZL connector |

### Coding — SZL (Steering Column Switch Center)
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddle shifters | SZL | SCHALTWIPPEN | aktiv |
| Paddle shift type | SZL | SCHALTWIPPEN_TYP | m_sport |
| Enable multifunction buttons | SZL | MFL | aktiv |

### Coding — EGS (Transmission) — for paddle shifters
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddle shift input | EGS | SCHALTWIPPEN_VERBAUT | aktiv |

---

## Folding Mirrors (Manual to Power Fold)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Power fold mirror (driver, LHD) | 51 16 7 189 955 | 51 16 7 189 955 | Heated + power fold |
| Power fold mirror (pass, LHD) | 51 16 7 189 956 | 51 16 7 189 956 | |
| Mirror fold switch | 61 31 6 962 506 | 61 31 9 196 092 | LCI has redesigned switch |
| Wiring harness (door, L) | 61 12 9 217 024 | 61 12 9 217 024 | Or use existing if SA430 prewired |
| Wiring harness (door, R) | 61 12 9 217 025 | 61 12 9 217 025 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | FRM | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | FRM | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | FRM | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |
| Mirror fold button | FRM | SPIEGEL_EINKLAPPEN_TASTER | aktiv |

---

## Rear View Camera

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Camera module | 66 53 9 240 351 | 66 53 9 240 351 | CMOS module |
| Trunk handle with camera (sedan) | 51 13 7 187 262 | 51 13 7 187 262 | Integrated mount |
| Trunk handle with camera (E91 touring) | 51 13 2 990 786 | 51 13 2 990 786 | Tailgate mount |
| LVDS video cable | 61 11 9 345 730 | 61 11 9 345 730 | Camera to CIC |
| CIC head unit (if upgrading from base) | 65 12 9 231 017 | 65 12 9 283 430 | CIC vs CIC mid |

### Coding — CIC / NBT (Head Unit)
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear camera | CIC | RUECKFAHRKAMERA | aktiv |
| Camera type | CIC | KAMERA_TYP | standard |
| Camera guidelines | CIC | KAMERA_HILFSLINIEN | aktiv |
| Camera activation (in reverse) | CIC | KAMERA_REVERSE | aktiv |

### Coding — PDC (Park Distance Control) — if combining with PDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable camera with PDC | PDC | KAMERA_MIT_PDC | aktiv |

---

## LED Headlights (Halogen/Xenon to LED)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Xenon headlight (driver, pre-LCI) | 63 12 7 162 115 | — | Bi-xenon with AHL |
| Xenon headlight (pass, pre-LCI) | 63 12 7 162 116 | — | |
| LED angel eye bulb (pre-LCI xenon) | — | — | Aftermarket H8 LED; no OEM LED option pre-LCI |
| LCI LED headlight (driver) | — | 63 11 7 273 215 | Full LED, LCI only |
| LCI LED headlight (passenger) | — | 63 11 7 273 216 | Full LED, LCI only |
| LCI LED ballast / driver | — | 63 11 7 271 901 | LED control unit |
| Wiring adapter (pre-LCI to LCI headlight) | — | 61 12 2 179 237 | Plug adapter if swapping |
| LCI tail light (sedan, outer L) | — | 63 21 7 289 427 | |
| LCI tail light (sedan, outer R) | — | 63 21 7 289 428 | |
| LCI tail light (sedan, inner L) | — | 63 21 7 289 429 | Trunk lid mount |
| LCI tail light (sedan, inner R) | — | 63 21 7 289 430 | |

> Pre-LCI E90 cannot accept OEM LED headlights without significant wiring changes. Most pre-LCI owners upgrade to xenon or aftermarket LED assemblies.

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Headlight type | FRM | SCHEINWERFER_TYP | led |
| Enable LED DRL | FRM | LED_DRL | aktiv |
| Headlight leveling type | FRM | LWR_TYP | led |
| Disable xenon ballast check | FRM | XENON_CHECK | nicht_aktiv |

### Coding — FRM — LCI tail lights (pre-LCI to LCI)
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Tail light type | FRM | HECKLEUCHTE_TYP | lci_led |
| Enable LED tail functions | FRM | LED_HECK | aktiv |

---

## Comfort Access (Keyless Entry)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Comfort access ECU | 61 35 9 187 079 | 61 35 9 187 079 | SA 322 |
| CA door handle (front L, LHD) | 51 21 7 063 261 | 51 21 7 230 073 | LCI different part |
| CA door handle (front R, LHD) | 51 21 7 063 262 | 51 21 7 230 074 | |
| CA door handle (rear L) | 51 22 7 063 263 | 51 22 7 230 075 | |
| CA door handle (rear R) | 51 22 7 063 264 | 51 22 7 230 076 | |
| Trunk antenna (sedan) | 65 75 9 145 752 | 65 75 9 145 752 | Capacitive sensor |
| Interior antenna set | 65 75 9 119 968 | 65 75 9 119 968 | 5 interior antennas |
| CAS module (CA-capable) | 61 35 9 147 195 | 61 35 9 226 238 | Must be CA-variant CAS |

### Coding — CAS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable comfort access | CAS | KOMFORTZUGANG | aktiv |
| Enable keyless trunk open | CAS | HECKKLAPPE_KOMFORT | aktiv |
| Enable keyless start | CAS | KEYLESS_START | aktiv |
| Antenna count | CAS | CA_ANTENNEN | 5 (or as installed) |

---

## Apple CarPlay / NBT Evo Retrofit

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| NBT Evo ID5 head unit | 65 12 5 A19 200 | 65 12 5 A19 200 | Universal, requires coding |
| NBT Evo ID6 head unit | 65 12 9 383 520 | 65 12 9 383 520 | Newer, iDrive 6 |
| USB hub | 84 10 9 353 083 | 84 10 9 353 083 | For CarPlay connection |
| Touch controller (iDrive) | 65 82 9 350 723 | 65 82 9 350 723 | Only if upgrading from CIC |
| Wiring adapter (CIC to NBT) | 61 12 9 323 498 | 61 12 9 323 498 | Plug adapter for E9x |
| GPS/WiFi antenna | 65 20 9 325 718 | 65 20 9 325 718 | Shark fin or roof mount |

> This is a major retrofit. CIC to NBT Evo requires the adapter harness plus a compatible MOST bus setup. Most E90 owners use aftermarket CarPlay modules (Bimmertech CarPlay MMI) instead of full NBT swap.

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable Apple CarPlay | HU_NBT | APPLE_CARPLAY | aktiv |
| Enable USB hub | HU_NBT | USB_HUB | aktiv |
| Enable touchscreen (Evo) | HU_NBT | TOUCH | aktiv |
| Enable WiFi for wireless CarPlay | HU_NBT | WIFI | aktiv |

### VO (Vehicle Order) Changes
| Step | Description |
|------|-------------|
| Add 6CP | Apple CarPlay preparation |
| Add 6NS | NBT Evo head unit |
| Remove 609 | Navigation Professional (CIC) |

---

## Enhanced Bluetooth / Combox Retrofit

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Combox module | 84 10 9 257 163 | 84 10 9 257 163 | Bluetooth + apps |
| TCB2 module (alternative) | 84 10 9 347 432 | 84 10 9 347 432 | Newer telematics box |
| Shark fin antenna (with BT) | 65 20 9 168 522 | 65 20 9 168 522 | Combined GPS/BT/cellular |
| USB/aux port | 84 10 9 123 739 | 84 10 9 123 739 | Center console mount |
| MOST connector | 61 13 8 380 088 | 61 13 8 380 088 | Fiber optic loop |

### Coding — TCU / Combox
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable Bluetooth audio streaming | TCU | BT_AUDIO | aktiv |
| Enable music interface | TCU | MUSIC_INTERFACE | aktiv |
| Enable phone preparation | TCU | TELEFON | aktiv |
| Enable wireless hotspot | TCU | WIFI_HOTSPOT | aktiv |

---

## Ambient Lighting Retrofit

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Ambient light strip (door, L) | 63 31 9 200 293 | 63 31 9 200 293 | Orange/white LED strip |
| Ambient light strip (door, R) | 63 31 9 200 294 | 63 31 9 200 294 | |
| Ambient light module | 63 31 9 200 295 | 63 31 9 200 295 | Dimming controller |
| Wiring harness | 61 12 9 217 026 | 61 12 9 217 026 | Door to FRM |

> E90 ambient lighting is limited to single-color (orange) door strips. Multi-color requires aftermarket.

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable ambient lighting | FRM | AMBIENTES_LICHT | aktiv |
| Ambient zones count | FRM | AMBIENTES_LICHT_ZONEN | 2 (or as installed) |
| Ambient brightness control | FRM | AMBIENTES_LICHT_HELLIGKEIT | aktiv |

---

## Digital Cluster Retrofit (Analog to Digital)

**Parts needed:**

| Part | Notes |
|------|-------|
| 6WA instrument cluster | 62 10 9 358 981 (E90 specific, must be virgin or coded to VIN) |
| Wiring adapter | 61 12 9 292 542 (if pin layout differs) |

> Not a common OEM retrofit for E90. The 6WA cluster was not factory-offered on E9x. Most owners use aftermarket digital clusters.

### Coding — KOMBI
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Cluster type | KOMBI | KOMBI_TYP | 6wa_digital |
| Enable sport display | KOMBI | SPORT_ANZEIGE | aktiv |
| Enable navigation in cluster | KOMBI | NAVI_IN_KOMBI | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6WA | Instrument cluster with extended scope |

---

## Park Distance Control (PDC) Retrofit

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| PDC module | 66 20 9 252 636 | 66 20 9 252 636 | SA 508 |
| PDC sensor (each, standard color) | 66 20 9 196 705 | 66 20 9 196 705 | Must be color-matched or painted |
| Front bumper grommet set | 66 20 9 139 867 | 66 20 9 139 867 | 4x drill templates |
| Rear bumper grommet set | 66 20 9 139 868 | 66 20 9 139 868 | Pre-drilled on most models |
| PDC button | 61 31 9 151 904 | 61 31 9 196 064 | LCI redesigned center stack |
| Wiring harness (front) | 61 11 9 125 041 | 61 11 9 125 041 | |
| Wiring harness (rear) | 61 11 9 125 042 | 61 11 9 125 042 | |

### Coding — PDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable front PDC | PDC | PDC_VORNE | aktiv |
| Enable rear PDC | PDC | PDC_HINTEN | aktiv |
| Sensor count front | PDC | SENSOREN_VORNE | 4 |
| Sensor count rear | PDC | SENSOREN_HINTEN | 4 |
| Enable PDC button | PDC | PDC_TASTER | aktiv |

### Coding — CIC (for visual display)
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| PDC graphic display | CIC | PDC_GRAFIK | aktiv |
