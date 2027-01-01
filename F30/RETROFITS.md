# F30 Retrofit Coding Plans

Platform: F30/F31/F34  
Tools: E-Sys (with Launcher Pro), BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Pre-LCI = 2012–2015, LCI = 2015–2018.

---

## Heated Seats

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Seat heating pad (driver, backrest) | 64 11 7 237 907 | 64 11 7 237 907 | F-series element |
| Seat heating pad (driver, cushion) | 64 11 7 237 909 | 64 11 7 237 909 | |
| Seat heating pad (pass, backrest) | 64 11 7 237 908 | 64 11 7 237 908 | |
| Seat heating pad (pass, cushion) | 64 11 7 237 910 | 64 11 7 237 910 | |
| Seat heating button (driver) | 61 31 9 252 913 | 61 31 9 363 823 | LCI updated style |
| Seat heating button (pass) | 61 31 9 252 914 | 61 31 9 363 824 | |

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
| Heated steering wheel (standard) | 32 30 6 854 753 | 32 30 6 854 753 | Non-M |
| Heated steering wheel (M Sport) | 32 30 7 848 339 | 32 30 7 848 339 | Flat bottom |
| Slip ring / clockspring | 61 31 9 253 269 | 61 31 9 253 269 | |
| Heating button | 61 31 9 252 915 | 61 31 9 363 825 | |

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
| M Sport wheel (non-heated) | 32 30 7 845 940 | 32 30 7 845 940 | |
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
| Power fold mirror (driver, LHD) | 51 16 7 285 009 | 51 16 7 345 681 | LCI new housings |
| Power fold mirror (pass, LHD) | 51 16 7 285 010 | 51 16 7 345 682 | |
| Mirror fold switch | 61 31 9 252 915 | 61 31 9 363 825 | |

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
| Camera module | 66 53 9 240 351 | 66 53 9 384 802 | LCI upgraded |
| Trunk handle with camera (sedan) | 51 13 7 314 526 | 51 13 7 411 480 | LCI different part |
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

## LED Headlights (Xenon to Adaptive LED)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Adaptive xenon headlight (driver) | 63 11 7 338 705 | — | Pre-LCI bi-xenon |
| Adaptive xenon headlight (pass) | 63 11 7 338 706 | — | |
| LCI adaptive LED headlight (driver) | — | 63 11 7 419 619 | Full LED |
| LCI adaptive LED headlight (pass) | — | 63 11 7 419 620 | |
| LED driver module | — | 63 11 7 427 613 | |
| Wiring adapter (pre-LCI to LCI) | — | 61 12 9 395 419 | Connector adaptation |

> Pre-LCI to LCI LED swap is common but not plug-and-play. Wiring adapter required.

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
| CA door handle (front L, LHD) | 51 21 7 292 745 | 51 21 7 400 535 | LCI restyled |
| CA door handle (front R, LHD) | 51 21 7 292 746 | 51 21 7 400 536 | |
| CA door handle (rear L) | 51 22 7 292 747 | 51 22 7 400 537 | |
| CA door handle (rear R) | 51 22 7 292 748 | 51 22 7 400 538 | |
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

## Apple CarPlay (NBT Evo Retrofit)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| NBT Evo ID5/ID6 head unit | 65 12 5 A19 200 | 65 12 9 383 520 | LCI may have Evo already |
| USB hub | 84 10 9 353 083 | 84 10 9 353 083 | |
| Touch controller (if CIC upgrade) | 65 82 9 350 723 | — | Only if pre-LCI CIC |
| GPS/WiFi antenna | 65 20 9 325 718 | 65 20 9 325 718 | |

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

## Head-Up Display

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| HUD projector unit | 62 30 9 270 393 | 62 30 9 358 967 | LCI full-color |
| HUD windshield (sedan, LHD) | 51 31 7 285 044 | 51 31 7 379 836 | Must be HUD-compatible |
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
| HK center speaker | 65 13 9 169 692 | 65 13 9 169 692 | |
| HK subwoofer | 65 13 9 169 693 | 65 13 9 169 693 | Under seat |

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

## Ambient Lighting

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Ambient light strip (door, L front) | 63 31 9 351 879 | 63 31 9 351 879 | Multi-color on LCI |
| Ambient light strip (door, R front) | 63 31 9 351 880 | 63 31 9 351 880 | |
| Ambient light strip (door, L rear) | 63 31 9 351 881 | 63 31 9 351 881 | |
| Ambient light strip (door, R rear) | 63 31 9 351 882 | 63 31 9 351 882 | |
| Ambient module | 63 31 9 351 883 | 63 31 9 351 883 | Dimming controller |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable ambient lighting | FRM | AMBIENTES_LICHT | aktiv |
| Color selection | FRM | AMBIENTE_FARBE | mehrfarbig |
| Brightness adjust | FRM | AMBIENTE_HELLIGKEIT | einstellbar |

### VO Changes
| Step | Description |
|------|-------------|
| Add 4UR | Interior light package |
