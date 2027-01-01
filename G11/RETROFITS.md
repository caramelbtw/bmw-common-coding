# G11 Retrofit Coding Plans

Platform: G11/G12 (7 Series)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. G-series uses BDC module.
>
> **Part numbers listed are BMW OEM.** Always verify against your VIN using ETK/RealOEM. Pre-LCI = 2015–2019, LCI = 2019–2022.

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
| Remote 3D view | HU_MGU | REMOTE_VIEW | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 5DL | Surround view |

---

## Head-Up Display

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| HUD projector unit | 62 30 9 358 967 | 62 30 9 503 591 | LCI upgraded |
| HUD windshield (G11 LHD) | 51 31 7 400 439 | 51 31 7 503 595 | |
| HUD windshield (G12 LWB LHD) | 51 31 7 400 441 | 51 31 7 503 597 | Long wheelbase |

### Coding — HUD
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable HUD | HUD | HUD_VERBAUT | aktiv |
| Speed display | HUD | GESCHWINDIGKEIT | aktiv |
| Navigation AR | HUD | NAVI_AR | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 610 | Head-Up Display |

---

## Soft Close Doors

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Soft close unit (front L) | 51 21 7 400 445 | 51 21 7 503 601 | |
| Soft close unit (front R) | 51 21 7 400 446 | 51 21 7 503 602 | |
| Soft close unit (rear L) | 51 22 7 400 447 | 51 22 7 503 603 | |
| Soft close unit (rear R) | 51 22 7 400 448 | 51 22 7 503 604 | |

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

## Bowers & Wilkins Audio

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| B&W amplifier | 65 12 9 400 451 | 65 12 9 503 607 | |
| B&W diamond tweeter (each) | 65 13 9 400 453 | 65 13 9 503 609 | |
| B&W midrange (each) | 65 13 9 400 454 | 65 13 9 503 610 | |
| B&W subwoofer | 65 13 9 400 455 | 65 13 9 503 611 | |
| B&W center speaker | 65 13 9 400 456 | 65 13 9 503 612 | |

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

## Ambient Lighting (Extended)

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Ambient light strips (door set) | 63 31 9 400 461 – 464 | 63 31 9 503 617 – 620 | |
| Ambient light dash strip | 63 31 9 400 465 | 63 31 9 503 621 | |
| Ambient rear door strips (G12 LWB) | 63 31 9 400 467 – 468 | 63 31 9 503 623 – 624 | |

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

## Gesture Control

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Gesture control sensor | 65 50 9 400 471 | 65 50 9 503 627 | |
| IR sensor module | 65 50 9 400 472 | 65 50 9 503 628 | |

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable gesture control | HU_MGU | GESTIK_STEUERUNG | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6U8 | Gesture control |

---

## Wireless Charging

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| Wireless charging pad | 84 10 9 400 475 | 84 10 9 503 631 | |
| NFC antenna | 65 20 9 400 476 | 65 20 9 503 632 | |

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

## Comfort Access

**Parts needed:**

| Part | Pre-LCI | LCI | Notes |
|------|---------|-----|-------|
| CA door handle (front L) | 51 21 7 400 481 | 51 21 7 503 637 | |
| CA door handle (front R) | 51 21 7 400 482 | 51 21 7 503 638 | |
| CA door handle (rear L) | 51 22 7 400 483 | 51 22 7 503 639 | |
| CA door handle (rear R) | 51 22 7 400 484 | 51 22 7 503 640 | |

> G-series comfort access integrated in BDC — no separate CA ECU.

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
