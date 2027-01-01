# F90 Retrofit Coding Plans

Platform: F90/F91/F92/F93 (M5/M8)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Pre-LCI = 2017–2020, LCI = 2020–2023. F91/F92/F93 (M8) from 2019.

---

## Heated Seats

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Seat heating pad (driver, backrest) | 64 11 7 237 907 | 64 11 7 237 907 | |
| Seat heating pad (driver, cushion) | 64 11 7 237 909 | 64 11 7 237 909 | |
| Seat heating pad (pass, backrest) | 64 11 7 237 908 | 64 11 7 237 908 | |
| Seat heating pad (pass, cushion) | 64 11 7 237 910 | 64 11 7 237 910 | |
| Rear seat heating pad (each) | 64 11 7 237 911 | 64 11 7 237 911 | M5 sedan only |
| Seat heating button | 61 31 9 363 823 | 61 31 9 459 893 | LCI revised |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Enable rear heated seats | IHKA | SITZHEIZUNG_FOND | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 494 | Seat heating |

---

## Heated Steering Wheel

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Heated M wheel | 32 30 7 848 339 | 32 30 7 851 525 | LCI new M wheel |
| Slip ring | 61 31 9 253 269 | 61 31 9 253 269 | |
| Heating button | 61 31 9 363 824 | 61 31 9 459 894 | |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 248 | Steering wheel heating |

---

## Surround View (360 Camera)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| TRSVC module | 66 51 9 384 801 | 66 51 9 475 690 | LCI upgraded |
| Front camera | 66 53 9 384 803 | 66 53 9 495 718 | |
| Rear camera | 66 53 9 384 802 | 66 53 9 495 719 | |
| Side camera (L) | 66 53 9 384 804 | 66 53 9 495 720 | In mirror housing |
| Side camera (R) | 66 53 9 384 805 | 66 53 9 495 721 | |

### Coding — HU_NBT / HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable surround view | HU_NBT | SURROUND_VIEW | aktiv |
| Top view | HU_NBT | TOP_VIEW | aktiv |
| 3D view | HU_NBT | 3D_VIEW | aktiv |
| Side view | HU_NBT | SIDE_VIEW | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 5DL | Surround view |

---

## Head-Up Display

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| HUD projector unit | 62 30 9 464 017 | 62 30 9 503 591 | LCI upgraded |
| HUD windshield (F90 sedan, LHD) | 51 31 7 438 497 | 51 31 7 503 595 | |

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

## Apple CarPlay / Android Auto

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| NBT Evo head unit | 65 12 9 383 520 | — | Pre-LCI |
| MGU head unit | — | 65 12 9 506 260 | LCI iDrive 7 |
| WiFi antenna | 65 20 9 325 718 | 65 20 9 503 597 | |

### Coding — HU_NBT / HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable CarPlay | HU_NBT / HU_MGU | APPLE_CARPLAY | aktiv |
| Wireless CarPlay | HU_NBT / HU_MGU | CARPLAY_WIRELESS | aktiv |
| Android Auto | HU_MGU | ANDROID_AUTO | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6CP | Apple CarPlay preparation |

---

## Ambient Lighting (Extended)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Ambient light strips (door set) | 63 31 9 381 327 – 330 | 63 31 9 503 601 – 604 | |
| Ambient light dash strip | 63 31 9 381 331 | 63 31 9 503 605 | |
| Ambient module | 63 31 9 381 335 | 63 31 9 503 609 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable ambient lighting | FRM | AMBIENTES_LICHT | aktiv |
| Color selection | FRM | AMBIENTE_FARBE | mehrfarbig |
| Extended zones | FRM | AMBIENTE_ERWEITERT | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 4UR | Interior light package |

---

## Bowers & Wilkins Audio

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| B&W amplifier | 65 12 9 381 337 | 65 12 9 503 611 | |
| B&W diamond tweeter (each) | 65 13 9 381 339 | 65 13 9 503 613 | |
| B&W midrange (each) | 65 13 9 381 340 | 65 13 9 503 614 | |
| B&W subwoofer | 65 13 9 381 341 | 65 13 9 503 615 | |
| B&W center speaker | 65 13 9 381 342 | 65 13 9 503 616 | |

### Coding — HU_NBT / HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | HU_NBT / HU_MGU | VERSTAERKER_TYP | bowers_wilkins |
| Speaker config | HU_NBT / HU_MGU | LAUTSPRECHER_ANZAHL | bw_config |
| 3D surround | HU_NBT / HU_MGU | SURROUND_3D | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 688 | Bowers & Wilkins Diamond surround |

---

## Soft Close Doors

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Soft close unit (front L) | 51 21 7 305 523 | 51 21 7 305 523 | |
| Soft close unit (front R) | 51 21 7 305 524 | 51 21 7 305 524 | |
| Soft close unit (rear L) | 51 22 7 305 525 | 51 22 7 305 525 | M5 sedan only |
| Soft close unit (rear R) | 51 22 7 305 526 | 51 22 7 305 526 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable soft close front | FRM | TUER_SOFT_CLOSE_VORN | aktiv |
| Enable soft close rear | FRM | TUER_SOFT_CLOSE_HINTEN | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 323 | Soft close automatic doors |

---

## Wireless Charging

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Wireless charging pad | 84 10 2 449 887 | 84 10 9 503 617 | LCI updated |
| NFC antenna | 65 20 2 449 888 | 65 20 9 503 618 | |

### Coding — HU_NBT / HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable wireless charging | HU_NBT / HU_MGU | WIRELESS_CHARGING | aktiv |
| NFC key pairing | HU_NBT / HU_MGU | NFC | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6NR | Wireless charging |

---

## Gesture Control

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Gesture control sensor | 65 50 9 381 347 | Above interior mirror |
| IR sensor module | 65 50 9 381 348 | |

### Coding — HU_NBT / HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable gesture control | HU_NBT / HU_MGU | GESTIK_STEUERUNG | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6U8 | Gesture control |
