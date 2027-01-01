# G05 Retrofit Coding Plans

Platform: G05/G06 (X5/X6)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes.

---

## Heated Seats

**Parts needed:** Heated seat mats, wiring, buttons, IHKA module

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Enable rear heated seats | IHKA | SITZHEIZUNG_FOND | aktiv |
| Heating stages | IHKA | SITZHEIZUNG_STUFEN | 3_stufen |

---

## Heated Steering Wheel

**Parts needed:** Heated wheel, slip ring, wiring, button

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |

---

## M Sport Steering Wheel with Paddles

**Parts needed:** M Sport wheel, airbag, paddles, wiring

### Coding — SZL
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddles | SZL | SCHALTWIPPEN | aktiv |

### Coding — EGS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddle input | EGS | SCHALTWIPPEN_VERBAUT | aktiv |

---

## Folding Mirrors

**Parts needed:** Power folding mirror assemblies, wiring

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | BDC | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | BDC | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | BDC | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |

---

## Surround View (360 Camera)

**Parts needed:** 4 cameras, wiring harness, TRSVC module

### Coding — TRSVC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable surround view | TRSVC | SURROUND_VIEW | aktiv |
| Top-down view | TRSVC | TOPVIEW | aktiv |
| Side view cameras | TRSVC | SEITENKAMERAS | aktiv |
| 3D view | TRSVC | 3D_VIEW | aktiv |
| Remote 3D view | TRSVC | REMOTE_3D | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 5DM | Surround View |

---

## Head-Up Display

**Parts needed:** HUD projector, wiring, HUD-compatible windshield

### Coding — HUD
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable HUD | HUD | HUD_VERBAUT | aktiv |
| Speed display | HUD | GESCHWINDIGKEIT | aktiv |
| Navigation arrows | HUD | NAVI_PFEILE | aktiv |
| Speed limit | HUD | SPEED_LIMIT | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 610 | Head-Up Display |

---

## Comfort Access

**Parts needed:** CA handles, antennas, comfort access module

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable comfort access | BDC | KOMFORTZUGANG | aktiv |
| Keyless tailgate | BDC | HECKKLAPPE_KOMFORT | aktiv |
| Keyless start | BDC | KEYLESS_START | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 322 | Comfort access |

---

## Harman Kardon / Bowers & Wilkins Audio

**Parts needed:** Amplifier, speakers, subwoofer, wiring

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | HU_MGU | VERSTAERKER_TYP | bowers_wilkins or harman_kardon |
| Speaker config | HU_MGU | LAUTSPRECHER_ANZAHL | premium_config |
| Surround sound | HU_MGU | SURROUND | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 688 | Harman Kardon surround |
| Add 6F1 | Bowers & Wilkins Diamond (if applicable) |

---

## Soft Close Doors

**Parts needed:** Soft close actuators (all doors), wiring

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable soft close | BDC | SOFT_CLOSE | aktiv |
| Front doors | BDC | SOFT_CLOSE_VORNE | aktiv |
| Rear doors | BDC | SOFT_CLOSE_HINTEN | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 323 | Soft close automatic doors |

---

## Wireless Charging

**Parts needed:** Wireless charging pad, NFC antenna, wiring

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

## Ambient Lighting (Extended)

**Parts needed:** Additional LED strips, ambient light module

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable ambient lighting | BDC | AMBIENTES_LICHT | aktiv |
| Multi-color mode | BDC | AMBIENTE_FARBE | mehrfarbig |
| Extended zones | BDC | AMBIENTE_ERWEITERT | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 4UR | Interior light package |

---

## Electric Tailgate (Hands-Free)

**Parts needed:** Foot kick sensor, wiring

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable hands-free tailgate | BDC | HECKKLAPPE_KOMFORT | aktiv |
| Foot kick sensor | BDC | FUSSSENSOR_HECK | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 316 | Automatic tailgate operation |

---

## Gesture Control

**Parts needed:** Gesture sensor module (roof-mounted), wiring

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable gesture control | HU_MGU | GESTURE_CONTROL | aktiv |
| Volume gesture | HU_MGU | GESTURE_VOLUME | aktiv |
| Accept/reject call | HU_MGU | GESTURE_TELEFON | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6U8 | Gesture control |
