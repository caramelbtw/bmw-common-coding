# F32 — BMW 4 Series (2013–2020)

Platform: F32 (Coupe) / F33 (Convertible) / F36 (Gran Coupe)  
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
| Ambient light brightness max | FRM | AMBIENTES_LICHT_HELLIGKEIT | standard | max |
| Brake light as tail light (US coding) | FRM | SL_BLS_AKTIV | nicht_aktiv | aktiv |
| Needle sweep | KOMBI | STAGING | nicht_aktiv | aktiv |

### Digital Cluster / HUD
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Digital speedometer | KOMBI | DIGITAL_SPEED | nicht_aktiv | aktiv |
| Sport displays | KOMBI | SPORT_ANZEIGE | nicht_aktiv | aktiv |
| Oil temperature | KOMBI | OEL_TEMP | nicht_aktiv | aktiv |
| Battery voltage | KOMBI | BATT_SPANNUNG | nicht_aktiv | aktiv |
| M performance display | KOMBI | M_PERFORMANCE | nicht_aktiv | aktiv |

### Comfort / Convenience
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto fold mirrors on lock | FRM | SPIEGEL_EINKLAPPEN | nicht_aktiv | aktiv |
| Close windows via key fob | CAS | FH_FERNBEDIENUNG | nicht_aktiv | aktiv |
| Disable seatbelt chime | ACSM | GURTWARNUNG_FAHRER | aktiv | nicht_aktiv |
| 5 blink comfort turn signal | FRM | KOMFORTBLINKEN_ANZAHL | 3 | 5 |
| Lock confirmation horn | CAS | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Auto lock at speed | CAS | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Auto unlock on park | CAS | ENTRIEGELN_BEI_P | nicht_aktiv | aktiv |
| Convertible top at speed (F33) | FRM | VERDECK_GESCHW | 40kmh | nicht_aktiv |
| Legal disclaimer bypass | HU_NBT | DISCLAIMER | aktiv | nicht_aktiv |

### Media / iDrive
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Video in motion | HU_NBT | VIM | nicht_aktiv | aktiv |
| DVD region free | HU_NBT | DVD_REGION | region_locked | region_free |
| Apple CarPlay fullscreen (NBT Evo) | HU_NBT | CARPLAY_FULLSCREEN | nicht_aktiv | aktiv |

### Drivetrain
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Sport+ mode | DME | SPORT_PLUS | nicht_aktiv | aktiv |
| Launch control (435i/440i) | DME | LAUNCH_CONTROL | nicht_aktiv | aktiv |
| Auto start-stop default off | DME | MSA_DEFAULT | aktiv | nicht_aktiv |
| Start-stop memory | DME | MSA_MEMORY | nicht_aktiv | aktiv |
| Exhaust burble (6-cyl) | DME | EXHAUST_BURBLE | nicht_aktiv | aktiv |
