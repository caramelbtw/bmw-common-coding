# G20 — BMW 3 Series Sedan (2019–2025)

Platform: G20 / G21 (Touring) / G28 (LWB)  
iDrive: ID7 / ID8 (LCI 2023+)  
Coding tools: E-Sys, BimmerCode, Bimmerlink

## Coding List

### Lighting
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| DRL brightness max | BDC | TFL_HELLIGKEIT | standard | max |
| Ambient light brightness max | BDC | AMBIENTES_LICHT_HELLIGKEIT | standard | max |
| Cornering lights in fog lights | BDC | NSW_ABBIEGELICHT | nicht_aktiv | aktiv |
| Coming home duration | BDC | LAUFZEIT_COMING_HOME | 10s | 30s |
| Leaving home | BDC | LEAVING_HOME | nicht_aktiv | aktiv |
| Welcome light carpet | BDC | WILLKOMMENSLICHT | nicht_aktiv | aktiv |
| Tail light animation | BDC | TAIL_ANIMATION | nicht_aktiv | aktiv |
| Needle sweep | KOMBI | STAGING | nicht_aktiv | aktiv |

### Digital Cluster / HUD
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Digital speedometer | KOMBI | DIGITAL_SPEED | nicht_aktiv | aktiv |
| Sport displays | KOMBI | SPORT_ANZEIGE | nicht_aktiv | aktiv |
| Oil temperature | KOMBI | OEL_TEMP | nicht_aktiv | aktiv |
| Battery voltage | KOMBI | BATT_SPANNUNG | nicht_aktiv | aktiv |
| G-meter display | KOMBI | G_METER | nicht_aktiv | aktiv |
| M laptimer | KOMBI | LAPTIMER | nicht_aktiv | aktiv |
| M performance power/torque meters | KOMBI | M_PERFORMANCE | nicht_aktiv | aktiv |

### Comfort / Convenience
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto fold mirrors on lock | BDC | SPIEGEL_EINKLAPPEN | nicht_aktiv | aktiv |
| Close windows via key fob | BDC | FH_FERNBEDIENUNG | nicht_aktiv | aktiv |
| Disable seatbelt warning | ACSM | GURTWARNUNG_FAHRER | aktiv | nicht_aktiv |
| Start-stop memory | DME | MSA_MEMORY | nicht_aktiv | aktiv |
| 5 blink comfort turn signal | BDC | KOMFORTBLINKEN_ANZAHL | 3 | 5 |
| Lock confirmation horn | BDC | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Auto lock at speed | BDC | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Auto unlock on park | BDC | ENTRIEGELN_BEI_P | nicht_aktiv | aktiv |
| Disable speed warning chime | KOMBI | SPEED_WARNING | aktiv | nicht_aktiv |

### Media / iDrive
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Video in motion | HU_MGU | VIM | nicht_aktiv | aktiv |
| Apple CarPlay fullscreen | HU_MGU | CARPLAY_FULLSCREEN | nicht_aktiv | aktiv |
| Legal disclaimer bypass | HU_MGU | DISCLAIMER | aktiv | nicht_aktiv |
| Android Auto activation (if region locked) | HU_MGU | ANDROID_AUTO | nicht_aktiv | aktiv |

### Driver Assistance
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Lane departure sensitivity | KAFAS | LDW_SENSITIVITY | standard | high |
| Steering assist hands-free time | KAFAS | HANDS_FREE_TIME | 15s | 30s |
| Speed limit info | KAFAS | SLI | nicht_aktiv | aktiv |
| Cross traffic alert | ICM | CROSS_TRAFFIC | nicht_aktiv | aktiv |

### Drivetrain
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Sport+ mode | DME | SPORT_PLUS | nicht_aktiv | aktiv |
| Launch control | DME | LAUNCH_CONTROL | nicht_aktiv | aktiv |
| Exhaust crackle / burble (6-cyl) | DME | EXHAUST_BURBLE | nicht_aktiv | aktiv |
| Coasting / sailing mode | DME | COASTING | nicht_aktiv | aktiv |
| Kickdown deactivation | DME | KICKDOWN | aktiv | nicht_aktiv |
