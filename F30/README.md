# F30 — BMW 3 Series Sedan (2012–2018)

Platform: F30 / F31 (Touring) / F34 (GT)  
iDrive: NBT / NBT Evo  
Coding tools: E-Sys, BimmerCode

## Coding List

### Lighting
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Angel eyes as DRL | FRM | DRL_FLASHING | nicht_aktiv | aktiv |
| Fog lights as cornering lights | FRM | NSW_ABBIEGELICHT | nicht_aktiv | aktiv |
| LED ambient brightness max | FRM | AMBIENTES_LICHT_HELLIGKEIT | standard | max |
| Coming home duration | FRM | LAUFZEIT_COMING_HOME | 10s | 30s |
| Leaving home lights | FRM | LEAVING_HOME | nicht_aktiv | aktiv |
| Brake light as tail light (US coding) | FRM | SL_BLS_AKTIV | nicht_aktiv | aktiv |
| Daytime running lights in fog lights | FRM | TFL_IN_NSW | nicht_aktiv | aktiv |
| Needle sweep on start | KOMBI | STAGING | nicht_aktiv | aktiv |

### Digital Cluster / HUD
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Digital speedometer | KOMBI | DIGITAL_SPEED | nicht_aktiv | aktiv |
| Sport displays | KOMBI | SPORT_ANZEIGE | nicht_aktiv | aktiv |
| Oil temperature | KOMBI | OEL_TEMP | nicht_aktiv | aktiv |
| Battery voltage | KOMBI | BATT_SPANNUNG | nicht_aktiv | aktiv |
| Efficiency display removal | KOMBI | EFFICIENCY_DISPLAY | aktiv | nicht_aktiv |
| M performance display (power/torque) | KOMBI | M_PERFORMANCE | nicht_aktiv | aktiv |

### Comfort / Convenience
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto fold mirrors on lock | FRM | SPIEGEL_EINKLAPPEN | nicht_aktiv | aktiv |
| Close windows via key fob | CAS | FH_FERNBEDIENUNG | nicht_aktiv | aktiv |
| Disable seatbelt warning | ACSM | GURTWARNUNG_FAHRER | aktiv | nicht_aktiv |
| Disable auto start-stop default | DME | MSA_DEFAULT | aktiv | nicht_aktiv |
| 5 blink comfort turn signal | FRM | KOMFORTBLINKEN_ANZAHL | 3 | 5 |
| Lock confirmation horn | CAS | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Auto door lock at speed | CAS | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Auto unlock on park | CAS | ENTRIEGELN_BEI_P | nicht_aktiv | aktiv |
| Legal disclaimer bypass | HU_NBT | DISCLAIMER | aktiv | nicht_aktiv |

### Media / iDrive
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Video in motion | HU_NBT | VIM | nicht_aktiv | aktiv |
| DVD region free | HU_NBT | DVD_REGION | region_locked | region_free |
| Apple CarPlay fullscreen | HU_NBT | CARPLAY_FULLSCREEN | nicht_aktiv | aktiv |
| Touchscreen activation (NBT Evo) | HU_NBT | TOUCH | nicht_aktiv | aktiv |

### Drivetrain
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Sport+ without M Sport | DME | SPORT_PLUS | nicht_aktiv | aktiv |
| Launch control activation | DME | LAUNCH_CONTROL | nicht_aktiv | aktiv |
| Start-stop memory | DME | MSA_MEMORY | nicht_aktiv | aktiv |
| Exhaust burble / sport exhaust | DME | EXHAUST_FLAP | nicht_aktiv | aktiv |
