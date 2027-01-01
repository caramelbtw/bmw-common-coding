# E84 Retrofit Coding Plans

Platform: E84 (X1)  
Tools: NCS Expert, E-Sys

> Physical hardware install required first. Always back up original coding before changes.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Pre-LCI = 2009–2012, LCI = 2012–2015.

---

## Heated Seats

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Seat heating pad (driver, backrest) | 64 11 6 927 901 | 64 11 6 927 901 | Universal E-series |
| Seat heating pad (driver, cushion) | 64 11 6 927 903 | 64 11 6 927 903 | |
| Seat heating pad (pass, backrest) | 64 11 6 927 902 | 64 11 6 927 902 | |
| Seat heating pad (pass, cushion) | 64 11 6 927 904 | 64 11 6 927 904 | |
| Seat heating button (driver) | 61 31 9 225 852 | 61 31 9 225 852 | X1 center console |
| Seat heating button (pass) | 61 31 9 225 853 | 61 31 9 225 853 | |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Heating stages | IHKA | SITZHEIZUNG_STUFEN | 3_stufen |

---

## Heated Steering Wheel

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Heated steering wheel | 32 30 6 795 569 | 32 30 6 795 569 | Standard heated |
| Slip ring / clockspring | 61 31 9 122 509 | 61 31 9 122 509 | |
| Heating button | 61 31 9 225 854 | 61 31 9 225 854 | X1 console button |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |

---

## Folding Mirrors

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Power fold mirror (driver, LHD) | 51 16 7 307 505 | 51 16 7 307 505 | |
| Power fold mirror (pass, LHD) | 51 16 7 307 506 | 51 16 7 307 506 | |
| Mirror fold switch | 61 31 9 218 044 | 61 31 9 218 044 | |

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
| Tailgate handle with camera | 51 13 2 990 786 | 51 13 2 990 786 | X1 tailgate |
| LVDS video cable | 61 11 9 345 730 | 61 11 9 345 730 | Camera to CIC |

### Coding — CIC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear camera | CIC | RUECKFAHRKAMERA | aktiv |
| Camera guidelines | CIC | KAMERA_HILFSLINIEN | aktiv |
| Camera in reverse | CIC | KAMERA_REVERSE | aktiv |

---

## LED Headlights

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Xenon headlight (driver) | 63 11 7 290 979 | — | Pre-LCI bi-xenon |
| Xenon headlight (pass) | 63 11 7 290 980 | — | |
| LCI LED headlight (driver) | — | 63 11 7 334 075 | Full LED |
| LCI LED headlight (pass) | — | 63 11 7 334 076 | |
| LED driver module | — | 63 11 7 271 901 | |

> Pre-LCI E84 only offered halogen and xenon. Full LED requires LCI headlight swap with wiring adapter.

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
| CA door handle (front L, LHD) | 51 21 7 307 535 | 51 21 7 307 535 | X1 specific |
| CA door handle (front R, LHD) | 51 21 7 307 536 | 51 21 7 307 536 | |
| CA door handle (rear L) | 51 22 7 307 537 | 51 22 7 307 537 | |
| CA door handle (rear R) | 51 22 7 307 538 | 51 22 7 307 538 | |
| Interior antenna set | 65 75 9 119 968 | 65 75 9 119 968 | |

### Coding — CAS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable comfort access | CAS | KOMFORTZUGANG | aktiv |
| Keyless trunk | CAS | HECKKLAPPE_KOMFORT | aktiv |
| Keyless start | CAS | KEYLESS_START | aktiv |

---

## Park Distance Control (PDC)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| PDC module | 66 20 9 252 636 | 66 20 9 252 636 | |
| PDC sensor (each) | 66 20 9 196 705 | 66 20 9 196 705 | Color-match or paint |
| PDC button | 61 31 9 225 855 | 61 31 9 225 855 | X1 console |
| Wiring harness (rear) | 61 11 9 259 438 | 61 11 9 259 438 | |

### Coding — PDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear PDC | PDC | PDC_HINTEN | aktiv |
| Sensor count rear | PDC | SENSOREN_HINTEN | 4 |
| Enable PDC button | PDC | PDC_TASTER | aktiv |

---

## Harman Kardon Audio

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| HK amplifier | 65 12 9 229 764 | 65 12 9 312 593 | LCI updated amp |
| HK midrange speaker (each) | 65 13 9 146 187 | 65 13 9 146 187 | |
| HK tweeter (each) | 65 13 9 143 181 | 65 13 9 143 181 | |
| HK subwoofer | 65 13 9 143 212 | 65 13 9 143 212 | Under seat |

### Coding — CIC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | CIC | VERSTAERKER_TYP | harman_kardon |
| Speaker config | CIC | LAUTSPRECHER_ANZAHL | hk_config |
| Enable surround | CIC | SURROUND | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 677 | HiFi loudspeaker system Harman Kardon |
