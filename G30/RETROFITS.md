# G30 Retrofit Coding Plans

Platform: G30/G31 (5 Series)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. G-series uses BDC module.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Pre-LCI = 2016–2020, LCI = 2020–2023.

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
| Power fold mirror (driver, LHD) | 51 16 7 400 531 | 51 16 7 519 201 | |
| Power fold mirror (pass, LHD) | 51 16 7 400 532 | 51 16 7 519 202 | |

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
| HUD projector unit | 62 30 9 358 967 | 62 30 9 503 591 | |
| HUD windshield (LHD) | 51 31 7 400 537 | 51 31 7 519 207 | |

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

## Comfort Access

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| CA door handle (front L) | 51 21 7 400 541 | 51 21 7 519 211 | |
| CA door handle (front R) | 51 21 7 400 542 | 51 21 7 519 212 | |
| CA door handle (rear L) | 51 22 7 400 543 | 51 22 7 519 213 | |
| CA door handle (rear R) | 51 22 7 400 544 | 51 22 7 519 214 | |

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

## Soft Close Doors

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Soft close unit (front L) | 51 21 7 400 547 | 51 21 7 519 217 | |
| Soft close unit (front R) | 51 21 7 400 548 | 51 21 7 519 218 | |
| Soft close unit (rear L) | 51 22 7 400 549 | 51 22 7 519 219 | |
| Soft close unit (rear R) | 51 22 7 400 550 | 51 22 7 519 220 | |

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

## Ambient Lighting (Extended)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Ambient light strips (door set) | 63 31 9 400 553 – 556 | 63 31 9 519 223 – 226 | |
| Ambient dash strip | 63 31 9 400 557 | 63 31 9 519 227 | |

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable ambient lighting | BDC | AMBIENTES_LICHT | aktiv |
| Color selection | BDC | AMBIENTE_FARBE | mehrfarbig |
| Extended zones | BDC | AMBIENTE_ERWEITERT | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 4UR | Interior light package |

---

## Bowers & Wilkins Audio

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| B&W amplifier | 65 12 9 400 561 | 65 12 9 519 231 | |
| B&W diamond tweeter (each) | 65 13 9 400 563 | 65 13 9 519 233 | |
| B&W midrange (each) | 65 13 9 400 564 | 65 13 9 519 234 | |
| B&W subwoofer | 65 13 9 400 565 | 65 13 9 519 235 | |
| B&W center speaker | 65 13 9 400 566 | 65 13 9 519 236 | |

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
| Wireless charging pad | 84 10 2 449 887 | 84 10 9 519 239 | |
| NFC antenna | 65 20 2 449 888 | 65 20 9 519 240 | |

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

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Gesture control sensor | 65 50 9 400 571 | 65 50 9 519 243 | |
| IR sensor module | 65 50 9 400 572 | 65 50 9 519 244 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable gesture control | HU_MGU | GESTIK_STEUERUNG | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6U8 | Gesture control |
