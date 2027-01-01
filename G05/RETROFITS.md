# G05 Retrofit Coding Plans

Platform: G05/G06 (X5/X6)  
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
| Third row heating (7-seat) | 64 11 9 458 533 | 64 11 9 458 533 | If equipped |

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

## Head-Up Display

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| HUD projector unit | 62 30 9 464 017 | 62 30 9 503 591 | |
| HUD windshield (LHD) | 51 31 7 438 497 | 51 31 7 519 095 | X5-specific |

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

## Folding Mirrors

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Power fold mirror (driver, LHD) | 51 16 7 419 661 | 51 16 7 519 097 | X5-specific |
| Power fold mirror (pass, LHD) | 51 16 7 419 662 | 51 16 7 519 098 | |

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | BDC | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | BDC | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | BDC | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |

---

## Comfort Access

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| CA door handle (front L) | 51 21 7 419 665 | 51 21 7 519 101 | |
| CA door handle (front R) | 51 21 7 419 666 | 51 21 7 519 102 | |
| CA door handle (rear L) | 51 22 7 419 667 | 51 22 7 519 103 | |
| CA door handle (rear R) | 51 22 7 419 668 | 51 22 7 519 104 | |

> G-series comfort access integrated in BDC — no separate CA ECU.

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

## Electric Tailgate (Hands-Free)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Foot kick sensor | 51 24 7 419 671 | 51 24 7 519 107 | X5-specific |
| Sensor wiring | 61 12 9 419 672 | 61 12 9 519 108 | |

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

## Soft Close Doors

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Soft close unit (front L) | 51 21 7 419 675 | 51 21 7 519 111 | |
| Soft close unit (front R) | 51 21 7 419 676 | 51 21 7 519 112 | |
| Soft close unit (rear L) | 51 22 7 419 677 | 51 22 7 519 113 | |
| Soft close unit (rear R) | 51 22 7 419 678 | 51 22 7 519 114 | |

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable soft close front | BDC | TUER_SOFT_CLOSE_VORN | aktiv |
| Enable soft close rear | BDC | TUER_SOFT_CLOSE_HINTEN | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 323 | Soft close automatic doors |

---

## Bowers & Wilkins Audio

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| B&W amplifier | 65 12 9 419 681 | 65 12 9 519 117 | |
| B&W diamond tweeter (each) | 65 13 9 419 683 | 65 13 9 519 119 | |
| B&W midrange (each) | 65 13 9 419 684 | 65 13 9 519 120 | |
| B&W subwoofer | 65 13 9 419 685 | 65 13 9 519 121 | |
| B&W center speaker | 65 13 9 419 686 | 65 13 9 519 122 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | HU_MGU | VERSTAERKER_TYP | bowers_wilkins |
| Speaker config | HU_MGU | LAUTSPRECHER_ANZAHL | bw_config |
| 3D surround | HU_MGU | SURROUND_3D | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 688 | Bowers & Wilkins Diamond surround |

---

## Wireless Charging

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Wireless charging pad | 84 10 2 449 887 | 84 10 9 519 125 | |
| NFC antenna | 65 20 2 449 888 | 65 20 9 519 126 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable wireless charging | HU_MGU | WIRELESS_CHARGING | aktiv |
| NFC key pairing | HU_MGU | NFC | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6NR | Wireless charging |

---

## Gesture Control

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Gesture control sensor | 65 50 9 419 689 | Above interior mirror |
| IR sensor module | 65 50 9 419 690 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable gesture control | HU_MGU | GESTIK_STEUERUNG | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6U8 | Gesture control |
