# F-Series Regional Defaults — Europe (ECE) vs USA (US)

Applies to: F10, F15, F20, F22, F25, F30, F32, F48, F80, F87, F90  
Modules: FRM (early) / BDC (F90), CAS, KOMBI, HU_NBT / HU_MGU (F90), ACSM, DME  
Tools: E-Sys (with Launcher Pro), BimmerCode

> Factory-default coding differences between European-spec and US-spec F-chassis vehicles. F90/M5 uses BDC and MGU like G-series; all others use FRM and NBT. Model-specific notes at bottom.

---

## Lighting — FRM / BDC

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Daytime running lights | TFL | aktiv (mandatory) | aktiv (reduced intensity) | Both active, EU full brightness |
| DRL via angel eyes / LED rings | DRL_AE | aktiv | aktiv (dimmed) | US dims DRL elements |
| Side marker lights | SEITENMARKIERUNG | nicht_aktiv | aktiv (amber) | US FMVSS 108 |
| Side markers as turn signals | SEITENBLINKER_US | nicht_aktiv | aktiv | US side markers flash |
| Rear fog light | NEBELSCHLUSSLICHT | aktiv (1 or 2 rear) | nicht_aktiv | EU ECE R38 |
| Rear fog on brake light | NSL_AUF_BLS | aktiv | nicht_aktiv | |
| Rear turn signal color | BLINKER_HINTEN | amber (gelb) | red (rot) allowed | EU requires amber |
| Brake force display (flashing) | BFD | aktiv | nicht_aktiv | EU emergency stop signal |
| Front turn signal as DRL | BLINKER_ALS_TFL | nicht_aktiv | aktiv | US dims front indicators |
| Headlight leveling auto | LWR_AUTO | aktiv (required) | nicht_aktiv (early F) / aktiv (LED) | US adaptive LED has auto leveling |
| Adaptive headlight pattern | AHL_REICHWEITE | EU asymmetric | US symmetric | Light distribution differs |
| Coming home | COMING_HOME | aktiv | aktiv | |
| Leaving home | LEAVING_HOME | aktiv | nicht_aktiv | |
| Welcome light carpet (F90) | WILLKOMMENSLICHT | aktiv | nicht_aktiv | F90/late F-series only |
| Tail light animation (F90) | TAIL_ANIMATION | aktiv | nicht_aktiv | |

---

## Instrument Cluster — KOMBI

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Speed units | EINHEIT_GESCHW | km/h | mph | |
| Distance units | EINHEIT_ENTFERNUNG | km | mi | |
| Temperature units | EINHEIT_TEMPERATUR | Celsius | Fahrenheit | |
| Fuel consumption | EINHEIT_VERBRAUCH | L/100km | MPG | |
| Date format | DATUMSFORMAT | DD.MM.YYYY | MM/DD/YYYY | |
| Speed warning | GESCHW_WARNUNG | aktiv (configurable) | nicht_aktiv | EU driver-set warning |
| Tire pressure units | EINHEIT_REIFENDRUCK | bar | psi | |
| Oil temperature default | OEL_TEMP | aktiv | nicht_aktiv | EU shows by default |
| Efficiency display | EFFICIENCY_DISPLAY | aktiv | aktiv | Same on both |

---

## Comfort — CAS / FRM / BDC

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Seatbelt warning | GURTWARNUNG | EU pattern | US FMVSS 208 (louder/longer) | US stricter audible warning |
| Auto lock at speed | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv | |
| Horn on lock | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv | US chirp |
| Key fob window control | FH_FERNBEDIENUNG | aktiv | nicht_aktiv | US off (state law variance) |
| eCall | ECALL | aktiv (EU mandate 2015+) | nicht_aktiv | EU emergency call system |

---

## Media / Head Unit — HU_NBT / HU_MGU

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Radio band | RADIO_BAND | EU (87.5–108 MHz, 100kHz) | US (87.9–107.9 MHz, 200kHz) | |
| HD Radio | HD_RADIO | nicht_aktiv | aktiv | US digital radio |
| Satellite radio (SiriusXM) | SAT_RADIO | nicht_aktiv | aktiv | US/Canada |
| Navigation region | NAVI_REGION | Europe | North America | |
| Language default | SPRACHE | Deutsch / local | English | |
| Emergency number | NOTRUF | 112 | 911 | |
| Legal disclaimer on boot | DISCLAIMER | nicht_aktiv | aktiv | |
| Traffic info | TMC_TPEG | TMC/TPEG or RTTI | HD Traffic / RTTI | |
| Apple CarPlay region | CARPLAY | aktiv | aktiv | Both from ~2016 NBT Evo |

---

## Emissions / Drivetrain — DME

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| OBD protocol | OBD_NORM | EOBD | OBD-II | |
| Emissions standard | ABGASNORM | Euro 5/6/6d | ULEV/SULEV/SULEV30 | Varies by model year |
| Fuel grade display | KRAFTSTOFF | RON 95/98 | AKI 91/93 | |
| Auto start-stop default | MSA | aktiv | aktiv | Both default on |
| Particulate filter (late F) | OPF | EU cycle regen | US cycle regen | GPF on 6-cyl from ~2018 |

---

## M-Specific (F80/F82/F87/F90)

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Exhaust flap regulation | EXHAUST_FLAP_REG | EU noise limits (stricter) | US noise limits | EU has tighter noise regs |
| Cold start noise limit | KALTSTART_LAUTST | EU limit (stricter) | US limit | EU quieter cold start |
| Speed limiter | GESCHW_BEGRENZER | 250 km/h | 155 mph | Both limited unless delimited |
| Fuel grade | KRAFTSTOFF | RON 98 (Super Plus) | AKI 93 (Premium) | M cars require highest octane |

---

## Model-Specific Notes

| Body Code | Additional Differences |
|-----------|----------------------|
| F10 | Surround view coding differs; soft close available EU/US |
| F15 | X5: adaptive suspension sport default differs by region |
| F20 | 1 Series not sold in US (except as 2 Series Active Tourer in some markets) |
| F22 | Convertible top speed coding same both regions |
| F25 | X3: same as F30 lighting coding |
| F30 | Most common F-chassis; LCI adds more LED options |
| F32 | Shares F30 coding; Gran Coupe (F36) identical |
| F48 | UKL platform; uses FRM not BDC despite being newer |
| F80/F82 | M3/M4: exhaust flap and noise regulation biggest difference |
| F87 | M2: same M-specific differences as F80 |
| F90 | M5: transitions to BDC/MGU like G-series; welcome light carpet EU-only |
