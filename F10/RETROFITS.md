# F10 Retrofit Coding Plans

Platform: F10/F11/F07  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Pre-LCI = 2010–2013, LCI = 2013–2016.

---

## Heated Seats

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Seat heating pad (driver, backrest) | 64 11 7 237 907 | 64 11 7 237 907 | F-series thinner element |
| Seat heating pad (driver, cushion) | 64 11 7 237 909 | 64 11 7 237 909 | |
| Seat heating pad (pass, backrest) | 64 11 7 237 908 | 64 11 7 237 908 | |
| Seat heating pad (pass, cushion) | 64 11 7 237 910 | 64 11 7 237 910 | |
| Seat heating button (center console) | 61 31 9 252 913 | 61 31 9 328 541 | LCI updated switch |
| Rear seat heating pad (each) | 64 11 7 237 911 | 64 11 7 237 911 | F10 rear bench |
| IHKA control unit | 64 11 9 292 262 | 64 11 9 358 764 | Only if base has no IHKA |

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
| Heated steering wheel (standard) | 32 30 6 854 753 | 32 30 6 854 753 | F10 non-M |
| Heated steering wheel (M Sport) | 32 30 7 848 339 | 32 30 7 848 339 | Thicker, flat bottom |
| Slip ring / clockspring | 61 31 9 253 269 | 61 31 9 253 269 | F-series SZL |
| Heating button | 61 31 9 252 914 | 61 31 9 328 542 | LCI style |
| Wiring adapter | 61 12 9 292 145 | 61 12 9 292 145 | Column to IHKA |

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
| M Sport wheel (non-heated) | 32 30 7 845 940 | 32 30 7 845 940 | Standard leather |
| M Sport wheel (heated) | 32 30 7 848 339 | 32 30 7 848 339 | With heating element |
| M Sport airbag | 32 30 6 791 806 | 32 30 6 791 806 | M-stitched |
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
| Power fold mirror (driver, LHD) | 51 16 7 251 381 | 51 16 7 345 673 | LCI restyled |
| Power fold mirror (pass, LHD) | 51 16 7 251 382 | 51 16 7 345 674 | |
| Mirror fold switch | 61 31 9 252 915 | 61 31 9 328 543 | LCI button style |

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
| Trunk handle with camera (sedan) | 51 13 7 312 854 | 51 13 7 370 862 | LCI different trim |
| LVDS cable | 61 11 9 345 730 | 61 11 9 345 730 | |
| Camera bracket | 51 13 7 229 044 | 51 13 7 370 863 | |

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
| TRSVC module | 66 51 9 281 498 | 66 51 9 384 816 | LCI updated |
| Front camera | 66 53 9 240 352 | 66 53 9 384 803 | Grille-mounted |
| Side camera (L) | 66 53 9 240 353 | 66 53 9 384 804 | Mirror-mounted |
| Side camera (R) | 66 53 9 240 354 | 66 53 9 384 805 | |
| Rear camera | 66 53 9 240 351 | 66 53 9 384 802 | |
| Wiring harness | 61 11 9 335 684 | 61 11 9 335 684 | |

### Coding — TRSVC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable surround view | TRSVC | SURROUND_VIEW | aktiv |
| Top-down view | TRSVC | TOPVIEW | aktiv |
| Side view cameras | TRSVC | SEITENKAMERAS | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 5DM | Surround View |

---

## LED Headlights (Xenon to Adaptive LED)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Adaptive xenon headlight (driver) | 63 11 7 271 901 | — | Pre-LCI only offered xenon |
| Adaptive LED headlight (driver) | — | 63 11 7 352 477 | LCI adaptive LED |
| Adaptive LED headlight (pass) | — | 63 11 7 352 478 | |
| LED driver module | — | 63 11 7 355 873 | |
| Wiring adapter (xenon to LED) | — | 61 12 9 323 497 | Pre-LCI to LCI LED |

> Pre-LCI to LCI LED swap requires wiring adapter and headlight bracket modification. Icon lights (daytime) are LCI-specific.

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
| Comfort access module | 61 35 9 287 098 | 61 35 9 287 098 | SA 322 |
| CA door handle (front L, LHD) | 51 21 7 231 931 | 51 21 7 340 835 | LCI restyled |
| CA door handle (front R, LHD) | 51 21 7 231 932 | 51 21 7 340 836 | |
| CA door handle (rear L) | 51 22 7 231 933 | 51 22 7 340 837 | |
| CA door handle (rear R) | 51 22 7 231 934 | 51 22 7 340 838 | |
| Interior antenna set (5 pcs) | 65 75 9 266 527 | 65 75 9 266 527 | F-series antenna set |
| Trunk antenna | 65 75 9 266 528 | 65 75 9 266 528 | |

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
| HUD projector unit | 62 30 9 270 393 | 62 30 9 358 967 | LCI color HUD |
| HUD windshield (LHD, sedan) | 51 31 7 208 607 | 51 31 7 379 836 | LCI different |
| Wiring harness (HUD) | 61 12 9 292 148 | 61 12 9 292 148 | |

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
| HK amplifier | 65 12 9 312 593 | 65 12 9 383 520 | LCI updated |
| HK midrange (front door, each) | 65 13 9 169 690 | 65 13 9 169 690 | |
| HK tweeter (front door, each) | 65 13 9 169 691 | 65 13 9 169 691 | |
| HK center speaker | 65 13 9 169 692 | 65 13 9 169 692 | Dashboard |
| HK subwoofer | 65 13 9 169 693 | 65 13 9 169 693 | Under front seat |
| HK rear speaker (each) | 65 13 9 169 694 | 65 13 9 169 694 | Rear parcel shelf |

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
| Soft close actuator (front L) | 51 21 7 305 523 | 51 21 7 305 523 | SA 323 |
| Soft close actuator (front R) | 51 21 7 305 524 | 51 21 7 305 524 | |
| Soft close actuator (rear L) | 51 22 7 305 525 | 51 22 7 305 525 | |
| Soft close actuator (rear R) | 51 22 7 305 526 | 51 22 7 305 526 | |
| Wiring harness (per door) | 61 12 9 292 150 | 61 12 9 292 150 | |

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
