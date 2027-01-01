# G01 — BMW X3 (2018–2023)

Platform: G01 (LCI 2021)  
iDrive: ID6 / ID7 (LCI)  
Coding tools: E-Sys, BimmerCode, Bimmerlink

## Coding List

### Lighting
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| DRL brightness increase | BDC | TFL_HELLIGKEIT | standard | max |
| Ambient light brightness max | BDC | AMBIENTES_LICHT_HELLIGKEIT | standard | max |
| Cornering lights in fog lights | BDC | NSW_ABBIEGELICHT | nicht_aktiv | aktiv |
| Coming home duration | BDC | LAUFZEIT_COMING_HOME | 10s | 30s |
| Leaving home activation | BDC | LEAVING_HOME | nicht_aktiv | aktiv |
| Welcome light carpet (if equipped) | BDC | WILLKOMMENSLICHT | nicht_aktiv | aktiv |
| Tail light animation | BDC | TAIL_ANIMATION | nicht_aktiv | aktiv |
| Needle sweep on startup | KOMBI | STAGING | nicht_aktiv | aktiv |

### Digital Cluster / HUD
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Digital speedometer | KOMBI | DIGITAL_SPEED | nicht_aktiv | aktiv |
| Sport displays | KOMBI | SPORT_ANZEIGE | nicht_aktiv | aktiv |
| Oil temperature | KOMBI | OEL_TEMP | nicht_aktiv | aktiv |
| Battery voltage | KOMBI | BATT_SPANNUNG | nicht_aktiv | aktiv |
| G-meter display | KOMBI | G_METER | nicht_aktiv | aktiv |
| M laptimer | KOMBI | LAPTIMER | nicht_aktiv | aktiv |
| HUD speed limit display (if HUD) | HUD | SPEED_LIMIT | nicht_aktiv | aktiv |

### Comfort / Convenience
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto fold mirrors on lock | BDC | SPIEGEL_EINKLAPPEN | nicht_aktiv | aktiv |
| Close windows via key fob | BDC | FH_FERNBEDIENUNG | nicht_aktiv | aktiv |
| Disable seatbelt warning | ACSM | GURTWARNUNG_FAHRER | aktiv | nicht_aktiv |
| Auto start-stop default off | DME | MSA_DEFAULT | aktiv | nicht_aktiv |
| Start-stop memory | DME | MSA_MEMORY | nicht_aktiv | aktiv |
| 5 blink comfort turn signal | BDC | KOMFORTBLINKEN_ANZAHL | 3 | 5 |
| Lock confirmation horn | BDC | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Auto door lock at speed | BDC | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Auto unlock on park | BDC | ENTRIEGELN_BEI_P | nicht_aktiv | aktiv |
| Exhaust note enhancement | DME | EXHAUST_SOUND | nicht_aktiv | aktiv |

### Media / iDrive
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Video in motion | HU_MGU | VIM | nicht_aktiv | aktiv |
| Apple CarPlay fullscreen | HU_MGU | CARPLAY_FULLSCREEN | nicht_aktiv | aktiv |
| Legal disclaimer bypass | HU_MGU | DISCLAIMER | aktiv | nicht_aktiv |
| WiFi hotspot always on | HU_MGU | WIFI_HOTSPOT | nicht_aktiv | aktiv |

### Driver Assistance
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Lane departure warning sensitivity | KAFAS | LDW_SENSITIVITY | standard | high |
| Steering assist hands-free time | KAFAS | HANDS_FREE_TIME | 15s | 30s |
| Speed limit info activation | KAFAS | SLI | nicht_aktiv | aktiv |
| Cross traffic alert (if hardware) | ICM | CROSS_TRAFFIC | nicht_aktiv | aktiv |

### Drivetrain
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Sport+ mode | DME | SPORT_PLUS | nicht_aktiv | aktiv |
| Launch control | DME | LAUNCH_CONTROL | nicht_aktiv | aktiv |
| Exhaust crackle / burble | DME | EXHAUST_BURBLE | nicht_aktiv | aktiv |
| Coasting / sailing mode | DME | COASTING | nicht_aktiv | aktiv |
