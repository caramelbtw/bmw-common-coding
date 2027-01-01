# G01 Retrofit Coding Plans

Platform: G01/G02 (X3/X4)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. G-series uses BDC module (replaces FRM).
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Pre-LCI = 2017–2021, LCI = 2021–2024.

---

## Heated Seats

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Seat heating pad (driver, backrest) | 64 11 9 458 527 | 64 11 9 458 527 | G-series element |
| Seat heating pad (driver, cushion) | 64 11 9 458 529 | 64 11 9 458 529 | |
| Seat heating pad (pass, backrest) | 64 11 9 458 528 | 64 11 9 458 528 | |
| Seat heating pad (pass, cushion) | 64 11 9 458 530 | 64 11 9 458 530 | |
| Rear seat heating pad (each) | 64 11 9 458 531 | 64 11 9 458 531 | |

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
| Add 494 | Seat heating |

---

## Heated Steering Wheel

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Heated M Sport wheel | 32 30 7 851 525 | 32 30 7 915 623 | LCI revised |
| Heated wheel (non-M) | 32 30 7 851 523 | 32 30 7 915 621 | |
| Slip ring | 61 31 9 395 400 | 61 31 9 395 400 | |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 248 | Steering wheel heating |

---

## Folding Mirrors

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Power fold mirror (driver, LHD) | 51 16 7 419 629 | 51 16 7 519 053 | |
| Power fold mirror (pass, LHD) | 51 16 7 419 630 | 51 16 7 519 054 | |

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | BDC | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | BDC | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | BDC | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |

---

## Surround View (360 Camera)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| TRSVC module | 66 51 9 384 801 | 66 51 9 475 690 | LCI upgraded |
| Front camera | 66 53 9 384 803 | 66 53 9 495 718 | |
| Rear camera | 66 53 9 384 802 | 66 53 9 495 719 | |
| Side camera (L) | 66 53 9 384 804 | 66 53 9 495 720 | |
| Side camera (R) | 66 53 9 384 805 | 66 53 9 495 721 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable surround view | HU_MGU | SURROUND_VIEW | aktiv |
| Top view | HU_MGU | TOP_VIEW | aktiv |
| 3D view | HU_MGU | 3D_VIEW | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 5DL | Surround view |

---

## LED Headlights (Adaptive)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Adaptive LED headlight (driver) | 63 11 7 466 107 | 63 11 7 519 057 | LCI new design |
| Adaptive LED headlight (pass) | 63 11 7 466 108 | 63 11 7 519 058 | |
| LED driver module | 63 11 7 427 613 | 63 11 7 519 059 | |

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Headlight type | BDC | SCHEINWERFER_TYP | led |
| Adaptive function | BDC | AHL | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 552 | Adaptive LED headlights |

---

## Comfort Access

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Comfort access module (in BDC) | — | — | Integrated in G-series BDC |
| CA door handle (front L) | 51 21 7 419 637 | 51 21 7 519 065 | |
| CA door handle (front R) | 51 21 7 419 638 | 51 21 7 519 066 | |
| CA door handle (rear L) | 51 22 7 419 639 | 51 22 7 519 067 | |
| CA door handle (rear R) | 51 22 7 419 640 | 51 22 7 519 068 | |

> G-series comfort access is integrated into the BDC module. No separate CA ECU needed.

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable comfort access | BDC | KOMFORTZUGANG | aktiv |
| Keyless trunk | BDC | HECKKLAPPE_KOMFORT | aktiv |
| Keyless start | BDC | KEYLESS_START | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 322 | Comfort access |

---

## Apple CarPlay / Android Auto

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| MGU head unit | 65 12 9 506 260 | 65 12 9 879 921 | LCI iDrive 7+ |
| WiFi antenna | 65 20 9 503 597 | 65 20 9 879 925 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable CarPlay | HU_MGU | APPLE_CARPLAY | aktiv |
| Wireless CarPlay | HU_MGU | CARPLAY_WIRELESS | aktiv |
| Android Auto | HU_MGU | ANDROID_AUTO | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6CP | Apple CarPlay preparation |

---

## Head-Up Display

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| HUD projector unit | 62 30 9 464 017 | 62 30 9 503 591 | LCI upgraded |
| HUD windshield (LHD) | 51 31 7 438 497 | 51 31 7 519 073 | |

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

## Electric Tailgate (Hands-Free)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Foot kick sensor | 51 24 7 419 645 | 51 24 7 519 077 | |
| Sensor wiring | 61 12 9 419 646 | 61 12 9 519 078 | |

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable hands-free tailgate | BDC | HECKKLAPPE_KOMFORT | aktiv |
| Foot kick sensor | BDC | FUSSSENSOR_HECK | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 316 | Automatic tailgate operation |

---

## Harman Kardon Audio

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| HK amplifier | 65 12 9 419 649 | 65 12 9 519 081 | |
| HK midrange (each) | 65 13 9 419 651 | 65 13 9 519 083 | |
| HK tweeter (each) | 65 13 9 419 652 | 65 13 9 519 084 | |
| HK subwoofer | 65 13 9 419 653 | 65 13 9 519 085 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | HU_MGU | VERSTAERKER_TYP | harman_kardon |
| Speaker config | HU_MGU | LAUTSPRECHER_ANZAHL | hk_config |
| Surround sound | HU_MGU | SURROUND | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 688 | Harman Kardon surround |

---

## Wireless Charging

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Wireless charging pad | 84 10 2 449 887 | 84 10 9 519 089 | LCI updated |
| NFC antenna | 65 20 2 449 888 | 65 20 9 519 090 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable wireless charging | HU_MGU | WIRELESS_CHARGING | aktiv |
| NFC key pairing | HU_MGU | NFC | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6NR | Wireless charging |
