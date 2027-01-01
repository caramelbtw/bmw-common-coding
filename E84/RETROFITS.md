# E84 Retrofit Coding Plans

Platform: E84  
Tools: NCS Expert, E-Sys

> Physical hardware install required first. Always back up original coding before changes.

---

## Heated Seats

**Parts needed:** Heated seat elements, wiring, button, IHKA unit

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Heating stages | IHKA | SITZHEIZUNG_STUFEN | 3_stufen |

---

## Heated Steering Wheel

**Parts needed:** Heated steering wheel, wiring, button

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |

---

## Sport Steering Wheel with Paddles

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

**Parts needed:** Power folding mirror assemblies, wiring

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | FRM | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | FRM | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | FRM | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |

---

## Rear View Camera

**Parts needed:** Camera module, wiring to CIC/NBT

### Coding — CIC / NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear camera | CIC | RUECKFAHRKAMERA | aktiv |
| Camera guidelines | CIC | KAMERA_HILFSLINIEN | aktiv |
| Camera in reverse | CIC | KAMERA_REVERSE | aktiv |

---

## Comfort Access

**Parts needed:** CA door handles, antennas, CA ECU

### Coding — CAS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable comfort access | CAS | KOMFORTZUGANG | aktiv |
| Keyless trunk | CAS | HECKKLAPPE_KOMFORT | aktiv |
| Keyless start | CAS | KEYLESS_START | aktiv |

---

## Ambient Lighting

**Parts needed:** LED strips, ambient module, wiring

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable ambient lighting | FRM | AMBIENTES_LICHT | aktiv |
| Ambient brightness | FRM | AMBIENTES_LICHT_HELLIGKEIT | aktiv |

---

## Park Distance Control (PDC)

**Parts needed:** PDC sensors, module, wiring, bumper grommets

### Coding — PDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable front PDC | PDC | PDC_VORNE | aktiv |
| Enable rear PDC | PDC | PDC_HINTEN | aktiv |
| Sensor count | PDC | SENSOREN_HINTEN | 4 |

---

## NBT Head Unit Upgrade (CIC to NBT)

**Parts needed:** NBT head unit, touch controller, USB hub, wiring

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable navigation | HU_NBT | NAVIGATION | aktiv |
| Enable touchscreen | HU_NBT | TOUCH | aktiv |
| Enable USB | HU_NBT | USB_HUB | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6NS | NBT navigation |
| Remove 609 | CIC navigation |
