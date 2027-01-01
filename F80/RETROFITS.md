# F80 Retrofit Coding Plans

Platform: F80/F82/F83 (M3/M4)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. M-specific retrofits included.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Pre-LCI = 2014–2017, LCI = 2017–2018. GTS/CS models may differ.

---

## Heated Seats

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Seat heating pad (driver, backrest) | 64 11 7 237 907 | 64 11 7 237 907 | |
| Seat heating pad (driver, cushion) | 64 11 7 237 909 | 64 11 7 237 909 | |
| Seat heating pad (pass, backrest) | 64 11 7 237 908 | 64 11 7 237 908 | |
| Seat heating pad (pass, cushion) | 64 11 7 237 910 | 64 11 7 237 910 | |
| Seat heating button | 61 31 9 252 913 | 61 31 9 363 823 | |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Heating stages | IHKA | SITZHEIZUNG_STUFEN | 3_stufen |

### VO Changes
| Step | Description |
|------|-------------|
| Add 494 | Seat heating, driver and passenger |

---

## Heated Steering Wheel

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Heated M wheel | 32 30 7 848 339 | M-specific thick rim |
| Slip ring | 61 31 9 253 269 | |
| Heating button | 61 31 9 252 914 | |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 248 | Steering wheel heating |

---

## Rear View Camera

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Camera module | 66 53 9 240 351 | 66 53 9 384 802 | |
| Trunk handle with camera (F80 sedan) | 51 13 7 314 526 | 51 13 7 411 480 | |
| Trunk handle with camera (F82 coupe) | 51 13 7 377 848 | 51 13 7 478 531 | |
| LVDS cable | 61 11 9 345 730 | 61 11 9 345 730 | |

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear camera | HU_NBT | RUECKFAHRKAMERA | aktiv |
| Dynamic guidelines | HU_NBT | KAMERA_HILFSLINIEN | dynamisch |

### VO Changes
| Step | Description |
|------|-------------|
| Add 3AG | Rear view camera |

---

## Folding Mirrors

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Power fold mirror (driver, LHD) | 51 16 7 285 009 | 51 16 7 345 681 | Shares with F30 |
| Power fold mirror (pass, LHD) | 51 16 7 285 010 | 51 16 7 345 682 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | FRM | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | FRM | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | FRM | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |

---

## LED Headlights (Adaptive)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Adaptive LED headlight (driver) | 63 11 7 377 843 | 63 11 7 478 527 | LCI icon lights |
| Adaptive LED headlight (pass) | 63 11 7 377 844 | 63 11 7 478 528 | |
| LED driver module | 63 11 7 355 873 | 63 11 7 427 613 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Headlight type | FRM | SCHEINWERFER_TYP | led |
| LED DRL | FRM | LED_DRL | aktiv |
| Adaptive function | FRM | AHL | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 552 | Adaptive LED headlights |

---

## Comfort Access

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Comfort access module | 61 35 9 287 098 | 61 35 9 287 098 | |
| CA door handle (front L) | 51 21 7 292 745 | 51 21 7 400 535 | |
| CA door handle (front R) | 51 21 7 292 746 | 51 21 7 400 536 | |
| Interior antenna set | 65 75 9 266 527 | 65 75 9 266 527 | |

### Coding — CAS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable comfort access | CAS | KOMFORTZUGANG | aktiv |
| Keyless trunk | CAS | HECKKLAPPE_KOMFORT | aktiv |
| Keyless start | CAS | KEYLESS_START | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 322 | Comfort access |

---

## Head-Up Display

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| HUD projector unit | 62 30 9 270 393 | 62 30 9 358 967 | |
| HUD windshield (F80 sedan, LHD) | 51 31 7 285 044 | 51 31 7 379 836 | |
| HUD windshield (F82 coupe, LHD) | 51 31 7 377 850 | 51 31 7 478 535 | |

### Coding — HUD
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable HUD | HUD | HUD_VERBAUT | aktiv |
| Speed display | HUD | GESCHWINDIGKEIT | aktiv |
| Navigation arrows | HUD | NAVI_PFEILE | aktiv |
| Speed limit | HUD | SPEED_LIMIT | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 610 | Head-Up Display |

---

## Apple CarPlay

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| NBT Evo head unit | 65 12 5 A19 200 | Or 65 12 9 383 520 |
| USB hub | 84 10 9 353 083 | |

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable CarPlay | HU_NBT | APPLE_CARPLAY | aktiv |
| Wireless CarPlay | HU_NBT | CARPLAY_WIRELESS | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6CP | Apple CarPlay preparation |

---

## Harman Kardon Audio

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| HK amplifier | 65 12 9 312 593 | 65 12 9 383 520 | |
| HK midrange (each) | 65 13 9 169 690 | 65 13 9 169 690 | |
| HK tweeter (each) | 65 13 9 169 691 | 65 13 9 169 691 | |
| HK subwoofer | 65 13 9 169 693 | 65 13 9 169 693 | |

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | HU_NBT | VERSTAERKER_TYP | harman_kardon |
| Speaker config | HU_NBT | LAUTSPRECHER_ANZAHL | hk_config |
| Surround sound | HU_NBT | SURROUND | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 688 | Harman Kardon surround |

---

## Carbon Fiber Roof (F82 Coupe)

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| CFRP roof panel | 41 00 7 396 229 | GTS standard, option on others |

> Major body modification requiring professional installation. Coding only updates weight parameters.

### Coding — DME
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Vehicle weight adjustment | DME | FAHRZEUGGEWICHT | carbon_dach |

---

## GTS Rear Spoiler (Powered)

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| GTS powered spoiler | 51 19 2 350 723 | SA from M4 GTS |
| Spoiler control module | 61 35 2 350 724 | |
| Spoiler wiring harness | 61 12 2 350 725 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable powered spoiler | FRM | HECKSPOILER | aktiv |
| Auto deploy speed | FRM | SPOILER_GESCHWINDIGKEIT | 120_kmh |
| Retract on stop | FRM | SPOILER_EINFAHREN | aktiv |
