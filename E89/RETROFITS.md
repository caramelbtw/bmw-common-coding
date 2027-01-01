# E89 Retrofit Coding Plans

Platform: E89  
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

## Sport / M Steering Wheel with Paddles

**Parts needed:** M Sport steering wheel, airbag, paddles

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

---

## Rear View Camera

**Parts needed:** Camera, trunk lid wiring, video cable to CIC/NBT

### Coding — CIC / NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear camera | CIC | RUECKFAHRKAMERA | aktiv |
| Camera guidelines | CIC | KAMERA_HILFSLINIEN | aktiv |
| Camera in reverse | CIC | KAMERA_REVERSE | aktiv |

---

## Wind Deflector Coding (Aftermarket)

**Parts needed:** Aftermarket or OEM wind deflector with sensor

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Wind deflector installed | FRM | WINDSCHOTT | aktiv |
| Auto convertible top close | FRM | VERDECK_AUTO_CLOSE | aktiv |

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

## Harman Kardon Audio

**Parts needed:** HK amp, speakers, subwoofer, wiring

### Coding — CIC / NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Amplifier type | CIC | VERSTAERKER_TYP | harman_kardon |
| Speaker config | CIC | LAUTSPRECHER_ANZAHL | hk_config |
| Surround sound | CIC | SURROUND | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 677 | HiFi Harman Kardon |
