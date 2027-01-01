# F90 Retrofit Coding Plans

Platform: F90/F91/F92/F93 (M5/M8)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. F90 uses BDC and MGU like G-series.

---

## Heated Seats

**Parts needed:** Heated seat mats, wiring, buttons (if not equipped)

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Enable rear heated seats | IHKA | SITZHEIZUNG_FOND | aktiv |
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
| Side view cameras | TRSVC | SEITENKAMERAS | aktiv |
| 3D view | TRSVC | 3D_VIEW | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 5DM | Surround View |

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
