# G26 Retrofit Coding Plans

Platform: G26 (4 Series Gran Coupe / i4)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. G-series uses BDC module. i4 (eDrive) uses EME instead of DME.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Production from 2021.

---

## Heated Seats

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Seat heating pad (driver, backrest) | 64 11 9 458 527 | |
| Seat heating pad (driver, cushion) | 64 11 9 458 529 | |
| Seat heating pad (pass, backrest) | 64 11 9 458 528 | |
| Seat heating pad (pass, cushion) | 64 11 9 458 530 | |
| Rear seat heating pad (each) | 64 11 9 458 531 | |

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

| Part | All Production | Notes |
|------|---------------|-------|
| Heated M Sport wheel | 32 30 7 915 623 | |
| Heated wheel (non-M) | 32 30 7 915 621 | |
| Slip ring | 61 31 9 395 400 | |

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

| Part | All Production | Notes |
|------|---------------|-------|
| Power fold mirror (driver, LHD) | 51 16 7 519 131 | Shares with G20 LCI |
| Power fold mirror (pass, LHD) | 51 16 7 519 132 | |

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | BDC | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | BDC | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | BDC | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |

---

## Surround View (360 Camera)

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| TRSVC module | 66 51 9 475 690 | |
| Front camera | 66 53 9 495 718 | |
| Rear camera | 66 53 9 495 719 | |
| Side camera (L) | 66 53 9 495 720 | |
| Side camera (R) | 66 53 9 495 721 | |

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

| Part | All Production | Notes |
|------|---------------|-------|
| HUD projector unit | 62 30 9 503 591 | |
| HUD windshield (LHD) | 51 31 7 519 183 | G26-specific |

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

## Comfort Access

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| CA door handle (front L) | 51 21 7 519 149 | Shares with G20 LCI |
| CA door handle (front R) | 51 21 7 519 150 | |
| CA door handle (rear L) | 51 22 7 519 151 | |
| CA door handle (rear R) | 51 22 7 519 152 | |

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

| Part | All Production | Notes |
|------|---------------|-------|
| Ambient light strips (door set) | 63 31 9 519 161 – 164 | Shares with G20 LCI |
| Ambient dash strip | 63 31 9 519 165 | |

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

| Part | All Production | Notes |
|------|---------------|-------|
| HK amplifier | 65 12 9 519 169 | Shares with G20 LCI |
| HK midrange (each) | 65 13 9 519 171 | |
| HK tweeter (each) | 65 13 9 519 172 | |
| HK subwoofer | 65 13 9 519 173 | |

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

## Wireless Charging

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Wireless charging pad | 84 10 9 519 177 | |
| NFC antenna | 65 20 9 519 178 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable wireless charging | HU_MGU | WIRELESS_CHARGING | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6NR | Wireless charging |
