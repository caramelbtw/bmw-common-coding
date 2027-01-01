# F15 Regional Defaults — Europe (ECE) vs USA (US)

Platform: F15/F16/F85/F86  
Modules: FRM, CAS, KOMBI, HU_NBT, ACSM

> Factory-default coding differences between European-spec and US-spec X5/X6 vehicles.

## Lighting — FRM

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Daytime running lights | TFL | aktiv | aktiv (reduced intensity) |
| DRL via angel eyes | DRL_AE | aktiv | aktiv (dimmed) |
| Side marker lights | SEITENMARKIERUNG | nicht_aktiv | aktiv (amber) |
| Side markers as turn signals | SEITENBLINKER_US | nicht_aktiv | aktiv |
| Rear fog light | NEBELSCHLUSSLICHT | aktiv | nicht_aktiv |
| Rear turn signal color | BLINKER_HINTEN | amber | red allowed |
| Brake force display | BFD | aktiv | nicht_aktiv |
| Headlight leveling auto | LWR_AUTO | aktiv | nicht_aktiv |
| Adaptive headlight range | AHL_REICHWEITE | EU pattern | US pattern |
| Coming home | COMING_HOME | aktiv | aktiv |
| Leaving home | LEAVING_HOME | aktiv | nicht_aktiv |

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

## Comfort / CAS

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Seatbelt warning | GURTWARNUNG | EU pattern | US FMVSS |
| Auto lock at speed | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Horn on lock | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Key fob window control | FH_FERNBEDIENUNG | aktiv | nicht_aktiv |
| Crash signal (eCall) | ECALL | aktiv | nicht_aktiv |

## Media / Head Unit — HU_NBT

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Radio frequencies | RADIO_BAND | EU band | US band |
| HD Radio | HD_RADIO | nicht_aktiv | aktiv |
| Satellite radio (SiriusXM) | SAT_RADIO | nicht_aktiv | aktiv |
| Navigation region | NAVI_REGION | Europe | North America |
| Language default | SPRACHE | Deutsch/local | English |
| Emergency number | NOTRUF | 112 | 911 |
| Legal disclaimer | DISCLAIMER | nicht_aktiv | aktiv |

## Emissions — DME

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| OBD protocol | OBD_NORM | EOBD | OBD-II |
| Emissions standard | ABGASNORM | Euro 5/6 | ULEV/SULEV |
| Fuel grade display | KRAFTSTOFF | RON 95/98 | AKI 91/93 |
