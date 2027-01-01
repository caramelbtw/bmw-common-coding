# G26 — BMW 4 Series Gran Coupe (2021+)

Platform: G26 / i4 (G26 BEV)  
iDrive: ID8 (iDrive 8 curved display)  
Coding tools: E-Sys, BimmerCode

## Coding List

### Lighting
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Ambient light brightness max | BDC | AMBIENTES_LICHT_HELLIGKEIT | standard | max |
| Coming home duration | BDC | LAUFZEIT_COMING_HOME | 10s | 30s |
| Leaving home | BDC | LEAVING_HOME | nicht_aktiv | aktiv |
| Welcome light carpet | BDC | WILLKOMMENSLICHT | nicht_aktiv | aktiv |
| Tail light animation | BDC | TAIL_ANIMATION | nicht_aktiv | aktiv |
| DRL brightness max | BDC | TFL_HELLIGKEIT | standard | max |

### Digital Cluster
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Oil temperature | KOMBI | OEL_TEMP | nicht_aktiv | aktiv |
| Battery voltage | KOMBI | BATT_SPANNUNG | nicht_aktiv | aktiv |
| G-meter display | KOMBI | G_METER | nicht_aktiv | aktiv |
| M laptimer | KOMBI | LAPTIMER | nicht_aktiv | aktiv |

### Comfort / Convenience
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto fold mirrors on lock | BDC | SPIEGEL_EINKLAPPEN | nicht_aktiv | aktiv |
| Close windows via key fob | BDC | FH_FERNBEDIENUNG | nicht_aktiv | aktiv |
| Disable seatbelt warning | ACSM | GURTWARNUNG_FAHRER | aktiv | nicht_aktiv |
| 5 blink comfort turn signal | BDC | KOMFORTBLINKEN_ANZAHL | 3 | 5 |
| Lock confirmation horn | BDC | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Auto lock at speed | BDC | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |

### Media / iDrive 8
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Video in motion | HU_MGU | VIM | nicht_aktiv | aktiv |
| Legal disclaimer bypass | HU_MGU | DISCLAIMER | aktiv | nicht_aktiv |

### Driver Assistance
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Lane departure sensitivity | KAFAS | LDW_SENSITIVITY | standard | high |
| Speed limit info | KAFAS | SLI | nicht_aktiv | aktiv |

### Drivetrain
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Sport+ mode (M440i) | DME | SPORT_PLUS | nicht_aktiv | aktiv |
| Launch control (M440i) | DME | LAUNCH_CONTROL | nicht_aktiv | aktiv |
| Exhaust crackle (M440i) | DME | EXHAUST_BURBLE | nicht_aktiv | aktiv |
| Coasting / sailing mode | DME | COASTING | nicht_aktiv | aktiv |

### i4-Specific (Electric)
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| One-pedal driving sensitivity | EME | ONE_PEDAL | standard | strong |
| Regenerative braking max | EME | REGEN_BRAKING | adaptive | max |
| Departure sound volume | EME | AVAS_VOLUME | standard | low |
| Preconditioning extend | EME | PRECONDITION | standard | extended |
