# F25 Retrofit Coding Plans

Platform: F25/F26 (X3/X4)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Pre-LCI = 2010–2014, LCI = 2014–2017.

---

## Heated Seats

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Seat heating pad (driver, backrest) | 64 11 7 237 907 | 64 11 7 237 907 | F-series element |
| Seat heating pad (driver, cushion) | 64 11 7 237 909 | 64 11 7 237 909 | |
| Seat heating pad (pass, backrest) | 64 11 7 237 908 | 64 11 7 237 908 | |
| Seat heating pad (pass, cushion) | 64 11 7 237 910 | 64 11 7 237 910 | |
| Rear seat heating pad (each) | 64 11 7 237 911 | 64 11 7 237 911 | |
| Seat heating button | 61 31 9 252 913 | 61 31 9 328 541 | LCI updated |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Enable rear heated seats | IHKA | SITZHEIZUNG_FOND | aktiv |
| Heating stages | IHKA | SITZHEIZUNG_STUFEN | 3_stufen |

### VO Changes
| Step | Description |
|------|-------------|
| Add 494 | Seat heating, driver and passenger |

---

## Heated Steering Wheel

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Heated steering wheel | 32 30 6 854 753 | 32 30 6 854 753 | |
| Heated M Sport wheel | 32 30 7 848 339 | 32 30 7 848 339 | |
| Slip ring | 61 31 9 253 269 | 61 31 9 253 269 | |
| Heating button | 61 31 9 252 914 | 61 31 9 328 542 | |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 248 | Steering wheel heating |

---

## M Sport Steering Wheel with Paddles

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| M Sport wheel | 32 30 7 845 940 | |
| M Sport airbag | 32 30 6 791 806 | |
| Paddle shifter (left) | 61 31 7 843 489 | Auto trans only |
| Paddle shifter (right) | 61 31 7 843 490 | |

### Coding — SZL / EGS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddles | SZL | SCHALTWIPPEN | aktiv |
| Enable paddle input | EGS | SCHALTWIPPEN_VERBAUT | aktiv |

---

## Folding Mirrors

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Power fold mirror (driver, LHD) | 51 16 7 285 013 | 51 16 7 345 685 | LCI restyled |
| Power fold mirror (pass, LHD) | 51 16 7 285 014 | 51 16 7 345 686 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | FRM | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | FRM | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | FRM | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |

---

## Rear View Camera

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Camera module | 66 53 9 240 351 | 66 53 9 384 802 | |
| Tailgate handle with camera | 51 13 7 319 806 | 51 13 7 370 866 | |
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

## LED Headlights

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Adaptive xenon headlight (driver) | 63 11 7 334 077 | — | Pre-LCI xenon only |
| LCI adaptive LED headlight (driver) | — | 63 11 7 401 131 | |
| LCI adaptive LED headlight (pass) | — | 63 11 7 401 132 | |
| LED driver module | — | 63 11 7 427 613 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Headlight type | FRM | SCHEINWERFER_TYP | led |
| LED DRL | FRM | LED_DRL | aktiv |
| Adaptive function | FRM | AHL | aktiv |
| Headlight leveling | FRM | LWR_TYP | led |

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
| CA door handle (front L) | 51 21 7 292 749 | 51 21 7 400 539 | X3-specific |
| CA door handle (front R) | 51 21 7 292 750 | 51 21 7 400 540 | |
| CA door handle (rear L) | 51 22 7 292 751 | 51 22 7 400 541 | |
| CA door handle (rear R) | 51 22 7 292 752 | 51 22 7 400 542 | |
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

## Electric Tailgate (Hands-Free)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Foot kick sensor | 51 24 7 319 811 | 51 24 7 319 811 | |
| Sensor wiring | 61 12 9 335 690 | 61 12 9 335 690 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable hands-free tailgate | FRM | HECKKLAPPE_KOMFORT | aktiv |
| Foot kick sensor | FRM | FUSSSENSOR_HECK | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 316 | Automatic tailgate operation |

---

## Apple CarPlay (NBT Evo Retrofit)

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| NBT Evo head unit | 65 12 5 A19 200 | |
| USB hub | 84 10 9 353 083 | |
| GPS/WiFi antenna | 65 20 9 325 718 | |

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
