# G82 — BMW M4 (2021+)

Platform: G82 (Coupe) / G83 (Convertible)  
iDrive: ID7 / ID8 (2025+ LCI)  
Coding tools: E-Sys, BimmerCode

## Coding List

> **Note:** G82 shares the S58 drivetrain and most ECUs with the G80 M3. Many codings are identical. This list highlights M4-specific items and the shared M platform codings.

### Lighting
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Ambient light brightness max | BDC | AMBIENTES_LICHT_HELLIGKEIT | standard | max |
| Coming home duration | BDC | LAUFZEIT_COMING_HOME | 10s | 30s |
| Leaving home | BDC | LEAVING_HOME | nicht_aktiv | aktiv |
| Welcome light carpet | BDC | WILLKOMMENSLICHT | nicht_aktiv | aktiv |
| Tail light animation | BDC | TAIL_ANIMATION | nicht_aktiv | aktiv |
| DRL brightness max | BDC | TFL_HELLIGKEIT | standard | max |
| Needle sweep | KOMBI | STAGING | nicht_aktiv | aktiv |

### Digital Cluster / HUD
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| M specific cluster layout | KOMBI | M_CLUSTER | nicht_aktiv | aktiv |
| Oil temperature | KOMBI | OEL_TEMP | nicht_aktiv | aktiv |
| Battery voltage | KOMBI | BATT_SPANNUNG | nicht_aktiv | aktiv |
| G-meter display | KOMBI | G_METER | nicht_aktiv | aktiv |
| M laptimer | KOMBI | LAPTIMER | nicht_aktiv | aktiv |
| M drift analyzer | KOMBI | DRIFT_ANALYZER | nicht_aktiv | aktiv |
| Shift lights in cluster | KOMBI | SHIFT_LIGHTS | nicht_aktiv | aktiv |

### Comfort / Convenience
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto fold mirrors on lock | BDC | SPIEGEL_EINKLAPPEN | nicht_aktiv | aktiv |
| Close windows via key fob | BDC | FH_FERNBEDIENUNG | nicht_aktiv | aktiv |
| Disable seatbelt warning | ACSM | GURTWARNUNG_FAHRER | aktiv | nicht_aktiv |
| 5 blink comfort turn signal | BDC | KOMFORTBLINKEN_ANZAHL | 3 | 5 |
| Lock confirmation horn | BDC | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Auto lock at speed | BDC | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Auto unlock on park | BDC | ENTRIEGELN_BEI_P | nicht_aktiv | aktiv |
| Convertible top operation at speed (G83) | BDC | VERDECK_GESCHW | 50kmh | nicht_aktiv |

### Media / iDrive
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Video in motion | HU_MGU | VIM | nicht_aktiv | aktiv |
| Legal disclaimer bypass | HU_MGU | DISCLAIMER | aktiv | nicht_aktiv |
| M sound control enhancement | HU_MGU | M_SOUND | standard | sport_plus |

### M-Specific
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| M Drive Professional unlock | DME | M_DRIVE_PRO | nicht_aktiv | aktiv |
| M traction control 10-step | DME | M_TRACTION | nicht_aktiv | aktiv |
| M drift mode (Competition only) | DME | M_DRIFT | nicht_aktiv | aktiv |
| Launch control RPM adjust | DME | LAUNCH_RPM | standard | high |
| Exhaust flap always open | DME | EXHAUST_FLAP_OPEN | nicht_aktiv | aktiv |
| M setup button customization | DME | M_SETUP_BTN | standard | custom |
| Rev matching sport mode | DME | REV_MATCH | standard | sport |
| Warm-up RPM limit removal | DME | WARMUP_LIMIT | aktiv | nicht_aktiv |

### Drivetrain (M xDrive)
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| 4WD Sport mode | VTG | XDRIVE_SPORT | nicht_aktiv | aktiv |
| 4WD to 2WD (track mode, Comp only) | VTG | RWD_MODE | nicht_aktiv | aktiv |
| Torque split bias adjustment | VTG | TORQUE_BIAS | standard | rear_bias |
