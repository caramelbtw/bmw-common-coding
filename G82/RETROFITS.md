# G82 Retrofit Coding Plans

Platform: G82/G83 (M4 Coupe/Convertible)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. M-specific retrofits included.

---

## Heated Seats

**Parts needed:** Heated seat mats, wiring, buttons, IHKA module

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

**Parts needed:** Heated M wheel, slip ring, wiring, button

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

**Parts needed:** Power folding mirror assemblies, wiring

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | BDC | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | BDC | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | BDC | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |

---

## Rear View Camera

**Parts needed:** Camera module, trunk handle camera, wiring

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

## Surround View (360 Camera)

**Parts needed:** 4 cameras, wiring harness, TRSVC module

### Coding — TRSVC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable surround view | TRSVC | SURROUND_VIEW | aktiv |
| Top-down view | TRSVC | TOPVIEW | aktiv |
| 3D view | TRSVC | 3D_VIEW | aktiv |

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
| M-specific display | HUD | M_DISPLAY | aktiv |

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
| Keyless trunk | BDC | HECKKLAPPE_KOMFORT | aktiv |
| Keyless start | BDC | KEYLESS_START | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 322 | Comfort access |

---

## Harman Kardon Audio

**Parts needed:** HK amplifier, speakers, subwoofer, wiring

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | HU_MGU | VERSTAERKER_TYP | harman_kardon |
| Speaker config | HU_MGU | LAUTSPRECHER_ANZAHL | hk_config |
| Surround sound | HU_MGU | SURROUND | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 688 | Harman Kardon surround |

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

## Carbon Bucket Seats (CSL Retrofit)

**Parts needed:** M4 CSL carbon bucket seats, wiring adapter, seat rail

> Note: Weight sensor recalibration required for airbag system.

### Coding — ACSM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Seat type driver | ACSM | SITZ_TYP_FAHRER | carbon_schalensitz |
| Seat type passenger | ACSM | SITZ_TYP_BEIFAHRER | carbon_schalensitz |
| Weight sensor recal | ACSM | SITZBELEGUNG_KALIBRIERUNG | neu_kalibriert |

---

## M Performance Exhaust (Titanium)

**Parts needed:** M Performance titanium exhaust, wiring for valve control

### Coding — DME
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Exhaust type | DME | ABGASANLAGE_TYP | m_performance |
| Valve control | DME | EXHAUST_FLAP_CTRL | sport_plus |
| Cold start mode | DME | KALTSTART_MODUS | sport |
