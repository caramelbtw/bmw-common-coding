# F25 — BMW X3 (2010–2017)

Platform: F25  
iDrive: NBT / NBT Evo  
Coding tools: E-Sys, BimmerCode

## Coding List

### Lighting
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Angel eyes as DRL | FRM | DRL_FLASHING | nicht_aktiv | aktiv |
| Cornering lights always on | FRM | ABBIEGELICHT_VERBAU | nicht_aktiv | aktiv |
| Fog lights as cornering lights | FRM | NSW_ABBIEGELICHT | nicht_aktiv | aktiv |
| LED ambient brightness increase | FRM | AMBIENTES_LICHT_HELLIGKEIT | standard | max |
| Daytime running lights brightness | FRM | TFL_HELLIGKEIT | standard | max |
| Courtesy lights duration | FRM | LAUFZEIT_COMING_HOME | 10s | 30s |
| Needle sweep on start | KOMBI | STAGING | nicht_aktiv | aktiv |

### Digital Cluster / HUD
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Digital speedometer in cluster | KOMBI | DIGITAL_SPEED | nicht_aktiv | aktiv |
| Sport displays in cluster | KOMBI | SPORT_ANZEIGE | nicht_aktiv | aktiv |
| Oil temperature display | KOMBI | OEL_TEMP | nicht_aktiv | aktiv |
| Battery voltage display | KOMBI | BATT_SPANNUNG | nicht_aktiv | aktiv |

### Comfort / Convenience
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto fold mirrors on lock | FRM | SPIEGEL_EINKLAPPEN | nicht_aktiv | aktiv |
| Close windows with key fob | CAS | FH_FERNBEDIENUNG | nicht_aktiv | aktiv |
| Disable seatbelt chime | ACSM | GURTWARNUNG_FAHRER | aktiv | nicht_aktiv |
| Disable auto start-stop | DME | MSA_DEFAULT | aktiv | nicht_aktiv |
| 3 blinks comfort turn signal | FRM | KOMFORTBLINKEN_ANZAHL | 3 | 5 |
| Lock confirmation horn | CAS | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |

### Media / iDrive
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Video in motion | HU_NBT | VIM | nicht_aktiv | aktiv |
| DVD region free | HU_NBT | DVD_REGION | region_locked | region_free |
| Voice control enhanced | HU_NBT | VOICE_CTRL | basic | enhanced |

### Drivetrain
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Sport+ mode in non-M | DME | SPORT_PLUS | nicht_aktiv | aktiv |
| Launch control (if hardware) | DME | LAUNCH_CONTROL | nicht_aktiv | aktiv |
| Engine auto start-stop default off | DME | MSA_MEMORY | nicht_aktiv | aktiv |
