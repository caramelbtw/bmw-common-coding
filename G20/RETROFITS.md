# G20 Retrofit Coding Plans

Platform: G20/G21 (3 Series)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. G-series uses BDC module.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Pre-LCI = 2018–2022, LCI = 2022–2025.

---

## Heated Seats

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Seat heating pad (driver, backrest) | 64 11 9 458 527 | 64 11 9 458 527 | |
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

### VO Changes
| Step | Description |
|------|-------------|
| Add 494 | Seat heating |

---

## Heated Steering Wheel

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Heated M Sport wheel | 32 30 7 851 525 | 32 30 7 915 623 | |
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
| Power fold mirror (driver, LHD) | 51 16 7 442 743 | 51 16 7 519 131 | |
| Power fold mirror (pass, LHD) | 51 16 7 442 744 | 51 16 7 519 132 | |

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | BDC | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | BDC | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | BDC | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |

---

## Rear View Camera

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Camera module | 66 53 9 384 802 | 66 53 9 495 719 | |
| Trunk handle with camera | 51 13 7 442 749 | 51 13 7 519 137 | |
| LVDS cable | 61 11 9 395 390 | 61 11 9 395 390 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear camera | HU_MGU | RUECKFAHRKAMERA | aktiv |
| Dynamic guidelines | HU_MGU | KAMERA_HILFSLINIEN | dynamisch |

### VO Changes
| Step | Description |
|------|-------------|
| Add 3AG | Rear view camera |

---

## Surround View (360 Camera)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| TRSVC module | 66 51 9 384 801 | 66 51 9 475 690 | |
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
| Adaptive LED headlight (driver) | 63 11 7 466 103 | 63 11 7 519 141 | LCI new design |
| Adaptive LED headlight (pass) | 63 11 7 466 104 | 63 11 7 519 142 | |
| LED driver module | 63 11 7 466 105 | 63 11 7 519 143 | |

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
| CA door handle (front L) | 51 21 7 442 757 | 51 21 7 519 149 | |
| CA door handle (front R) | 51 21 7 442 758 | 51 21 7 519 150 | |
| CA door handle (rear L) | 51 22 7 442 759 | 51 22 7 519 151 | |
| CA door handle (rear R) | 51 22 7 442 760 | 51 22 7 519 152 | |

> G-series comfort access integrated in BDC.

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

## Head-Up Display

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| HUD projector unit | 62 30 9 464 017 | 62 30 9 503 591 | |
| HUD windshield (LHD) | 51 31 7 442 763 | 51 31 7 519 155 | |

### Coding — HUD
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable HUD | HUD | HUD_VERBAUT | aktiv |
| Speed display | HUD | GESCHWINDIGKEIT | aktiv |
| Navigation arrows | HUD | NAVI_PFEILE | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 610 | Head-Up Display |

---

## Ambient Lighting

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Ambient light strips (door set) | 63 31 9 442 769 – 772 | 63 31 9 519 161 – 164 | |
| Ambient dash strip | 63 31 9 442 773 | 63 31 9 519 165 | |

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable ambient lighting | BDC | AMBIENTES_LICHT | aktiv |
| Color selection | BDC | AMBIENTE_FARBE | mehrfarbig |

### VO Changes
| Step | Description |
|------|-------------|
| Add 4UR | Interior light package |

---

## Harman Kardon Audio

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| HK amplifier | 65 12 9 442 777 | 65 12 9 519 169 | |
| HK midrange (each) | 65 13 9 442 779 | 65 13 9 519 171 | |
| HK tweeter (each) | 65 13 9 442 780 | 65 13 9 519 172 | |
| HK subwoofer | 65 13 9 442 781 | 65 13 9 519 173 | |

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
| Wireless charging pad | 84 10 2 449 887 | 84 10 9 519 177 | |
| NFC antenna | 65 20 2 449 888 | 65 20 9 519 178 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable wireless charging | HU_MGU | WIRELESS_CHARGING | aktiv |
| NFC key pairing | HU_MGU | NFC | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6NR | Wireless charging |
