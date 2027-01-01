# G29 Retrofit Coding Plans

Platform: G29 (Z4)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. G-series uses BDC module.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Production from 2018. No formal LCI split.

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
| Heated M Sport wheel | 32 30 7 851 525 | |
| Heated wheel (non-M) | 32 30 7 851 523 | |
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
| Power fold mirror (driver, LHD) | 51 16 7 442 793 | Z4-specific |
| Power fold mirror (pass, LHD) | 51 16 7 442 794 | |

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
| Camera module | 66 53 9 384 802 | |
| Trunk camera mount | 51 13 7 442 799 | Z4-specific |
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

## Head-Up Display

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| HUD projector unit | 62 30 9 464 017 | |
| HUD windshield (Z4 LHD) | 51 31 7 442 805 | Z4-specific |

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
| CA door handle (L) | 51 21 7 442 809 | Z4-specific (2-door) |
| CA door handle (R) | 51 21 7 442 810 | |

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
| Ambient light strip (L) | 63 31 9 442 815 | Z4-specific |
| Ambient light strip (R) | 63 31 9 442 816 | |
| Ambient dash strip | 63 31 9 442 817 | |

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
| HK amplifier | 65 12 9 442 821 | |
| HK midrange (each) | 65 13 9 442 823 | |
| HK tweeter (each) | 65 13 9 442 824 | |
| HK subwoofer | 65 13 9 442 825 | |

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
| Wireless charging pad | 84 10 2 449 887 | Center console |
| NFC antenna | 65 20 2 449 888 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable wireless charging | HU_MGU | WIRELESS_CHARGING | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6NR | Wireless charging |

---

## Wind Deflector

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Wind deflector | 54 34 7 442 831 | Z4-specific |

> No coding required — mechanical install only.
