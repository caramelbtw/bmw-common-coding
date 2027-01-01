# G70 — BMW 5 Series Sedan (2024+)

Platform: G70 / G71 (LWB)  
iDrive: ID8X (iDrive 8 with curved display + interaction bar)  
Coding tools: BimmerCode (E-Sys limited on newer platforms)

## Coding List

> **Note:** G70 uses the newer BMW Operating System 8.5. Many traditional E-Sys codings are more restricted. BimmerCode is the primary tool for most users.

### Lighting
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Ambient light brightness max | BDC | AMBIENTES_LICHT_HELLIGKEIT | standard | max |
| Coming home duration | BDC | LAUFZEIT_COMING_HOME | 10s | 30s |
| Leaving home | BDC | LEAVING_HOME | nicht_aktiv | aktiv |
| Welcome light carpet | BDC | WILLKOMMENSLICHT | nicht_aktiv | aktiv |
| Tail light animation | BDC | TAIL_ANIMATION | nicht_aktiv | aktiv |
| Iconic glow (crystal headlights) | BDC | ICONIC_GLOW | nicht_aktiv | aktiv |
| DRL intensity | BDC | TFL_HELLIGKEIT | standard | max |

### Digital Cluster
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Oil temperature | KOMBI | OEL_TEMP | nicht_aktiv | aktiv |
| Battery voltage | KOMBI | BATT_SPANNUNG | nicht_aktiv | aktiv |
| G-meter display | KOMBI | G_METER | nicht_aktiv | aktiv |

### Comfort / Convenience
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto fold mirrors on lock | BDC | SPIEGEL_EINKLAPPEN | nicht_aktiv | aktiv |
| Close windows via key fob | BDC | FH_FERNBEDIENUNG | nicht_aktiv | aktiv |
| Disable seatbelt warning | ACSM | GURTWARNUNG_FAHRER | aktiv | nicht_aktiv |
| 5 blink comfort turn signal | BDC | KOMFORTBLINKEN_ANZAHL | 3 | 5 |
| Lock confirmation horn | BDC | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Auto lock at speed | BDC | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Power tailgate speed | BDC | HECKKLAPPE_GESCHW | standard | schnell |

### Media / iDrive 8X
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Video in motion | HU_MGU | VIM | nicht_aktiv | aktiv |
| Legal disclaimer bypass | HU_MGU | DISCLAIMER | aktiv | nicht_aktiv |
| Theatre mode (rear screen) | HU_MGU | THEATRE_MODE | nicht_aktiv | aktiv |

### Driver Assistance
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Lane departure sensitivity | KAFAS | LDW_SENSITIVITY | standard | high |
| Speed limit info | KAFAS | SLI | nicht_aktiv | aktiv |
| Highway assistant (if equipped) | KAFAS | HIGHWAY_ASSIST | nicht_aktiv | aktiv |

### Drivetrain
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Sport boost (M Sport models) | DME | SPORT_BOOST | nicht_aktiv | aktiv |
| Launch control | DME | LAUNCH_CONTROL | nicht_aktiv | aktiv |
| Exhaust note enhancement | DME | EXHAUST_SOUND | nicht_aktiv | aktiv |
| Adaptive suspension sport | VDM | SPORT_SUSPENSION | standard | sport |
