# E90 Regional Defaults — Europe (ECE) vs USA (US)

Platform: E90/E91/E92/E93  
Modules: FRM, CAS, KOMBI, CIC, ACSM

> These are the factory-default coding differences between European-spec and US-spec vehicles. Cross-coding (applying EU settings to a US car or vice versa) is a common first step.

## Lighting — FRM

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Daytime running lights | TFL | aktiv (mandatory) | nicht_aktiv or reduced |
| DRL via angel eyes | DRL_AE | aktiv | nicht_aktiv |
| Side marker lights | SEITENMARKIERUNG | nicht_aktiv | aktiv (amber, required) |
| Side markers as turn signals | SEITENBLINKER_US | nicht_aktiv | aktiv |
| Rear fog light | NEBELSCHLUSSLICHT | aktiv (1 or 2 rear) | nicht_aktiv |
| Rear fog on brake light | NSL_AUF_BLS | aktiv | nicht_aktiv |
| Rear turn signal color | BLINKER_HINTEN | amber (gelb) | red (rot) allowed |
| Brake force display (flashing) | BFD | aktiv | nicht_aktiv |
| Front turn signal dimming as DRL | BLINKER_ALS_TFL | nicht_aktiv | aktiv |
| Headlight leveling auto | LWR_AUTO | aktiv (required) | nicht_aktiv (manual/none) |
| Coming home default | COMING_HOME | aktiv | aktiv |
| Leaving home default | LEAVING_HOME | aktiv | nicht_aktiv |

## Instrument Cluster — KOMBI

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Speed units | EINHEIT_GESCHW | km/h | mph |
| Distance units | EINHEIT_ENTFERNUNG | km | mi |
| Temperature units | EINHEIT_TEMPERATUR | Celsius | Fahrenheit |
| Fuel consumption display | EINHEIT_VERBRAUCH | L/100km | MPG |
| Date format | DATUMSFORMAT | DD.MM.YYYY | MM/DD/YYYY |
| Speed warning | GESCHW_WARNUNG | aktiv (configurable) | nicht_aktiv |
| Tire pressure units | EINHEIT_REIFENDRUCK | bar | psi |
| Oil temperature in cluster | OEL_TEMP | aktiv | nicht_aktiv |
| Remaining range units | RESTREICHWEITE | km | mi |

## Comfort / CAS

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Seatbelt warning type | GURTWARNUNG | visual + chime | visual + chime (louder/longer US FMVSS) |
| Auto lock at speed | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv |
| Horn on lock confirmation | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv |
| Key fob window control | FH_FERNBEDIENUNG | aktiv | nicht_aktiv (state laws vary) |
| Crash signal (eCall) | ECALL | aktiv (EU mandate) | nicht_aktiv |
| Daytime headlights | TAGFAHRLICHT_ABBLEND | nicht_aktiv | aktiv (some states) |

## Media / Head Unit — CIC

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| Radio frequencies | RADIO_BAND | EU (87.5–108 MHz) | US (87.9–107.9 MHz, 200kHz step) |
| AM radio | AM_RADIO | aktiv | aktiv |
| RDS | RDS | aktiv | aktiv |
| HD Radio | HD_RADIO | nicht_aktiv | aktiv |
| Navigation map region | NAVI_REGION | Europe | North America |
| Language default | SPRACHE | Deutsch/local | English |
| Emergency number | NOTRUF | 112 | 911 |
| Traffic info system | TMC_TPEG | TMC/TPEG (EU) | HD Traffic (US) |

## Emissions / Drivetrain — DME

| Setting | FDL | ECE (Europe) | US (USA) |
|---------|-----|--------------|----------|
| OBD protocol | OBD_NORM | EOBD (EU) | OBD-II (US CARB/EPA) |
| Emissions standard | ABGASNORM | Euro 4/5 | ULEV/SULEV |
| Cold start enrichment | KALTSTART | EU calibration | US calibration (stricter CA) |
| Fuel grade display | KRAFTSTOFF | RON 95/98 | AKI 91/93 |
