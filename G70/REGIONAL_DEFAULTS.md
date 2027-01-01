# G70 Regional Defaults — Europe (ECE) vs USA (US)

Platform: G70/G71  
Modules: BDC, KOMBI, HU_MGU, ACSM, DME, KAFAS

> Factory-default coding differences between European-spec and US-spec new 5 Series vehicles. G70 runs BMW OS 8.5.

## Lighting — BDC

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Daytime running lights | TFL | aktiv | aktiv (reduced) |
| Side marker lights | SEITENMARKIERUNG | nicht_aktiv | aktiv (amber) |
| Side markers as turn signals | SEITENBLINKER_US | nicht_aktiv | aktiv |
| Rear fog light | NEBELSCHLUSSLICHT | aktiv | nicht_aktiv |
| Rear turn signal color | BLINKER_HINTEN | amber | red allowed |
| Headlight leveling auto | LWR_AUTO | aktiv | aktiv (adaptive) |
| Adaptive headlight pattern | AHL_REICHWEITE | EU asymmetric | US symmetric |
| Coming home | COMING_HOME | aktiv | aktiv |
| Leaving home | LEAVING_HOME | aktiv | nicht_aktiv |
| Welcome light carpet | WILLKOMMENSLICHT | aktiv | nicht_aktiv |
| Iconic glow (crystal headlights) | ICONIC_GLOW | aktiv (some markets) | nicht_aktiv |
| Interaction bar lighting | INTERACTION_BAR | aktiv | aktiv |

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
| ISA (Intelligent Speed Assist) | ISA | aktiv (EU GSR2 mandate) | nicht_aktiv |

## Media / Head Unit — HU_MGU (iDrive 8X)

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Radio frequencies | RADIO_BAND | EU band | US band |
| HD Radio | HD_RADIO | nicht_aktiv | aktiv |
| Satellite radio (SiriusXM) | SAT_RADIO | nicht_aktiv | aktiv |
| Navigation region | NAVI_REGION | Europe | North America |
| Language default | SPRACHE | Deutsch/local | English |
| Emergency number | NOTRUF | 112 | 911 |
| Legal disclaimer | DISCLAIMER | nicht_aktiv | aktiv |
| Theatre mode (rear screen) | THEATRE_MODE | market dependent | market dependent |

## Driver Assistance — KAFAS

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Speed limit info source | SLI_SOURCE | camera + map | camera + map |
| Speed limit warning type | SLI_WARNING | visual + haptic (EU GSR2) | visual only |
| Lane departure default | LDW_DEFAULT | aktiv | aktiv |
| Automatic emergency braking | AEB | aktiv | aktiv |
| Highway assistant | HIGHWAY_ASSIST | market dependent | market dependent |

## Emissions — DME

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| OBD protocol | OBD_NORM | EOBD | OBD-II |
| Emissions standard | ABGASNORM | Euro 6e | ULEV/SULEV30 |
| Fuel grade display | KRAFTSTOFF | RON 95/98 | AKI 91/93 |
| Particulate filter regen | OPF_REGEN | EU cycle | US cycle |
