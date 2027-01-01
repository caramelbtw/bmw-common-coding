# F15 Retrofit Coding Plans

Platform: F15/F16/F85/F86 (X5/X6/X5M/X6M)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Pre-LCI = 2013–2015, LCI = 2015–2018.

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
| Seat heating button | 61 31 9 287 103 | 61 31 9 350 847 | LCI updated |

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
| Heated steering wheel (standard) | 32 30 6 854 753 | 32 30 6 854 753 | |
| Heated steering wheel (M Sport) | 32 30 7 848 339 | 32 30 7 848 339 | |
| Slip ring / clockspring | 61 31 9 253 269 | 61 31 9 253 269 | |
| Heating button | 61 31 9 287 104 | 61 31 9 350 848 | |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |

### Coding — SZL
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Heated wheel button | SZL | LENKRADHEIZUNG_TASTER | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 248 | Steering wheel heating |

---

## M Sport Steering Wheel with Paddles

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| M Sport wheel (heated) | 32 30 7 848 339 | 32 30 7 848 339 | |
| M Sport airbag | 32 30 6 791 806 | 32 30 6 791 806 | |
| Paddle shifter (left) | 61 31 7 843 489 | 61 31 7 843 489 | |
| Paddle shifter (right) | 61 31 7 843 490 | 61 31 7 843 490 | |

### Coding — SZL
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddles | SZL | SCHALTWIPPEN | aktiv |
| Multifunction | SZL | MFL | aktiv |

### Coding — EGS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddle input | EGS | SCHALTWIPPEN_VERBAUT | aktiv |

---

## Folding Mirrors

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Power fold mirror (driver, LHD) | 51 16 7 345 667 | 51 16 7 345 667 | Same across production |
| Power fold mirror (pass, LHD) | 51 16 7 345 668 | 51 16 7 345 668 | |
| Mirror fold switch | 61 31 9 287 105 | 61 31 9 350 849 | |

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
| Camera module | 66 53 9 240 351 | 66 53 9 384 802 | LCI upgraded CMOS |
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

## Surround View (360 Camera)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| TRSVC module | 66 51 9 281 498 | 66 51 9 384 816 | |
| Front camera | 66 53 9 240 352 | 66 53 9 384 803 | |
| Side camera (L) | 66 53 9 240 353 | 66 53 9 384 804 | |
| Side camera (R) | 66 53 9 240 354 | 66 53 9 384 805 | |
| Rear camera | 66 53 9 240 351 | 66 53 9 384 802 | |

### Coding — TRSVC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable surround view | TRSVC | SURROUND_VIEW | aktiv |
| Top-down view | TRSVC | TOPVIEW | aktiv |
| Side view cameras | TRSVC | SEITENKAMERAS | aktiv |
| 3D view | TRSVC | 3D_VIEW | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 5DM | Surround View |

---

## LED Headlights

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Adaptive LED headlight (driver) | 63 11 7 317 101 | 63 11 7 381 137 | LCI icon lights |
| Adaptive LED headlight (pass) | 63 11 7 317 102 | 63 11 7 381 138 | |
| LED driver module | 63 11 7 355 873 | 63 11 7 427 613 | |
| Wiring adapter (xenon to LED) | 61 12 9 323 497 | — | Only pre-LCI xenon cars |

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
| CA door handle (front L, LHD) | 51 21 7 319 681 | 51 21 7 319 681 | Same across production |
| CA door handle (front R, LHD) | 51 21 7 319 682 | 51 21 7 319 682 | |
| CA door handle (rear L) | 51 22 7 319 683 | 51 22 7 319 683 | |
| CA door handle (rear R) | 51 22 7 319 684 | 51 22 7 319 684 | |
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
| HUD projector unit | 62 30 9 270 393 | 62 30 9 358 967 | LCI full-color |
| HUD windshield (LHD) | 51 31 7 319 714 | 51 31 7 379 840 | |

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

## Harman Kardon Audio

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| HK amplifier | 65 12 9 312 593 | 65 12 9 383 520 | |
| HK midrange (each door) | 65 13 9 169 690 | 65 13 9 169 690 | |
| HK tweeter (each door) | 65 13 9 169 691 | 65 13 9 169 691 | |
| HK center speaker | 65 13 9 169 692 | 65 13 9 169 692 | |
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

## Soft Close Doors

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Soft close actuator (front L) | 51 21 7 305 523 | 51 21 7 305 523 | |
| Soft close actuator (front R) | 51 21 7 305 524 | 51 21 7 305 524 | |
| Soft close actuator (rear L) | 51 22 7 305 525 | 51 22 7 305 525 | |
| Soft close actuator (rear R) | 51 22 7 305 526 | 51 22 7 305 526 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable soft close | FRM | SOFT_CLOSE | aktiv |
| Front doors | FRM | SOFT_CLOSE_VORNE | aktiv |
| Rear doors | FRM | SOFT_CLOSE_HINTEN | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 323 | Soft close automatic doors |

---

## Electric Tailgate (Hands-Free)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Foot kick sensor | 51 24 7 319 811 | 51 24 7 319 811 | SA 316 |
| Sensor wiring | 61 12 9 335 690 | 61 12 9 335 690 | |

> Most F15 already have electric tailgate. This adds hands-free foot kick.

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable hands-free tailgate | FRM | HECKKLAPPE_KOMFORT | aktiv |
| Foot kick sensor | FRM | FUSSSENSOR_HECK | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 316 | Automatic tailgate operation |
