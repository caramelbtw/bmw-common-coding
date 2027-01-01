# G70 Retrofit Coding Plans

Platform: G70 (5 Series 2024+)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. G70 runs BMW OS 8.5 with interaction bar.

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

### VO Changes
| Step | Description |
|------|-------------|
| Add 494 | Seat heating, driver and passenger |

---

## Heated Steering Wheel

**Parts needed:** Heated wheel, slip ring, wiring, button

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

## Surround View (360 Camera)

**Parts needed:** 4 cameras, wiring harness, TRSVC module

### Coding — TRSVC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable surround view | TRSVC | SURROUND_VIEW | aktiv |
| Top-down view | TRSVC | TOPVIEW | aktiv |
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
| AR navigation | HUD | AR_NAVI | aktiv |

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
| Digital key (UWB) | BDC | DIGITAL_KEY_PLUS | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 322 | Comfort access |

---

## Bowers & Wilkins Audio

**Parts needed:** B&W amplifier, diamond tweeters, speakers, subwoofer, wiring

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | HU_MGU | VERSTAERKER_TYP | bowers_wilkins |
| Speaker config | HU_MGU | LAUTSPRECHER_ANZAHL | bw_config |
| Surround sound | HU_MGU | SURROUND | aktiv |
| 4D surround | HU_MGU | SURROUND_4D | aktiv |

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

## Ambient Lighting (Extended with Interaction Bar)

**Parts needed:** Additional LED strips, interaction bar module

### Coding — BDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable ambient lighting | BDC | AMBIENTES_LICHT | aktiv |
| Multi-color mode | BDC | AMBIENTE_FARBE | mehrfarbig |
| Extended zones | BDC | AMBIENTE_ERWEITERT | aktiv |
| Interaction bar lighting | BDC | INTERACTION_BAR_LICHT | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 4UR | Interior light package |

---

## Rear Seat Entertainment

**Parts needed:** Rear screen (31.3" Theatre Screen), wiring, HDMI module

### Coding — HU_MGU
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear entertainment | HU_MGU | RSE | aktiv |
| Theatre screen | HU_MGU | THEATRE_SCREEN | aktiv |
| Streaming apps | HU_MGU | RSE_STREAMING | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6FG | Rear seat entertainment |
