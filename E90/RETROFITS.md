# E90 Retrofit Coding Plans

Platform: E90/E91/E92/E93  
Tools: NCS Expert, E-Sys, WinKFP (for flashing)

> Each retrofit requires the physical hardware install first. These are the coding/programming steps to activate the new hardware. Always back up your original coding (NCD/CAFD) before making changes.

---

## Heated Seats

**Parts needed:** Heated seat elements, wiring harness, seat heating button, IHKA control unit (if not equipped)

### Coding — IHKA (Climate Control)
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable driver heated seat | IHKA | SITZHEIZUNG_FAHRER | aktiv |
| Enable passenger heated seat | IHKA | SITZHEIZUNG_BEIFAHRER | aktiv |
| Set heating stages | IHKA | SITZHEIZUNG_STUFEN | 3_stufen |

### Coding — FRM (Footwell Module)
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable seat heating button illumination | FRM | SITZHEIZUNG_TASTER_L | aktiv |
| Enable seat heating button illumination R | FRM | SITZHEIZUNG_TASTER_R | aktiv |

---

## Heated Steering Wheel

**Parts needed:** Heated steering wheel, wiring, button/switch

### Coding — IHKA
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable heated steering wheel | IHKA | LENKRADHEIZUNG | aktiv |

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable steering wheel heating button | FRM | LENKRADHEIZUNG_TASTER | aktiv |

---

## Sport / M Steering Wheel

**Parts needed:** M Sport steering wheel (with or without paddles), airbag, wiring adapter (if paddle shift)

### Coding — SZL (Steering Column Switch Center)
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddle shifters | SZL | SCHALTWIPPEN | aktiv |
| Paddle shift type | SZL | SCHALTWIPPEN_TYP | m_sport |
| Enable multifunction buttons | SZL | MFL | aktiv |

### Coding — EGS (Transmission) — for paddle shifters
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable paddle shift input | EGS | SCHALTWIPPEN_VERBAUT | aktiv |

---

## Folding Mirrors (Manual to Power Fold)

**Parts needed:** Power folding mirror assemblies, wiring harness, fold button

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable mirror folding | FRM | SPIEGEL_EINKLAPPEN | aktiv |
| Fold on lock | FRM | SPIEGEL_EINKLAPPEN_VERRIEGELN | aktiv |
| Unfold on unlock | FRM | SPIEGEL_EINKLAPPEN_ENTRIEGELN | aktiv |
| Mirror fold button | FRM | SPIEGEL_EINKLAPPEN_TASTER | aktiv |

---

## Rear View Camera

**Parts needed:** Camera module, trunk handle with camera, wiring harness, video cable to CIC/NBT

### Coding — CIC / NBT (Head Unit)
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable rear camera | CIC | RUECKFAHRKAMERA | aktiv |
| Camera type | CIC | KAMERA_TYP | standard |
| Camera guidelines | CIC | KAMERA_HILFSLINIEN | aktiv |
| Camera activation (in reverse) | CIC | KAMERA_REVERSE | aktiv |

### Coding — PDC (Park Distance Control) — if combining with PDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable camera with PDC | PDC | KAMERA_MIT_PDC | aktiv |

---

## LED Headlights (Halogen/Xenon to LED)

**Parts needed:** LED headlight assemblies (OEM or aftermarket), wiring adapter, ballasts (if needed)

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Headlight type | FRM | SCHEINWERFER_TYP | led |
| Enable LED DRL | FRM | LED_DRL | aktiv |
| Headlight leveling type | FRM | LWR_TYP | led |
| Disable xenon ballast check | FRM | XENON_CHECK | nicht_aktiv |

### Coding — FRM — LCI tail lights (pre-LCI to LCI)
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Tail light type | FRM | HECKLEUCHTE_TYP | lci_led |
| Enable LED tail functions | FRM | LED_HECK | aktiv |

---

## Comfort Access (Keyless Entry)

**Parts needed:** Comfort access door handles (all 4), trunk antenna, interior antennas, comfort access ECU

### Coding — CAS
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable comfort access | CAS | KOMFORTZUGANG | aktiv |
| Enable keyless trunk open | CAS | HECKKLAPPE_KOMFORT | aktiv |
| Enable keyless start | CAS | KEYLESS_START | aktiv |
| Antenna count | CAS | CA_ANTENNEN | 5 (or as installed) |

---

## Apple CarPlay / NBT Evo Retrofit

**Parts needed:** NBT Evo ID5/ID6 head unit, USB hub, wiring, touch controller (if upgrading from CIC)

### Coding — HU_NBT
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable Apple CarPlay | HU_NBT | APPLE_CARPLAY | aktiv |
| Enable USB hub | HU_NBT | USB_HUB | aktiv |
| Enable touchscreen (Evo) | HU_NBT | TOUCH | aktiv |
| Enable WiFi for wireless CarPlay | HU_NBT | WIFI | aktiv |

### VO (Vehicle Order) Changes
| Step | Description |
|------|-------------|
| Add 6CP | Apple CarPlay preparation |
| Add 6NS | NBT Evo head unit |
| Remove 609 | Navigation Professional (CIC) |

---

## Enhanced Bluetooth / Combox Retrofit

**Parts needed:** Combox or TCB (Telematic Communication Box), shark fin antenna, wiring

### Coding — TCU / Combox
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable Bluetooth audio streaming | TCU | BT_AUDIO | aktiv |
| Enable music interface | TCU | MUSIC_INTERFACE | aktiv |
| Enable phone preparation | TCU | TELEFON | aktiv |
| Enable wireless hotspot | TCU | WIFI_HOTSPOT | aktiv |

---

## Ambient Lighting Retrofit

**Parts needed:** LED strips, ambient light module, wiring harness

### Coding — FRM
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable ambient lighting | FRM | AMBIENTES_LICHT | aktiv |
| Ambient zones count | FRM | AMBIENTES_LICHT_ZONEN | 2 (or as installed) |
| Ambient brightness control | FRM | AMBIENTES_LICHT_HELLIGKEIT | aktiv |

---

## Digital Cluster Retrofit (Analog to Digital)

**Parts needed:** 6WA digital instrument cluster, wiring adapter (if needed)

### Coding — KOMBI
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Cluster type | KOMBI | KOMBI_TYP | 6wa_digital |
| Enable sport display | KOMBI | SPORT_ANZEIGE | aktiv |
| Enable navigation in cluster | KOMBI | NAVI_IN_KOMBI | aktiv |

### VO Changes
| Step | Description |
|------|-------------|
| Add 6WA | Instrument cluster with extended scope |

---

## Park Distance Control (PDC) Retrofit

**Parts needed:** PDC sensors (front/rear), PDC module, wiring, bumper grommets

### Coding — PDC
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| Enable front PDC | PDC | PDC_VORNE | aktiv |
| Enable rear PDC | PDC | PDC_HINTEN | aktiv |
| Sensor count front | PDC | SENSOREN_VORNE | 4 |
| Sensor count rear | PDC | SENSOREN_HINTEN | 4 |
| Enable PDC button | PDC | PDC_TASTER | aktiv |

### Coding — CIC (for visual display)
| Step | Module | FDL | Value |
|------|--------|-----|-------|
| PDC graphic display | CIC | PDC_GRAFIK | aktiv |
