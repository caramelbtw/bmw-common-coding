# E70 Retrofit Coding Plans

Platform: E70/E71 (X5/X6)  
Tools: NCS Expert, E-Sys, WinKFP

> Physical hardware install required first. Always back up original coding before changes.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Pre-LCI = 2007–2010, LCI = 2010–2013.

---

## Heated Seats

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Seat heating pad (driver, backrest) | 64 11 6 927 901 | 64 11 6 927 901 | Universal E-series pad |
| Seat heating pad (driver, cushion) | 64 11 6 927 903 | 64 11 6 927 903 | |
| Seat heating pad (pass, backrest) | 64 11 6 927 902 | 64 11 6 927 902 | |
| Seat heating pad (pass, cushion) | 64 11 6 927 904 | 64 11 6 927 904 | |
| Rear seat heating pad (each side) | 64 11 6 972 363 | 64 11 6 972 363 | X5-specific rear |
| Seat heating button | 61 31 9 163 292 | 61 31 9 196 096 | LCI updated style |
| IHKA control unit (if needed) | 64 11 9 221 854 | 64 11 9 287 340 | Only if base has no IHKA |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Enable rear heated seats | IHKA | SITZHEIZUNG_FOND | aktiv |
| Heating stages | IHKA | SITZHEIZUNG_STUFEN | 3_stufen |

---

## Heated Steering Wheel

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Heated steering wheel (standard) | 32 30 6 795 569 | 32 30 6 795 569 | Non-M Sport |
| Heated steering wheel (M Sport) | 32 30 6 795 571 | 32 30 6 795 571 | Thicker grip |
| Slip ring / clockspring | 61 31 9 122 509 | 61 31 9 122 509 | |
| Heating button | 61 31 9 163 294 | 61 31 9 196 066 | |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |

---

## Sport / M Steering Wheel with Paddles

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| M Sport wheel (non-heated) | 32 30 2 165 395 | 32 30 2 165 395 | Standard leather |
| M Sport wheel (heated) | 32 30 6 795 571 | 32 30 6 795 571 | |
| M Sport airbag | 32 30 6 780 476 | 32 30 6 780 476 | Round M badge |
| Paddle shifter (left) | 61 31 9 210 592 | 61 31 9 210 592 | |
| Paddle shifter (right) | 61 31 9 210 591 | 61 31 9 210 591 | |

### Coding — SZL
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddle shifters | SZL | SCHALTWIPPEN | aktiv |
| Enable multifunction | SZL | MFL | aktiv |

### Coding — EGS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddle input | EGS | SCHALTWIPPEN_VERBAUT | aktiv |

---

## Folding Mirrors

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Power fold mirror (driver, LHD) | 51 16 7 174 387 | 51 16 7 174 387 | E70 specific |
| Power fold mirror (pass, LHD) | 51 16 7 174 388 | 51 16 7 174 388 | |
| Mirror fold switch | 61 31 9 218 044 | 61 31 9 218 044 | Door panel mounted |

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
| Camera module | 66 53 9 240 351 | 66 53 9 240 351 | CMOS module |
| Tailgate handle with camera | 51 13 7 170 966 | 51 13 7 170 966 | X5 tailgate mount |
| LVDS video cable | 61 11 9 345 730 | 61 11 9 345 730 | Camera to CIC |

### Coding — CIC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear camera | CIC | RUECKFAHRKAMERA | aktiv |
| Camera guidelines | CIC | KAMERA_HILFSLINIEN | aktiv |
| Camera in reverse | CIC | KAMERA_REVERSE | aktiv |

---

## LED Headlights (Xenon to Adaptive LED)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Adaptive xenon headlight (driver) | 63 12 7 192 559 | — | Pre-LCI bi-xenon |
| Adaptive xenon headlight (pass) | 63 12 7 192 560 | — | |
| LCI adaptive LED headlight (driver) | — | 63 11 7 240 789 | Full LED |
| LCI adaptive LED headlight (pass) | — | 63 11 7 240 790 | |
| LED driver module | — | 63 11 7 271 901 | Control unit |
| Wiring adapter (pre-LCI to LCI) | — | 61 12 2 179 237 | Connector adaptation |

> Pre-LCI to LCI LED swap requires headlight bracket modification and wiring adapter. Not plug-and-play.

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Headlight type | FRM | SCHEINWERFER_TYP | led |
| Enable LED DRL | FRM | LED_DRL | aktiv |
| Headlight leveling | FRM | LWR_TYP | led |

---

## Comfort Access

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Comfort access ECU | 61 35 9 187 079 | 61 35 9 187 079 | |
| CA door handle (front L, LHD) | 51 21 7 118 467 | 51 21 7 315 017 | LCI restyled |
| CA door handle (front R, LHD) | 51 21 7 118 468 | 51 21 7 315 018 | |
| CA door handle (rear L) | 51 22 7 118 469 | 51 22 7 315 019 | |
| CA door handle (rear R) | 51 22 7 118 470 | 51 22 7 315 020 | |
| Interior antenna set | 65 75 9 119 968 | 65 75 9 119 968 | |
| Tailgate antenna | 65 75 9 145 752 | 65 75 9 145 752 | |

### Coding — CAS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable comfort access | CAS | KOMFORTZUGANG | aktiv |
| Keyless trunk | CAS | HECKKLAPPE_KOMFORT | aktiv |
| Keyless start | CAS | KEYLESS_START | aktiv |

---

## Power Tailgate Retrofit

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Electric tailgate strut (L) | 51 24 7 294 471 | 51 24 7 294 471 | SA 316 |
| Electric tailgate strut (R) | 51 24 7 294 472 | 51 24 7 294 472 | |
| Tailgate ECU | 61 35 9 200 107 | 61 35 9 200 107 | Spindle drive controller |
| Tailgate switch (interior) | 61 31 9 218 043 | 61 31 9 218 043 | |
| Wiring harness (tailgate) | 61 12 9 217 028 | 61 12 9 217 028 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable electric tailgate | FRM | HECKKLAPPE_ELEKTRISCH | aktiv |
| Enable tailgate button | FRM | HECKKLAPPE_TASTER | aktiv |
| Tailgate speed | FRM | HECKKLAPPE_GESCHW | standard |
| Key fob tailgate open | CAS | HECKKLAPPE_FB | aktiv |

---

## Ambient Lighting

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Ambient light strip (door, L front) | 63 31 9 200 293 | 63 31 9 200 293 | Single color |
| Ambient light strip (door, R front) | 63 31 9 200 294 | 63 31 9 200 294 | |
| Ambient light strip (door, L rear) | 63 31 9 200 297 | 63 31 9 200 297 | |
| Ambient light strip (door, R rear) | 63 31 9 200 298 | 63 31 9 200 298 | |
| Ambient module | 63 31 9 200 295 | 63 31 9 200 295 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable ambient lighting | FRM | AMBIENTES_LICHT | aktiv |
| Ambient brightness | FRM | AMBIENTES_LICHT_HELLIGKEIT | aktiv |

---

## Head-Up Display (HUD)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| HUD projector unit | 62 30 9 228 226 | 62 30 9 228 226 | SA 610 |
| HUD windshield (clear, LHD) | 51 31 7 164 867 | 51 31 7 210 835 | LCI different part |
| Wiring harness (HUD) | 61 12 9 217 029 | 61 12 9 217 029 | Dashboard routing |

### Coding — HUD
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable HUD | HUD | HUD_VERBAUT | aktiv |
| HUD brightness | HUD | HUD_HELLIGKEIT | auto |
| Speed display | HUD | GESCHWINDIGKEIT | aktiv |
| Navigation arrows | HUD | NAVI_PFEILE | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 610 | Head-Up Display |

---

## Harman Kardon Audio Upgrade

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| HK amplifier | 65 12 9 229 764 | 65 12 9 312 593 | LCI updated amp |
| HK midrange speaker (each door) | 65 13 9 146 187 | 65 13 9 146 187 | |
| HK tweeter (each door) | 65 13 9 143 181 | 65 13 9 143 181 | |
| HK center speaker | 65 13 9 146 188 | 65 13 9 146 188 | Dashboard center |
| HK subwoofer | 65 13 9 143 212 | 65 13 9 143 212 | Under front seat |
| HK rear speaker (each) | 65 13 9 143 182 | 65 13 9 143 182 | D-pillar |
| Wiring harness (amp) | 61 12 9 217 031 | 61 12 9 217 031 | |

### Coding — CIC / NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | CIC | VERSTAERKER_TYP | harman_kardon |
| Speaker count | CIC | LAUTSPRECHER_ANZAHL | hk_config |
| Enable surround sound | CIC | SURROUND | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 677 | HiFi loudspeaker system Harman Kardon |
