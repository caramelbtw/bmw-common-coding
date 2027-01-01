# E70 Retrofit Coding Plans

Platform: E70  
Tools: NCS Expert, E-Sys, WinKFP

> Physical hardware install required first. Always back up original coding before changes.

---

## Heated Seats

**Parts needed:** Heated seat elements, wiring, button, IHKA unit (if not equipped)

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Enable rear heated seats | IHKA | SITZHEIZUNG_FOND | aktiv |
| Heating stages | IHKA | SITZHEIZUNG_STUFEN | 3_stufen |

---

## Heated Steering Wheel

**Parts needed:** Heated steering wheel, wiring, button

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |

---

## Sport / M Steering Wheel with Paddles

**Parts needed:** M Sport steering wheel, airbag, paddle shifters

### Coding — SZL
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddle shifters | SZL | SCHALTWIPPEN | aktiv |
| Enable multifunction | SZL | MFL | aktiv |

### Coding — EGS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddle input | EGS | SCHALTWIPPEN_VERBAUT | aktiv |

---

## Folding Mirrors

**Parts needed:** Power folding mirror assemblies, wiring, button

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | FRM | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | FRM | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | FRM | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |

---

## Rear View Camera

**Parts needed:** Camera module, trunk handle camera, wiring to CIC

### Coding — CIC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear camera | CIC | RUECKFAHRKAMERA | aktiv |
| Camera guidelines | CIC | KAMERA_HILFSLINIEN | aktiv |
| Camera in reverse | CIC | KAMERA_REVERSE | aktiv |

---

## LED Headlights (Xenon to Adaptive LED)

**Parts needed:** LED headlight assemblies, wiring adapter, LED driver modules

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Headlight type | FRM | SCHEINWERFER_TYP | led |
| Enable LED DRL | FRM | LED_DRL | aktiv |
| Headlight leveling | FRM | LWR_TYP | led |

---

## Comfort Access

**Parts needed:** CA door handles, trunk antenna, interior antennas, CA ECU

### Coding — CAS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable comfort access | CAS | KOMFORTZUGANG | aktiv |
| Keyless trunk | CAS | HECKKLAPPE_KOMFORT | aktiv |
| Keyless start | CAS | KEYLESS_START | aktiv |

---

## Power Tailgate Retrofit

**Parts needed:** Power tailgate struts, ECU, button, wiring

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable electric tailgate | FRM | HECKKLAPPE_ELEKTRISCH | aktiv |
| Enable tailgate button | FRM | HECKKLAPPE_TASTER | aktiv |
| Tailgate speed | FRM | HECKKLAPPE_GESCHW | standard |
| Key fob tailgate open | CAS | HECKKLAPPE_FB | aktiv |

---

## Ambient Lighting

**Parts needed:** LED strips, ambient module, wiring

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable ambient lighting | FRM | AMBIENTES_LICHT | aktiv |
| Ambient brightness | FRM | AMBIENTES_LICHT_HELLIGKEIT | aktiv |

---

## Head-Up Display (HUD)

**Parts needed:** HUD projector unit, wiring, HUD-compatible windshield

### Coding — HUD
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable HUD | HUD | HUD_VERBAUT | aktiv |
| HUD brightness | HUD | HUD_HELLIGKEIT | auto |
| Speed display | HUD | GESCHWINDIGKEIT | aktiv |
| Navigation arrows | HUD | NAVI_PFEILE | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 610 | Head-Up Display |

---

## Harman Kardon Audio Upgrade

**Parts needed:** HK amplifier, HK speakers, wiring harness, HK subwoofer

### Coding — CIC / NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | CIC | VERSTAERKER_TYP | harman_kardon |
| Speaker count | CIC | LAUTSPRECHER_ANZAHL | hk_config |
| Enable surround sound | CIC | SURROUND | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 677 | HiFi loudspeaker system Harman Kardon |
