# F48 Retrofit Coding Plans

Platform: F48/F39 (X1/X2, UKL)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. UKL platform uses FRM.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Pre-LCI = 2015–2019, LCI = 2019–2022.

---

## Heated Seats

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Seat heating pad (driver, backrest) | 64 11 7 237 907 | 64 11 7 237 907 | |
| Seat heating pad (driver, cushion) | 64 11 7 237 909 | 64 11 7 237 909 | |
| Seat heating pad (pass, backrest) | 64 11 7 237 908 | 64 11 7 237 908 | |
| Seat heating pad (pass, cushion) | 64 11 7 237 910 | 64 11 7 237 910 | |
| Seat heating button | 61 31 9 350 851 | 61 31 9 459 893 | LCI revised |

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Heating stages | IHKA | SITZHEIZUNG_STUFEN | 3_stufen |

### VO Changes
| Step | Description |
|------|-------------|
| Add 494 | Seat heating, driver and passenger |

---

## Heated Steering Wheel

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Heated steering wheel | 32 30 6 854 753 | 32 30 6 854 753 | |
| Heated M Sport wheel | 32 30 7 848 339 | 32 30 7 848 339 | |
| Slip ring | 61 31 9 253 269 | 61 31 9 253 269 | |
| Heating button | 61 31 9 350 852 | 61 31 9 459 894 | |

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
| Power fold mirror (driver, LHD) | 51 16 7 378 923 | 51 16 7 459 821 | LCI restyled |
| Power fold mirror (pass, LHD) | 51 16 7 378 924 | 51 16 7 459 822 | |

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
| Camera module | 66 53 9 384 802 | 66 53 9 495 718 | LCI updated |
| Tailgate handle with camera | 51 13 7 370 870 | 51 13 7 459 825 | |
| LVDS cable | 61 11 9 345 730 | 61 11 9 345 730 | |

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear camera | HU_NBT | RUECKFAHRKAMERA | aktiv |
| Dynamic guidelines | HU_NBT | KAMERA_HILFSLINIEN | dynamisch |

### VO Changes
| Step | Description |
|------|-------------|
| Add 3AG | Rear view camera |

---

## LED Headlights

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| LED headlight (driver) | 63 11 7 422 557 | 63 11 7 459 827 | LCI new design |
| LED headlight (pass) | 63 11 7 422 558 | 63 11 7 459 828 | |
| LED driver module | 63 11 7 427 613 | 63 11 7 459 829 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Headlight type | FRM | SCHEINWERFER_TYP | led |
| LED DRL | FRM | LED_DRL | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 552 | Adaptive LED headlights |

---

## Comfort Access

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Comfort access module | 61 35 9 287 098 | 61 35 9 287 098 | |
| CA door handle (front L) | 51 21 7 378 925 | 51 21 7 459 833 | |
| CA door handle (front R) | 51 21 7 378 926 | 51 21 7 459 834 | |
| CA door handle (rear L) | 51 22 7 378 927 | 51 22 7 459 835 | |
| CA door handle (rear R) | 51 22 7 378 928 | 51 22 7 459 836 | |
| Interior antenna set | 65 75 9 266 527 | 65 75 9 266 527 | |

### Coding — CAS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable comfort access | CAS | KOMFORTZUGANG | aktiv |
| Keyless trunk | CAS | HECKKLAPPE_KOMFORT | aktiv |
| Keyless start | CAS | KEYLESS_START | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 322 | Comfort access |

---

## Apple CarPlay

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| NBT Evo head unit | 65 12 9 383 520 | Most F48 have NBT Evo |
| USB hub | 84 10 9 353 083 | |

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable CarPlay | HU_NBT | APPLE_CARPLAY | aktiv |
| Wireless CarPlay | HU_NBT | CARPLAY_WIRELESS | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6CP | Apple CarPlay preparation |

---

## Electric Tailgate (Hands-Free)

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Foot kick sensor | 51 24 7 378 935 | F48-specific |
| Sensor wiring | 61 12 9 378 936 | |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable hands-free tailgate | FRM | HECKKLAPPE_KOMFORT | aktiv |
| Foot kick sensor | FRM | FUSSSENSOR_HECK | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 316 | Automatic tailgate operation |

---

## Wireless Charging

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Wireless charging pad | 84 10 2 449 887 | Center console tray |
| NFC antenna | 65 20 2 449 888 | For key pairing |

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable wireless charging | HU_NBT | WIRELESS_CHARGING | aktiv |
| NFC key pairing | HU_NBT | NFC | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6NR | Wireless charging |
