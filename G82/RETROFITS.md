# G82 Retrofit Coding Plans

Platform: G82/G83 (M4 Coupe/Convertible)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. G-series uses BDC module.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Pre-LCI = 2021–2024, LCI = 2024+. CSL model may differ.

---

## Heated Seats

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Seat heating pad (driver, backrest) | 64 11 9 458 527 | 64 11 9 503 701 | LCI new generation |
| Seat heating pad (driver, cushion) | 64 11 9 458 529 | 64 11 9 503 703 | |
| Seat heating pad (pass, backrest) | 64 11 9 458 528 | 64 11 9 503 702 | |
| Seat heating pad (pass, cushion) | 64 11 9 458 530 | 64 11 9 503 704 | |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 494 | Seat heating |

---

## Heated Steering Wheel

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Heated M wheel | 32 30 7 915 623 | 32 30 7 915 625 | LCI updated |
| Slip ring | 61 31 9 395 400 | 61 31 9 503 711 | |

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
| TRSVC module | 66 51 9 475 690 | 66 51 9 503 715 | |
| Front camera | 66 53 9 495 718 | 66 53 9 503 717 | |
| Rear camera | 66 53 9 495 719 | 66 53 9 503 718 | |
| Side camera (L) | 66 53 9 495 720 | 66 53 9 503 719 | |
| Side camera (R) | 66 53 9 495 721 | 66 53 9 503 720 | |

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
| HUD projector unit | 62 30 9 503 591 | 62 30 9 503 725 | LCI AR HUD |
| HUD windshield (coupe, LHD) | 51 31 7 519 273 | 51 31 7 503 801 | |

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

## Folding Mirrors

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Power fold mirror (driver, LHD) | 51 16 7 519 251 | 51 16 7 503 805 | LCI updated |
| Power fold mirror (pass, LHD) | 51 16 7 519 252 | 51 16 7 503 806 | |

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
| CA door handle (L) | 51 21 7 519 267 | 51 21 7 503 811 | LCI updated |
| CA door handle (R) | 51 21 7 519 268 | 51 21 7 503 812 | |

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

## Ambient Lighting

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Ambient light strip (L) | 63 31 9 519 277 | 63 31 9 503 817 | |
| Ambient light strip (R) | 63 31 9 519 278 | 63 31 9 503 818 | |
| Ambient dash strip | 63 31 9 519 279 | 63 31 9 503 819 | |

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
| HK amplifier | 65 12 9 519 283 | 65 12 9 503 823 | |
| HK midrange (each) | 65 13 9 519 285 | 65 13 9 503 825 | |
| HK tweeter (each) | 65 13 9 519 286 | 65 13 9 503 826 | |
| HK subwoofer | 65 13 9 519 287 | 65 13 9 503 827 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | HU_MGU | VERSTAERKER_TYP | harman_kardon |
| Speaker config | HU_MGU | LAUTSPRECHER_ANZAHL | hk_config |

### VO Changes
| Step | Description |
|------|-------------|
| Add 688 | Harman Kardon surround |

---

## Carbon Fiber Roof

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| CFRP roof panel (G82 coupe) | 41 00 7 503 831 | Standard on CSL |

> Major body modification requiring professional installation.

### Coding — DME
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Vehicle weight adjustment | DME | FAHRZEUGGEWICHT | carbon_dach |

---

## Wireless Charging

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Wireless charging pad | 84 10 2 449 887 | 84 10 9 503 835 | |
| NFC antenna | 65 20 2 449 888 | 65 20 9 503 836 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable wireless charging | HU_MGU | WIRELESS_CHARGING | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6NR | Wireless charging |
