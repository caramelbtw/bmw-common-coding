# G11 — BMW 7 Series (2015–2022)

Platform: G11 (SWB) / G12 (LWB) (LCI 2019)  
iDrive: ID6 / ID7 (LCI)  
Coding tools: E-Sys, BimmerCode

## Coding List

### Lighting
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| DRL brightness max | BDC | TFL_HELLIGKEIT | standard | max |
| Ambient light brightness max | BDC | AMBIENTES_LICHT_HELLIGKEIT | standard | max |
| Coming home duration | BDC | LAUFZEIT_COMING_HOME | 10s | 30s |
| Leaving home | BDC | LEAVING_HOME | nicht_aktiv | aktiv |
| Welcome light carpet | BDC | WILLKOMMENSLICHT | nicht_aktiv | aktiv |
| Tail light animation | BDC | TAIL_ANIMATION | nicht_aktiv | aktiv |
| Iconic glow (illuminated grille) | BDC | ICONIC_GLOW | nicht_aktiv | aktiv |
| Needle sweep | KOMBI | STAGING | nicht_aktiv | aktiv |

### Digital Cluster / HUD
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Digital speedometer | KOMBI | DIGITAL_SPEED | nicht_aktiv | aktiv |
| Sport displays | KOMBI | SPORT_ANZEIGE | nicht_aktiv | aktiv |
| Oil temperature | KOMBI | OEL_TEMP | nicht_aktiv | aktiv |
| Battery voltage | KOMBI | BATT_SPANNUNG | nicht_aktiv | aktiv |
| G-meter display | KOMBI | G_METER | nicht_aktiv | aktiv |

### Comfort / Convenience
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto fold mirrors on lock | BDC | SPIEGEL_EINKLAPPEN | nicht_aktiv | aktiv |
| Close windows/sunroof via key fob | BDC | FH_FERNBEDIENUNG | nicht_aktiv | aktiv |
| Disable seatbelt warning | ACSM | GURTWARNUNG_FAHRER | aktiv | nicht_aktiv |
| 5 blink comfort turn signal | BDC | KOMFORTBLINKEN_ANZAHL | 3 | 5 |
| Lock confirmation horn | BDC | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Auto lock at speed | BDC | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Soft close doors | BDC | SOFT_CLOSE | nicht_aktiv | aktiv |
| Power tailgate speed | BDC | HECKKLAPPE_GESCHW | standard | schnell |
| Gesture control sensitivity | HU_MGU | GESTURE_SENS | standard | high |
| Rear seat entertainment unlock | RSE | ENTERTAINMENT | nicht_aktiv | aktiv |

### Media / iDrive
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Video in motion | HU_MGU | VIM | nicht_aktiv | aktiv |
| Legal disclaimer bypass | HU_MGU | DISCLAIMER | aktiv | nicht_aktiv |
| Sport engine sound in cabin | HU_MGU | SPORT_SOUND | nicht_aktiv | aktiv |
| Wireless CarPlay activation | HU_MGU | WIRELESS_CARPLAY | nicht_aktiv | aktiv |

### Driver Assistance
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Lane departure sensitivity | KAFAS | LDW_SENSITIVITY | standard | high |
| Steering assist hands-free time | KAFAS | HANDS_FREE_TIME | 15s | 30s |
| Speed limit info | KAFAS | SLI | nicht_aktiv | aktiv |
| Parking assistant plus | KAFAS | PA_PLUS | nicht_aktiv | aktiv |

### Drivetrain
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Sport+ mode | DME | SPORT_PLUS | nicht_aktiv | aktiv |
| Launch control (750i/M760i) | DME | LAUNCH_CONTROL | nicht_aktiv | aktiv |
| Start-stop memory | DME | MSA_MEMORY | nicht_aktiv | aktiv |
| Exhaust flap always open (V8/V12) | DME | EXHAUST_FLAP | nicht_aktiv | aktiv |
| Adaptive suspension sport | VDM | SPORT_SUSPENSION | standard | sport |
