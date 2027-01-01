# G20 Regional Defaults — Europe (ECE) vs USA (US)

Platform: G20/G21  
Modules: BDC, KOMBI, HU_MGU, ACSM, DME, KAFAS

> Factory-default coding differences between European-spec and US-spec 3 Series vehicles.

## Lighting — BDC

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Daytime running lights | TFL | aktiv | aktiv (reduced) |
| Side marker lights | SEITENMARKIERUNG | nicht_aktiv | aktiv (amber) |
| Side markers as turn signals | SEITENBLINKER_US | nicht_aktiv | aktiv |
| Rear fog light | NEBELSCHLUSSLICHT | aktiv | nicht_aktiv |
| Rear turn signal color | BLINKER_HINTEN | amber | red allowed |
| Headlight leveling auto | LWR_AUTO | aktiv | aktiv (adaptive LED) |
| Adaptive headlight pattern | AHL_REICHWEITE | EU asymmetric | US symmetric |
| Coming home | COMING_HOME | aktiv | aktiv |
| Leaving home | LEAVING_HOME | aktiv | nicht_aktiv |
| Welcome light carpet | WILLKOMMENSLICHT | aktiv (some markets) | nicht_aktiv |

## Instrument Cluster — KOMBI

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Speed units | EINHEIT_GESCHW | km/h | mph |
| Distance units | EINHEIT_ENTFERNUNG | km | mi |
| Temperature units | EINHEIT_TEMPERATUR | Celsius | Fahrenheit |
| Fuel consumption | EINHEIT_VERBRAUCH | L/100km | MPG |
| Date format | DATUMSFORMAT | DD.MM.YYYY | MM/DD/YYYY |
| Speed warning | GESCHW_WARNUNG | aktiv | nicht_aktiv |
| Tire pressure units | EINHEIT_REIFENDRUCK | bar | psi |
| Speed limit info in cluster | SLI_DISPLAY | aktiv | nicht_aktiv |

## Comfort — BDC

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Seatbelt warning | GURTWARNUNG | EU pattern (all seats) | US FMVSS |
| Auto lock at speed | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Horn on lock | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Key fob window control | FH_FERNBEDIENUNG | aktiv | nicht_aktiv |
| eCall | ECALL | aktiv (EU mandate) | nicht_aktiv |
| ISA (Intelligent Speed Assist) | ISA | aktiv (EU 2022+ LCI) | nicht_aktiv |

## Media / Head Unit — HU_MGU

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Radio frequencies | RADIO_BAND | EU band | US band |
| HD Radio | HD_RADIO | nicht_aktiv | aktiv |
| Satellite radio (SiriusXM) | SAT_RADIO | nicht_aktiv | aktiv |
| Navigation region | NAVI_REGION | Europe | North America |
| Language default | SPRACHE | Deutsch/local | English |
| Emergency number | NOTRUF | 112 | 911 |
| Legal disclaimer | DISCLAIMER | nicht_aktiv | aktiv |
| Connected Drive region | CD_REGION | EU services | US services |

## Driver Assistance — KAFAS

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Speed limit info source | SLI_SOURCE | camera + map | camera + map |
| Speed limit warning type | SLI_WARNING | visual + haptic | visual only |
| Lane departure default | LDW_DEFAULT | aktiv | aktiv |
| Automatic emergency braking | AEB | aktiv | aktiv |

## Emissions — DME

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| OBD protocol | OBD_NORM | EOBD | OBD-II |
| Emissions standard | ABGASNORM | Euro 6d | ULEV/SULEV30 |
| Fuel grade display | KRAFTSTOFF | RON 95/98 | AKI 91/93 |
| Particulate filter regen | OPF_REGEN | EU cycle | US cycle |
