# G11 Retrofit Coding Plans

Platform: G11/G12 (7 Series)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes.

---

## Heated Seats (Front & Rear)

**Parts needed:** Heated seat mats, wiring, buttons, IHKA module

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Enable rear heated seats | IHKA | SITZHEIZUNG_FOND | aktiv |
| Rear ventilated seats | IHKA | SITZBELUEFTUNG_FOND | aktiv |
| Heating stages | IHKA | SITZHEIZUNG_STUFEN | 3_stufen |

---

## Heated Steering Wheel

**Parts needed:** Heated wheel, slip ring, wiring, button

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |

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

## Bowers & Wilkins Audio

**Parts needed:** B&W amplifier, diamond tweeters, speakers, subwoofer, wiring

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | HU_MGU | VERSTAERKER_TYP | bowers_wilkins |
| Speaker config | HU_MGU | LAUTSPRECHER_ANZAHL | bw_config |
| Surround sound | HU_MGU | SURROUND | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6F1 | Bowers & Wilkins Diamond surround |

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

## Gesture Control

**Parts needed:** Gesture sensor module, wiring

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
| Sky Lounge LED roof | BDC | SKY_LOUNGE | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 4UR | Interior light package |
| Add 4FP | Sky Lounge panoramic roof LED |

---

## Rear Seat Entertainment

**Parts needed:** Rear screens, mounting brackets, wiring, HDMI module

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear entertainment | HU_MGU | RSE | aktiv |
| HDMI input | HU_MGU | HDMI_FOND | aktiv |
| Rear touch screens | HU_MGU | RSE_TOUCH | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6FG | Rear seat entertainment |
