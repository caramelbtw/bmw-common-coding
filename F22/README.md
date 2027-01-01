# F22 — BMW 2 Series (2014–2021)

Platform: F22 (Coupe) / F23 (Convertible) / F45 (Active Tourer) / F46 (Gran Tourer)  
iDrive: NBT / NBT Evo  
Coding tools: E-Sys, BimmerCode

## Coding List

### Lighting
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Angel eyes as DRL | FRM | DRL_FLASHING | nicht_aktiv | aktiv |
| Fog lights as cornering lights | FRM | NSW_ABBIEGELICHT | nicht_aktiv | aktiv |
| Coming home duration | FRM | LAUFZEIT_COMING_HOME | 10s | 30s |
| Leaving home | FRM | LEAVING_HOME | nicht_aktiv | aktiv |
| DRL brightness | FRM | TFL_HELLIGKEIT | standard | max |
| Ambient light brightness | FRM | AMBIENTES_LICHT_HELLIGKEIT | standard | max |
| Needle sweep | KOMBI | STAGING | nicht_aktiv | aktiv |

### Digital Cluster
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Digital speedometer | KOMBI | DIGITAL_SPEED | nicht_aktiv | aktiv |
| Sport displays | KOMBI | SPORT_ANZEIGE | nicht_aktiv | aktiv |
| Oil temperature | KOMBI | OEL_TEMP | nicht_aktiv | aktiv |
| Battery voltage | KOMBI | BATT_SPANNUNG | nicht_aktiv | aktiv |

### Comfort / Convenience
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto fold mirrors on lock | FRM | SPIEGEL_EINKLAPPEN | nicht_aktiv | aktiv |
| Close windows via key fob | CAS | FH_FERNBEDIENUNG | nicht_aktiv | aktiv |
| Disable seatbelt chime | ACSM | GURTWARNUNG_FAHRER | aktiv | nicht_aktiv |
| 5 blink comfort turn signal | FRM | KOMFORTBLINKEN_ANZAHL | 3 | 5 |
| Lock confirmation horn | CAS | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Auto lock at speed | CAS | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Convertible top at speed (F23) | FRM | VERDECK_GESCHW | 40kmh | nicht_aktiv |

### Media / iDrive
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Video in motion | HU_NBT | VIM | nicht_aktiv | aktiv |
| DVD region free | HU_NBT | DVD_REGION | region_locked | region_free |
| Legal disclaimer bypass | HU_NBT | DISCLAIMER | aktiv | nicht_aktiv |

### Drivetrain
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Sport+ mode (M240i) | DME | SPORT_PLUS | nicht_aktiv | aktiv |
| Launch control (M235i/M240i) | DME | LAUNCH_CONTROL | nicht_aktiv | aktiv |
| Auto start-stop default off | DME | MSA_DEFAULT | aktiv | nicht_aktiv |
| Start-stop memory | DME | MSA_MEMORY | nicht_aktiv | aktiv |
| Exhaust burble (6-cyl) | DME | EXHAUST_BURBLE | nicht_aktiv | aktiv |
