# E70 — BMW X5 (2007–2013)

Platform: E70 (LCI 2010)  
iDrive: CCC / CIC  
Coding tools: E-Sys, NCS Expert, INPA

## Coding List

### Lighting
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Angel eyes as DRL | FRM | DRL_FLASHING | nicht_aktiv | aktiv |
| Fog lights as cornering lights | FRM | NSW_ABBIEGELICHT | nicht_aktiv | aktiv |
| Coming home duration | FRM | LAUFZEIT_COMING_HOME | 10s | 30s |
| Leaving home lights | FRM | LEAVING_HOME | nicht_aktiv | aktiv |
| Brake force display | FRM | BFD | nicht_aktiv | aktiv |
| Needle sweep on start | KOMBI | STAGING | nicht_aktiv | aktiv |
| Ambient light brightness | FRM | AMBIENTES_LICHT_HELLIGKEIT | standard | max |
| DRL brightness | FRM | TFL_HELLIGKEIT | standard | max |

### Digital Cluster
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Digital speedometer | KOMBI | DIGITAL_SPEED | nicht_aktiv | aktiv |
| Oil temperature | KOMBI | OEL_TEMP | nicht_aktiv | aktiv |
| Battery voltage | KOMBI | BATT_SPANNUNG | nicht_aktiv | aktiv |
| Remaining fuel in liters | KOMBI | TANK_LITER | nicht_aktiv | aktiv |

### Comfort / Convenience
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto fold mirrors on lock | FRM | SPIEGEL_EINKLAPPEN | nicht_aktiv | aktiv |
| Close windows with key fob | CAS | FH_FERNBEDIENUNG | nicht_aktiv | aktiv |
| Disable seatbelt chime | ACSM | GURTWARNUNG_FAHRER | aktiv | nicht_aktiv |
| 5 blink comfort turn signal | FRM | KOMFORTBLINKEN_ANZAHL | 3 | 5 |
| Lock confirmation horn | CAS | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Auto lock at speed | CAS | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Power tailgate speed | FRM | HECKKLAPPE_GESCHW | standard | schnell |

### Media / iDrive
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Video in motion | CIC | VIM | nicht_aktiv | aktiv |
| DVD region free | CIC | DVD_REGION | region_locked | region_free |

### Drivetrain
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Sport mode (non-M) | DME | SPORT_MODE | nicht_aktiv | aktiv |
| Launch control (X5 M / 4.8i) | DME | LAUNCH_CONTROL | nicht_aktiv | aktiv |
| Auto start-stop default off (LCI) | DME | MSA_DEFAULT | aktiv | nicht_aktiv |
| Exhaust flap always open (V8) | DME | EXHAUST_FLAP | nicht_aktiv | aktiv |
| Adaptive suspension sport tune | VDM | SPORT_SUSPENSION | standard | sport |
