# F32 Retrofit Coding Plans

Platform: F32/F33/F36  
Tools: E-Sys, BimmerCode

> Physical hardware install required first. Always back up CAFD files before changes. Shares most coding with F30.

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

## M Sport Steering Wheel with Paddles

**Parts needed:** M Sport wheel, airbag, paddles, wiring

### Coding — SZL
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddles | SZL | SCHALTWIPPEN | aktiv |
| Multifunction | SZL | MFL | aktiv |

### Coding — EGS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddle input | EGS | SCHALTWIPPEN_VERBAUT | aktiv |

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

**Parts needed:** LED headlight assemblies, wiring adapter, LED driver modules

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Headlight type | FRM | SCHEINWERFER_TYP | led |
| LED DRL | FRM | LED_DRL | aktiv |
| Adaptive function | FRM | AHL | aktiv |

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

## Apple CarPlay (NBT Evo Retrofit)

**Parts needed:** NBT Evo head unit (replaces NBT), USB hub, wiring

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

## Ambient Lighting

**Parts needed:** LED strips, ambient light module, wiring

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable ambient lighting | FRM | AMBIENTES_LICHT | aktiv |
| Color selection | FRM | AMBIENTE_FARBE | mehrfarbig |
| Brightness adjust | FRM | AMBIENTE_HELLIGKEIT | einstellbar |

### VO Changes
| Step | Description |
|------|-------------|
| Add 4UR | Interior light package |

---

## Harman Kardon Audio

**Parts needed:** HK amplifier, speakers, subwoofer, wiring

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | HU_NBT | VERSTAERKER_TYP | harman_kardon |
| Speaker config | HU_NBT | LAUTSPRECHER_ANZAHL | hk_config |
| Surround sound | HU_NBT | SURROUND | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 688 | Harman Kardon surround |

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
