# E-Series Regional Defaults — Europe (ECE) vs USA (US)

Applies to: E70, E84, E89, E90/E91/E92/E93  
Modules: FRM, CAS, KOMBI, CIC/NBT, ACSM, DME  
Tools: NCS Expert, E-Sys, INPA

> Factory-default coding differences between European-spec and US-spec E-chassis vehicles. Individual models may have minor variations noted in their folder README.

---

## Lighting — FRM

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Daytime running lights | TFL | aktiv (mandatory) | nicht_aktiv or reduced | EU requires DRL since 2011 |
| DRL via angel eyes | DRL_AE | aktiv | nicht_aktiv | EU uses angel eyes as DRL |
| Side marker lights | SEITENMARKIERUNG | nicht_aktiv | aktiv (amber) | US FMVSS 108 requires amber side markers |
| Side markers as turn signals | SEITENBLINKER_US | nicht_aktiv | aktiv | US allows side markers to flash with signals |
| Rear fog light | NEBELSCHLUSSLICHT | aktiv (1 or 2 rear) | nicht_aktiv | EU requires at least 1 rear fog |
| Rear fog on brake light | NSL_AUF_BLS | aktiv | nicht_aktiv | EU uses brake light housing for fog |
| Rear turn signal color | BLINKER_HINTEN | amber (gelb) | red (rot) allowed | US permits red rear indicators |
| Brake force display (flashing) | BFD | aktiv | nicht_aktiv | EU emergency brake flasher |
| Front turn signal dimming as DRL | BLINKER_ALS_TFL | nicht_aktiv | aktiv | US dims front signals as DRL |
| Headlight leveling auto | LWR_AUTO | aktiv (required) | nicht_aktiv (manual/none) | EU ECE R48 requires auto leveling |
| Coming home | COMING_HOME | aktiv | aktiv | Same on both |
| Leaving home | LEAVING_HOME | aktiv | nicht_aktiv | EU enables by default |
| Interior light dimming speed | INNENLICHT_DIMM | standard | standard | Same, commonly changed |

---

## Instrument Cluster — KOMBI

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Speed units | EINHEIT_GESCHW | km/h | mph | Primary speedometer unit |
| Distance units | EINHEIT_ENTFERNUNG | km | mi | Trip/odometer |
| Temperature units | EINHEIT_TEMPERATUR | Celsius | Fahrenheit | Exterior temp display |
| Fuel consumption | EINHEIT_VERBRAUCH | L/100km | MPG | Onboard computer |
| Date format | DATUMSFORMAT | DD.MM.YYYY | MM/DD/YYYY | |
| Speed warning | GESCHW_WARNUNG | aktiv (configurable) | nicht_aktiv | EU allows driver-set warning |
| Tire pressure units | EINHEIT_REIFENDRUCK | bar | psi | TPMS display |
| Oil temperature | OEL_TEMP | aktiv | nicht_aktiv | EU shows by default |
| Remaining fuel display | TANK_LITER | Liters | Gallons | Matches region |
| Remaining range | RESTREICHWEITE | km | mi | |
| Average speed | AVG_SPEED | km/h | mph | |

---

## Comfort — CAS / FRM

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Seatbelt warning type | GURTWARNUNG | visual + chime (EU) | visual + chime (US FMVSS 208) | US is louder/longer per federal standard |
| Auto lock at speed | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv | US enables auto-lock |
| Horn on lock confirmation | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv | US chirp on lock |
| Key fob window control | FH_FERNBEDIENUNG | aktiv | nicht_aktiv | US off due to varying state laws |
| Remote window open | FH_FERNBED_OEFFNEN | aktiv | nicht_aktiv | |
| Crash signal (eCall) | ECALL | aktiv (where mandated) | nicht_aktiv | EU eCall phased in |
| Daytime headlights | TAGFAHRLICHT_ABBLEND | nicht_aktiv | aktiv (some states) | US regional option |

---

## Media / Head Unit — CIC / NBT

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Radio band / frequencies | RADIO_BAND | EU (87.5–108 MHz, 100kHz) | US (87.9–107.9 MHz, 200kHz) | Different FM step sizes |
| AM radio | AM_RADIO | aktiv | aktiv | |
| RDS | RDS | aktiv | aktiv | |
| HD Radio | HD_RADIO | nicht_aktiv | aktiv | US-only digital radio standard |
| Satellite radio (SiriusXM) | SAT_RADIO | nicht_aktiv | aktiv | US/Canada only |
| Navigation map region | NAVI_REGION | Europe | North America | Map data set |
| Language default | SPRACHE | Deutsch / local | English | |
| Emergency number | NOTRUF | 112 | 911 | |
| Traffic info system | TMC_TPEG | TMC/TPEG (EU) | HD Traffic (US) | |
| DVD region | DVD_REGION | Region 2 (EU) | Region 1 (US) | |
| Legal disclaimer on boot | DISCLAIMER | nicht_aktiv | aktiv | US requires disclaimer |

---

## Emissions / Drivetrain — DME

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| OBD protocol | OBD_NORM | EOBD (EU) | OBD-II (US CARB/EPA) | Different diagnostic protocols |
| Emissions standard | ABGASNORM | Euro 4/5 | ULEV/SULEV | Regional certification |
| Cold start enrichment | KALTSTART | EU calibration | US calibration (stricter CA) | California has additional standards |
| Fuel grade display | KRAFTSTOFF | RON 95/98 | AKI 91/93 | Different octane rating systems |

---

## Model-Specific Notes

| Body Code | Additional Differences |
|-----------|----------------------|
| E90 | Pre-LCI has no auto start-stop; LCI adds MSA coding |
| E70 | Adaptive suspension coding differs EU vs US (sport vs comfort default) |
| E84 | Simpler lighting module; fewer DRL options |
| E89 | Convertible top speed limit same on both (40 km/h) |
