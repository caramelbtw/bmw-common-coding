# F48 — BMW X1 (2015–2022)

Platform: F48 / F39 (X2)  
iDrive: NBT Evo / ID6  
Coding tools: E-Sys, BimmerCode

## Coding List

### Lighting
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| DRL brightness | FRM | TFL_HELLIGKEIT | standard | max |
| Fog lights as cornering lights | FRM | NSW_ABBIEGELICHT | nicht_aktiv | aktiv |
| Coming home duration | FRM | LAUFZEIT_COMING_HOME | 10s | 30s |
| Leaving home | FRM | LEAVING_HOME | nicht_aktiv | aktiv |
| Ambient light brightness | FRM | AMBIENTES_LICHT_HELLIGKEIT | standard | max |
| Needle sweep | KOMBI | STAGING | nicht_aktiv | aktiv |

### Digital Cluster
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Digital speedometer | KOMBI | DIGITAL_SPEED | nicht_aktiv | aktiv |
| Oil temperature | KOMBI | OEL_TEMP | nicht_aktiv | aktiv |
| Battery voltage | KOMBI | BATT_SPANNUNG | nicht_aktiv | aktiv |
| Sport displays | KOMBI | SPORT_ANZEIGE | nicht_aktiv | aktiv |

### Comfort / Convenience
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto fold mirrors on lock | FRM | SPIEGEL_EINKLAPPEN | nicht_aktiv | aktiv |
| Close windows via key fob | FRM | FH_FERNBEDIENUNG | nicht_aktiv | aktiv |
| Disable seatbelt chime | ACSM | GURTWARNUNG_FAHRER | aktiv | nicht_aktiv |
| 5 blink comfort turn signal | FRM | KOMFORTBLINKEN_ANZAHL | 3 | 5 |
| Lock confirmation horn | FRM | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Auto lock at speed | FRM | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |

### Media / iDrive
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Video in motion | HU_NBT | VIM | nicht_aktiv | aktiv |
| Legal disclaimer bypass | HU_NBT | DISCLAIMER | aktiv | nicht_aktiv |
| Apple CarPlay fullscreen | HU_NBT | CARPLAY_FULLSCREEN | nicht_aktiv | aktiv |

### Drivetrain
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto start-stop default off | DME | MSA_DEFAULT | aktiv | nicht_aktiv |
| Start-stop memory | DME | MSA_MEMORY | nicht_aktiv | aktiv |
