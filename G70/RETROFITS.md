# G70 Retrofit Coding Plans

Platform: G70 (5 Series 2024+)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. Uses BDC2 module and iDrive 8.5.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Production from 2023. Includes i5 eDrive variants.

---

## Heated Seats

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Seat heating pad (driver, backrest) | 64 11 9 503 701 | G70-generation element |
| Seat heating pad (driver, cushion) | 64 11 9 503 703 | |
| Seat heating pad (pass, backrest) | 64 11 9 503 702 | |
| Seat heating pad (pass, cushion) | 64 11 9 503 704 | |
| Rear seat heating pad (each) | 64 11 9 503 705 | |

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
| Heated M Sport wheel | 32 30 7 915 625 | G70 new design |
| Heated wheel (non-M) | 32 30 7 915 623 | |
| Slip ring | 61 31 9 503 711 | |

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

| Part | All Production | Notes |
|------|---------------|-------|
| TRSVC module | 66 51 9 503 715 | |
| Front camera | 66 53 9 503 717 | |
| Rear camera | 66 53 9 503 718 | |
| Side camera (L) | 66 53 9 503 719 | |
| Side camera (R) | 66 53 9 503 720 | |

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

## Head-Up Display (AR)

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| AR HUD projector unit | 62 30 9 503 725 | Augmented reality HUD |
| HUD windshield (LHD) | 51 31 7 503 727 | |

### Coding — HUD
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable HUD | HUD | HUD_VERBAUT | aktiv |
| AR navigation | HUD | NAVI_AR | aktiv |
| Speed display | HUD | GESCHWINDIGKEIT | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 610 | Head-Up Display |

---

## Comfort Access

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| CA door handle (front L) | 51 21 7 503 731 | G70-specific flush handles |
| CA door handle (front R) | 51 21 7 503 732 | |
| CA door handle (rear L) | 51 22 7 503 733 | |
| CA door handle (rear R) | 51 22 7 503 734 | |

> G70 uses flush door handles. Comfort access integrated in BDC2.

### Coding — BDC2
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable comfort access | BDC2 | KOMFORTZUGANG | aktiv |
| Keyless trunk | BDC2 | HECKKLAPPE_KOMFORT | aktiv |
| Keyless start | BDC2 | KEYLESS_START | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 322 | Comfort access |

---

## Soft Close Doors

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Soft close unit (front L) | 51 21 7 503 737 | |
| Soft close unit (front R) | 51 21 7 503 738 | |
| Soft close unit (rear L) | 51 22 7 503 739 | |
| Soft close unit (rear R) | 51 22 7 503 740 | |

### Coding — BDC2
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable soft close front | BDC2 | TUER_SOFT_CLOSE_VORN | aktiv |
| Enable soft close rear | BDC2 | TUER_SOFT_CLOSE_HINTEN | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 323 | Soft close automatic doors |

---

## Bowers & Wilkins Audio

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| B&W amplifier | 65 12 9 503 743 | |
| B&W diamond tweeter (each) | 65 13 9 503 745 | |
| B&W midrange (each) | 65 13 9 503 746 | |
| B&W subwoofer | 65 13 9 503 747 | |
| B&W center speaker | 65 13 9 503 748 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | HU_MGU | VERSTAERKER_TYP | bowers_wilkins |
| 3D surround | HU_MGU | SURROUND_3D | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 688 | Bowers & Wilkins Diamond surround |

---

## Ambient Lighting (Interaction Bar)

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Ambient light strips (door set) | 63 31 9 503 751 – 754 | |
| Interaction bar LED strip | 63 31 9 503 755 | G70 new feature |
| Ambient dash strip | 63 31 9 503 756 | |

### Coding — BDC2
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable ambient lighting | BDC2 | AMBIENTES_LICHT | aktiv |
| Color selection | BDC2 | AMBIENTE_FARBE | mehrfarbig |
| Interaction bar | BDC2 | INTERACTION_BAR | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 4UR | Interior light package |

---

## Wireless Charging

**Parts needed:**

| Part | All Production | Notes |
|------|---------------|-------|
| Wireless charging pad | 84 10 9 503 761 | |
| NFC antenna | 65 20 9 503 762 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable wireless charging | HU_MGU | WIRELESS_CHARGING | aktiv |
| NFC key pairing | HU_MGU | NFC | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6NR | Wireless charging |
