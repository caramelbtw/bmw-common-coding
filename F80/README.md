# F80 — BMW M3 (2014–2018)

Platform: F80 (Sedan) / F82 (M4 Coupe) / F83 (M4 Convertible)  
Engine: S55 twin-turbo I6  
iDrive: NBT / NBT Evo  
Coding tools: E-Sys, BimmerCode

## Coding List

### Lighting
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Angel eyes as DRL | FRM | DRL_FLASHING | nicht_aktiv | aktiv |
| Fog lights as cornering lights | FRM | NSW_ABBIEGELICHT | nicht_aktiv | aktiv |
| Coming home duration | FRM | LAUFZEIT_COMING_HOME | 10s | 30s |
| Leaving home | FRM | LEAVING_HOME | nicht_aktiv | aktiv |
| DRL brightness max | FRM | TFL_HELLIGKEIT | standard | max |
| Ambient light brightness | FRM | AMBIENTES_LICHT_HELLIGKEIT | standard | max |
| Needle sweep | KOMBI | STAGING | nicht_aktiv | aktiv |

### Digital Cluster / HUD
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| M specific cluster layout | KOMBI | M_CLUSTER | nicht_aktiv | aktiv |
| Oil temperature | KOMBI | OEL_TEMP | nicht_aktiv | aktiv |
| Battery voltage | KOMBI | BATT_SPANNUNG | nicht_aktiv | aktiv |
| M performance power/torque meters | KOMBI | M_PERFORMANCE | nicht_aktiv | aktiv |
| Shift lights in cluster | KOMBI | SHIFT_LIGHTS | nicht_aktiv | aktiv |
| HUD speed limit display | HUD | SPEED_LIMIT | nicht_aktiv | aktiv |

### Comfort / Convenience
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Auto fold mirrors on lock | FRM | SPIEGEL_EINKLAPPEN | nicht_aktiv | aktiv |
| Close windows via key fob | CAS | FH_FERNBEDIENUNG | nicht_aktiv | aktiv |
| Disable seatbelt chime | ACSM | GURTWARNUNG_FAHRER | aktiv | nicht_aktiv |
| 5 blink comfort turn signal | FRM | KOMFORTBLINKEN_ANZAHL | 3 | 5 |
| Lock confirmation horn | CAS | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Auto lock at speed | CAS | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Legal disclaimer bypass | HU_NBT | DISCLAIMER | aktiv | nicht_aktiv |

### Media / iDrive
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| Video in motion | HU_NBT | VIM | nicht_aktiv | aktiv |
| DVD region free | HU_NBT | DVD_REGION | region_locked | region_free |
| M sound control | HU_NBT | M_SOUND | standard | sport_plus |

### M-Specific
| Feature | Module | FDL | Default | Coded |
|---------|--------|-----|---------|-------|
| M Dynamic Mode (MDM) off on start | DME | MDM_DEFAULT | aktiv | nicht_aktiv |
| Launch control RPM adjust | DME | LAUNCH_RPM | standard | high |
| Exhaust flap always open | DME | EXHAUST_FLAP_OPEN | nicht_aktiv | aktiv |
| Overboost timer extend | DME | OVERBOOST_TIME | standard | extended |
| Rev matching (auto blip) | DME | REV_MATCH | standard | sport |
| Warm-up RPM limit removal | DME | WARMUP_LIMIT | aktiv | nicht_aktiv |
| M DCT shift speed increase | EGS | DCT_SHIFT_SPEED | standard | sport |
| M1/M2 button customization | DME | M_BUTTON | standard | custom |
| Smokey burnout mode (DSC off + LC) | DME | BURNOUT_MODE | nicht_aktiv | aktiv |
