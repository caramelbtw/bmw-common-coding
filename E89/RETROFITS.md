# E89 Retrofit Coding Plans

Platform: E89 (Z4)  
Tools: NCS Expert, E-Sys

> Physical hardware install required first. Always back up original coding before changes.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. E89 had no formal LCI; minor production updates occurred ~2013.

---

## Heated Seats

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Seat heating pad (driver, backrest) | 64 11 6 927 901 | Universal E-series |
| Seat heating pad (driver, cushion) | 64 11 6 927 903 | |
| Seat heating pad (pass, backrest) | 64 11 6 927 902 | |
| Seat heating pad (pass, cushion) | 64 11 6 927 904 | |
| Seat heating button (driver) | 61 31 9 163 292 | E89 center stack |
| Seat heating button (pass) | 61 31 9 163 293 | |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Heating stages | IHKA | SITZHEIZUNG_STUFEN | 3_stufen |

---

## Heated Steering Wheel

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Heated steering wheel (standard) | 32 30 6 795 569 | |
| Heated steering wheel (M Sport) | 32 30 6 795 571 | |
| Slip ring / clockspring | 61 31 9 122 509 | |
| Heating button | 61 31 9 163 294 | |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |

---

## Sport / M Steering Wheel with Paddles

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| M Sport wheel (non-heated) | 32 30 2 165 395 | |
| M Sport wheel (heated) | 32 30 6 795 571 | |
| M Sport airbag | 32 30 6 780 476 | Round M badge |
| Paddle shifter (left) | 61 31 9 210 592 | Auto trans only |
| Paddle shifter (right) | 61 31 9 210 591 | |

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

| Part | All Production | Notes |
|------|---------------|-------|
| Power fold mirror (driver, LHD) | 51 16 7 263 455 | Z4-specific shape |
| Power fold mirror (pass, LHD) | 51 16 7 263 456 | |
| Mirror fold switch | 61 31 6 962 506 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | FRM | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | FRM | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | FRM | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |

---

## Rear View Camera

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Camera module | 66 53 9 240 351 | CMOS module |
| Trunk lid camera mount | 66 53 9 252 907 | Z4-specific bracket |
| LVDS video cable | 61 11 9 345 730 | Camera to CIC |

### Coding — CIC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear camera | CIC | RUECKFAHRKAMERA | aktiv |
| Camera guidelines | CIC | KAMERA_HILFSLINIEN | aktiv |
| Camera in reverse | CIC | KAMERA_REVERSE | aktiv |

---

## LED Headlights

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Bi-xenon headlight (driver) | 63 12 7 197 839 | E89 xenon option |
| Bi-xenon headlight (pass) | 63 12 7 197 840 | |

> E89 did not receive OEM full-LED headlights. Upgrade is typically xenon from halogen, or aftermarket LED assemblies.

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Headlight type | FRM | SCHEINWERFER_TYP | xenon |
| Enable LED angel eyes | FRM | LED_AE | aktiv |
| Headlight leveling | FRM | LWR_TYP | xenon |

---

## Comfort Access

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Comfort access ECU | 61 35 9 187 079 | |
| CA door handle (driver, LHD) | 51 21 7 191 915 | Z4-specific |
| CA door handle (pass, LHD) | 51 21 7 191 916 | |
| Interior antenna set | 65 75 9 119 968 | Fewer antennas (2-seat) |
| Trunk antenna | 65 75 9 145 752 | |

### Coding — CAS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable comfort access | CAS | KOMFORTZUGANG | aktiv |
| Keyless trunk | CAS | HECKKLAPPE_KOMFORT | aktiv |
| Keyless start | CAS | KEYLESS_START | aktiv |

---

## Harman Kardon Audio

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| HK amplifier | 65 12 9 229 764 | |
| HK midrange speaker (each door) | 65 13 9 146 187 | |
| HK tweeter (each door) | 65 13 9 143 181 | |
| HK subwoofer | 65 13 9 143 212 | Behind seat |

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

---

## Convertible Top Wind Deflector (Electric)

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Electric wind deflector | 54 34 7 200 808 | SA 414 |
| Wind deflector motor | 54 34 7 200 809 | |
| Switch | 61 31 9 225 851 | Center console |

> Some E89 came with manual wind deflector. Electric retrofit adds one-touch operation.

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable electric deflector | FRM | WINDSCHOTT_ELEKTRISCH | aktiv |
| Deflector button | FRM | WINDSCHOTT_TASTER | aktiv |
