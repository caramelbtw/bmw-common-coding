# E90 — BMW 3 Series (2005–2011)

Platform: E90 (Sedan) / E91 (Touring) / E92 (Coupe) / E93 (Convertible)  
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
| Brake force display (flashing under hard brake) | FRM | BFD | nicht_aktiv | aktiv |
| US side markers as turn signals | FRM | SEITENBLINKER_US | nicht_aktiv | aktiv |
| Needle sweep on start | KOMBI | STAGING | nicht_aktiv | aktiv |
| Daytime running lights brightness | FRM | TFL_HELLIGKEIT | standard | max |
| Interior light dimming speed | FRM | INNENLICHT_DIMM | standard | langsam |

### Digital Cluster
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Digital speedometer | KOMBI | DIGITAL_SPEED | nicht_aktiv | aktiv |
| Oil temperature display | KOMBI | OEL_TEMP | nicht_aktiv | aktiv |
| Battery voltage display | KOMBI | BATT_SPANNUNG | nicht_aktiv | aktiv |
| Average speed display | KOMBI | AVG_SPEED | nicht_aktiv | aktiv |
| Remaining fuel in liters | KOMBI | TANK_LITER | nicht_aktiv | aktiv |

### Comfort / Convenience
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto fold mirrors on lock | FRM | SPIEGEL_EINKLAPPEN | nicht_aktiv | aktiv |
| Close windows with key fob | CAS | FH_FERNBEDIENUNG | nicht_aktiv | aktiv |
| Disable seatbelt chime | ACSM | GURTWARNUNG_FAHRER | aktiv | nicht_aktiv |
| 3 blinks comfort turn signal | FRM | KOMFORTBLINKEN_ANZAHL | 3 | 5 |
| Lock confirmation horn | CAS | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Auto door lock at speed | CAS | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Auto unlock on park | CAS | ENTRIEGELN_BEI_P | nicht_aktiv | aktiv |
| Remote windows open (key hold) | CAS | FH_FERNBED_OEFFNEN | nicht_aktiv | aktiv |

### Media / iDrive
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Video in motion | CIC | VIM | nicht_aktiv | aktiv |
| DVD region free | CIC | DVD_REGION | region_locked | region_free |
| Enhanced Bluetooth audio streaming | TCU | BT_AUDIO | nicht_aktiv | aktiv |

### Drivetrain
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Sport mode button activation (non-M) | DME | SPORT_MODE | nicht_aktiv | aktiv |
| Launch control (335i N54/N55) | DME | LAUNCH_CONTROL | nicht_aktiv | aktiv |
| Auto start-stop default off (LCI) | DME | MSA_DEFAULT | aktiv | nicht_aktiv |
| Exhaust flap always open (335i) | DME | EXHAUST_FLAP | nicht_aktiv | aktiv |
