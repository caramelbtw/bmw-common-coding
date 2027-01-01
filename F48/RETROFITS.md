# F48 Retrofit Coding Plans

Platform: F48/F39 (UKL)  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. UKL platform uses FRM.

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

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | FRM | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | FRM | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | FRM | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |

---

## Rear View Camera

**Parts needed:** Camera module, trunk handle camera, LVDS cable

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

**Parts needed:** LED headlight assemblies, wiring adapter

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

**Parts needed:** CA handles, antennas, CA module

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

**Parts needed:** NBT Evo head unit (if not equipped), USB hub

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

**Parts needed:** Foot kick sensor, wiring, tailgate ECU update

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

**Parts needed:** Wireless charging pad, NFC antenna, wiring

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable wireless charging | HU_NBT | WIRELESS_CHARGING | aktiv |
| NFC key pairing | HU_NBT | NFC | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6NR | Wireless charging |
