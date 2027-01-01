# G26 Regional Defaults — Europe (ECE) vs USA (US)

Platform: G26 / i4  
Modules: BDC, KOMBI, HU_MGU, ACSM, DME/EME, KAFAS

> Factory-default coding differences between European-spec and US-spec 4 Series Gran Coupe / i4 vehicles.

## Lighting — BDC

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Daytime running lights | TFL | aktiv | aktiv (reduced) |
| Side marker lights | SEITENMARKIERUNG | nicht_aktiv | aktiv (amber) |
| Side markers as turn signals | SEITENBLINKER_US | nicht_aktiv | aktiv |
| Rear fog light | NEBELSCHLUSSLICHT | aktiv | nicht_aktiv |
| Rear turn signal color | BLINKER_HINTEN | amber | red allowed |
| Headlight leveling auto | LWR_AUTO | aktiv | aktiv |
| Adaptive headlight pattern | AHL_REICHWEITE | EU asymmetric | US symmetric |
| Coming home | COMING_HOME | aktiv | aktiv |
| Leaving home | LEAVING_HOME | aktiv | nicht_aktiv |
| Welcome light carpet | WILLKOMMENSLICHT | aktiv | nicht_aktiv |

## Instrument Cluster — KOMBI

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Speed units | EINHEIT_GESCHW | km/h | mph |
| Distance units | EINHEIT_ENTFERNUNG | km | mi |
| Temperature units | EINHEIT_TEMPERATUR | Celsius | Fahrenheit |
| Fuel/energy consumption | EINHEIT_VERBRAUCH | L/100km or kWh/100km | MPG or mi/kWh |
| Date format | DATUMSFORMAT | DD.MM.YYYY | MM/DD/YYYY |
| Speed warning | GESCHW_WARNUNG | aktiv | nicht_aktiv |
| Tire pressure units | EINHEIT_REIFENDRUCK | bar | psi |

## Comfort — BDC

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Seatbelt warning | GURTWARNUNG | EU pattern | US FMVSS |
| Auto lock at speed | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Horn on lock | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Key fob window control | FH_FERNBEDIENUNG | aktiv | nicht_aktiv |
| eCall | ECALL | aktiv | nicht_aktiv |
| ISA | ISA | aktiv (EU mandate) | nicht_aktiv |

## Media / Head Unit — HU_MGU

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Radio frequencies | RADIO_BAND | EU band | US band |
| HD Radio | HD_RADIO | nicht_aktiv | aktiv |
| Satellite radio | SAT_RADIO | nicht_aktiv | aktiv |
| Navigation region | NAVI_REGION | Europe | North America |
| Language default | SPRACHE | Deutsch/local | English |
| Emergency number | NOTRUF | 112 | 911 |
| Legal disclaimer | DISCLAIMER | nicht_aktiv | aktiv |

## i4-Specific (Electric) — EME

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| AVAS pedestrian warning sound | AVAS | aktiv (EU mandate) | aktiv (US FMVSS 141) |
| AVAS speed threshold | AVAS_SPEED | up to 20 km/h | up to 19 mph (30 km/h) |
| Energy display units | ENERGY_UNIT | kWh/100km | mi/kWh |
| Charging connector type | CHARGE_TYPE | CCS Type 2 (EU) | CCS Type 1 (US) |

## Emissions — DME (ICE models)

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| OBD protocol | OBD_NORM | EOBD | OBD-II |
| Emissions standard | ABGASNORM | Euro 6d | ULEV/SULEV30 |
| Fuel grade display | KRAFTSTOFF | RON 95/98 | AKI 91/93 |
