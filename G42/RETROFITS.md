# G42 Retrofit Coding Plans

Platform: G42 (2 Series Coupe)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. G-series uses BDC module.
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
| Power fold mirror (driver, LHD) | 51 16 7 519 251 | G42-specific |
| Power fold mirror (pass, LHD) | 51 16 7 519 252 | |

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | BDC | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | BDC | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | BDC | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |

---

## Rear View Camera

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Camera module | 66 53 9 495 719 | |
| Trunk handle with camera | 51 13 7 519 257 | G42-specific |
| LVDS cable | 61 11 9 395 390 | |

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

## LED Headlights (Adaptive)

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Adaptive LED headlight (driver) | 63 11 7 519 261 | |
| Adaptive LED headlight (pass) | 63 11 7 519 262 | |
| LED driver module | 63 11 7 519 263 | |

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

| Part | All Production | Notes |
|------|---------------|-------|
| CA door handle (L) | 51 21 7 519 267 | G42-specific (2-door) |
| CA door handle (R) | 51 21 7 519 268 | |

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

| Part | All Production | Notes |
|------|---------------|-------|
| HUD projector unit | 62 30 9 503 591 | |
| HUD windshield (LHD) | 51 31 7 519 273 | G42-specific |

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

| Part | All Production | Notes |
|------|---------------|-------|
| Ambient light strip (L) | 63 31 9 519 277 | |
| Ambient light strip (R) | 63 31 9 519 278 | |
| Ambient dash strip | 63 31 9 519 279 | |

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
| HK amplifier | 65 12 9 519 283 | |
| HK midrange (each) | 65 13 9 519 285 | |
| HK tweeter (each) | 65 13 9 519 286 | |
| HK subwoofer | 65 13 9 519 287 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | HU_MGU | VERSTAERKER_TYP | harman_kardon |
| Speaker config | HU_MGU | LAUTSPRECHER_ANZAHL | hk_config |

### VO Changes
| Step | Description |
|------|-------------|
| Add 688 | Harman Kardon surround |
