# F30 Retrofit Coding Plans

Platform: F30/F31/F34  
Tools: E-Sys (with Launcher Pro), BimmerCode

> Physical hardware install required first. Always back up CAFD files before making changes.

---

## Heated Seats

**Parts needed:** Heated seat mats, wiring harness, seat heating buttons, IHKA module (if base climate)

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Heating stages | IHKA | SITZHEIZUNG_STUFEN | 3_stufen |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Seat heat button backlight L | FRM | SITZHEIZUNG_TASTER_L | aktiv |
| Seat heat button backlight R | FRM | SITZHEIZUNG_TASTER_R | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 494 | Seat heating, driver and passenger |

---

## Heated Steering Wheel

**Parts needed:** Heated steering wheel, slip ring, button, wiring

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |
| Auto heat with seat heating | IHKA | LENKRAD_MIT_SITZ | aktiv |

### Coding — SZL
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Heated wheel button | SZL | LENKRADHEIZUNG_TASTER | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 248 | Steering wheel heating |

---

## M Sport Steering Wheel with Paddles

**Parts needed:** M Sport wheel (32302230190 or similar), airbag, paddle shifters, wiring

### Coding — SZL
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddle shifters | SZL | SCHALTWIPPEN | aktiv |
| Paddle type | SZL | SCHALTWIPPEN_TYP | m_sport |
| Multifunction buttons | SZL | MFL | aktiv |
| M button on wheel | SZL | M_TASTE | aktiv |

### Coding — EGS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddle input | EGS | SCHALTWIPPEN_VERBAUT | aktiv |
| Sport display with paddles | EGS | SPORT_ANZEIGE | aktiv |

### Coding — DME (for M button sport mode)
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| M button to sport mode | DME | M_TASTE_SPORT | aktiv |

---

## Folding Mirrors

**Parts needed:** Power folding mirror assemblies (LHD: 51167345651/652), wiring, fold button

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | FRM | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | FRM | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | FRM | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |
| Mirror fold button | FRM | SPIEGEL_EINKLAPPEN_TASTER | aktiv |
| Auto fold at speed (optional) | FRM | SPIEGEL_EINKLAPPEN_GESCHW | nicht_aktiv |

---

## Rear View Camera

**Parts needed:** Camera (66539240352), trunk handle with camera, LVDS cable, wiring

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear camera | HU_NBT | RUECKFAHRKAMERA | aktiv |
| Camera type | HU_NBT | KAMERA_TYP | standard |
| Camera guidelines (dynamic) | HU_NBT | KAMERA_HILFSLINIEN | dynamisch |
| Top-down view (if surround) | HU_NBT | TOPVIEW | nicht_aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 3AG | Rear view camera |

---

## LED Headlights

**Parts needed:** Full LED or Adaptive LED headlight assemblies, wiring adapter, LED modules

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Headlight type | FRM | SCHEINWERFER_TYP | led |
| LED DRL type | FRM | LED_DRL | aktiv |
| Headlight leveling type | FRM | LWR_TYP | led |
| Enable adaptive function | FRM | AHL | aktiv |
| Disable xenon checks | FRM | XENON_CHECK | nicht_aktiv |

### Coding — FRM — LCI LED tail lights
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Tail light type | FRM | HECKLEUCHTE_TYP | lci_led |

### VO Changes
| Step | Description |
|------|-------------|
| Add 552 | Adaptive LED headlights |

---

## Comfort Access

**Parts needed:** CA handles (all 4), interior antennas, trunk antenna, CA module

### Coding — CAS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable comfort access | CAS | KOMFORTZUGANG | aktiv |
| Keyless trunk | CAS | HECKKLAPPE_KOMFORT | aktiv |
| Keyless start | CAS | KEYLESS_START | aktiv |
| Antenna configuration | CAS | CA_ANTENNEN | as_installed |

### VO Changes
| Step | Description |
|------|-------------|
| Add 322 | Comfort access |

---

## Apple CarPlay Fullscreen

**Parts needed:** NBT Evo ID5+ head unit (if not equipped), USB hub

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable Apple CarPlay | HU_NBT | APPLE_CARPLAY | aktiv |
| Fullscreen mode | HU_NBT | CARPLAY_FULLSCREEN | aktiv |
| Enable WiFi (wireless CarPlay) | HU_NBT | WIFI | aktiv |
| Enable USB hub | HU_NBT | USB_HUB | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6CP | Apple CarPlay preparation |

---

## Ambient Lighting (Extended)

**Parts needed:** Extended ambient light strips (door panels, dashboard, center console), wiring, FRM update

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable ambient lighting | FRM | AMBIENTES_LICHT | aktiv |
| Ambient zones | FRM | AMBIENTES_LICHT_ZONEN | erweitert |
| Ambient brightness max | FRM | AMBIENTES_LICHT_HELLIGKEIT | max |
| Color selection (if multi-color) | FRM | AMBIENTES_LICHT_FARBE | multi |

---

## Head-Up Display

**Parts needed:** HUD projector, wiring, HUD-compatible windshield (65509240166)

### Coding — HUD
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable HUD | HUD | HUD_VERBAUT | aktiv |
| Speed display | HUD | GESCHWINDIGKEIT | aktiv |
| Navigation arrows | HUD | NAVI_PFEILE | aktiv |
| Speed limit display | HUD | SPEED_LIMIT | aktiv |
| HUD brightness | HUD | HUD_HELLIGKEIT | auto |

### VO Changes
| Step | Description |
|------|-------------|
| Add 610 | Head-Up Display |

---

## Harman Kardon Audio

**Parts needed:** HK amplifier (65129382294), HK speakers (all positions), subwoofer, wiring

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | HU_NBT | VERSTAERKER_TYP | harman_kardon |
| Speaker configuration | HU_NBT | LAUTSPRECHER_ANZAHL | hk_config |
| Surround sound | HU_NBT | SURROUND | aktiv |
| Equalizer profile | HU_NBT | EQ_PROFIL | hk |

### VO Changes
| Step | Description |
|------|-------------|
| Add 688 | Harman Kardon surround sound |

---

## Wireless Charging Pad

**Parts needed:** Wireless charging tray (84102406939), NFC antenna, wiring

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable wireless charging | HU_NBT | WIRELESS_CHARGING | aktiv |
| NFC for digital key | HU_NBT | NFC | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6NW | Wireless charging |

---

## M Sport Brakes

**Parts needed:** M Sport brake calipers, rotors, pads, brake lines, splash shields

### Coding — DSC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Brake size front | DSC | BREMSE_VORNE | m_sport |
| Brake size rear | DSC | BREMSE_HINTEN | m_sport |
| ABS calibration update | DSC | ABS_KALIBRIERUNG | m_sport |

> **Note:** M Sport brake retrofit may require DSC module recalibration via ISTA+.
