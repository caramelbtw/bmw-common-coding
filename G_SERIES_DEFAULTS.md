# G-Series Regional Defaults — Europe (ECE) vs USA (US)

Applies to: G01, G05, G11, G20, G26, G29, G30, G42, G70, G80, G82  
Modules: BDC, KOMBI, HU_MGU, ACSM, DME/EME, KAFAS, VTG  
Tools: E-Sys, BimmerCode, Bimmerlink

> Factory-default coding differences between European-spec and US-spec G-chassis vehicles. All G-series use BDC (Body Domain Controller) and MGU head unit. EU GSR2 safety mandate (2022+) adds ISA and updated ADAS defaults on newer builds.

---

## Lighting — BDC

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Daytime running lights | TFL | aktiv | aktiv (reduced intensity) | Both active, EU full brightness |
| Side marker lights | SEITENMARKIERUNG | nicht_aktiv | aktiv (amber) | US FMVSS 108 |
| Side markers as turn signals | SEITENBLINKER_US | nicht_aktiv | aktiv | |
| Rear fog light | NEBELSCHLUSSLICHT | aktiv | nicht_aktiv | EU ECE R38 |
| Rear turn signal color | BLINKER_HINTEN | amber (gelb) | red (rot) allowed | EU requires amber |
| Headlight leveling auto | LWR_AUTO | aktiv | aktiv | Both auto on G-series adaptive LED |
| Adaptive headlight pattern | AHL_REICHWEITE | EU asymmetric | US symmetric | Light distribution pattern |
| Coming home | COMING_HOME | aktiv | aktiv | |
| Leaving home | LEAVING_HOME | aktiv | nicht_aktiv | |
| Welcome light carpet | WILLKOMMENSLICHT | aktiv (most markets) | nicht_aktiv | EU enables ground projection |
| Tail light animation | TAIL_ANIMATION | aktiv | nicht_aktiv | Sequential/animation on start |
| Iconic glow (illuminated grille) | ICONIC_GLOW | market dependent | nicht_aktiv | Where equipped |
| Interaction bar lighting (G70) | INTERACTION_BAR | aktiv | aktiv | Same on both |

---

## Instrument Cluster — KOMBI

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Speed units | EINHEIT_GESCHW | km/h | mph | |
| Distance units | EINHEIT_ENTFERNUNG | km | mi | |
| Temperature units | EINHEIT_TEMPERATUR | Celsius | Fahrenheit | |
| Fuel / energy consumption | EINHEIT_VERBRAUCH | L/100km or kWh/100km | MPG or mi/kWh | EV models use energy units |
| Date format | DATUMSFORMAT | DD.MM.YYYY | MM/DD/YYYY | |
| Speed warning | GESCHW_WARNUNG | aktiv (configurable) | nicht_aktiv | |
| Tire pressure units | EINHEIT_REIFENDRUCK | bar | psi | |
| Speed limit info in cluster | SLI_DISPLAY | aktiv | nicht_aktiv (varies) | EU shows camera-detected limits |

---

## Comfort — BDC

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Seatbelt warning | GURTWARNUNG | EU pattern (all seats) | US FMVSS 208 | US louder/longer for front seats |
| Auto lock at speed | VERRIEGELN_AB_GESCHW | nicht_aktiv | aktiv | |
| Horn on lock | AKUSTISCHE_RUECKMELDUNG | nicht_aktiv | aktiv | |
| Key fob window control | FH_FERNBEDIENUNG | aktiv | nicht_aktiv | |
| eCall | ECALL | aktiv (EU mandate 2018+) | nicht_aktiv | EU emergency call required |
| ISA (Intelligent Speed Assist) | ISA | aktiv (EU GSR2, 2022+) | nicht_aktiv | EU GSR2 mandate on new type approvals |

---

## Media / Head Unit — HU_MGU

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Radio band | RADIO_BAND | EU (87.5–108 MHz, 100kHz) | US (87.9–107.9 MHz, 200kHz) | |
| HD Radio | HD_RADIO | nicht_aktiv | aktiv | US digital radio |
| Satellite radio (SiriusXM) | SAT_RADIO | nicht_aktiv | aktiv | US/Canada |
| Navigation region | NAVI_REGION | Europe | North America | |
| Language default | SPRACHE | Deutsch / local | English | |
| Emergency number | NOTRUF | 112 | 911 | |
| Legal disclaimer on boot | DISCLAIMER | nicht_aktiv | aktiv | |
| Traffic info | TRAFFIC | RTTI (EU) | RTTI (US) | Real Time Traffic Info |
| Connected Drive region | CD_REGION | EU services | US services | Region-locked services |
| Theatre mode (G70 rear screen) | THEATRE_MODE | market dependent | market dependent | |

---

## Driver Assistance — KAFAS

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Speed limit info source | SLI_SOURCE | camera + map | camera + map | Both use fusion |
| Speed limit warning type | SLI_WARNING | visual + haptic (EU GSR2) | visual only | EU adds accelerator pushback |
| Lane departure default | LDW_DEFAULT | aktiv | aktiv | |
| Automatic emergency braking | AEB | aktiv | aktiv | |
| Highway assistant | HIGHWAY_ASSIST | market dependent | market dependent | Availability varies |

---

## Emissions / Drivetrain — DME

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| OBD protocol | OBD_NORM | EOBD | OBD-II | |
| Emissions standard | ABGASNORM | Euro 6d / 6e | ULEV / SULEV30 | Varies by model year |
| Fuel grade display | KRAFTSTOFF | RON 95/98 | AKI 91/93 | |
| Particulate filter regen | OPF_REGEN | EU cycle | US cycle | GPF on all 6-cyl |
| Auto start-stop default | MSA | aktiv | aktiv | Both default on |

---

## Electric Vehicle Specific — EME (G26 i4, iX, etc.)

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| AVAS pedestrian warning | AVAS | aktiv (EU mandate) | aktiv (US FMVSS 141) | Both require acoustic warning |
| AVAS speed threshold | AVAS_SPEED | up to 20 km/h | up to 30 km/h (19 mph) | US slightly higher threshold |
| Energy display units | ENERGY_UNIT | kWh/100km | mi/kWh | |
| Charging connector type | CHARGE_TYPE | CCS Type 2 (EU) | CCS Type 1 (US) | Physical connector differs |
| Preconditioning | PRECONDITION | aktiv | aktiv | |
| One-pedal driving | ONE_PEDAL | available | available | |

---

## M-Specific (G80/G82)

| Setting | FDL | ECE (Europe) | US (USA) | Notes |
|---------|-----|--------------|----------|-------|
| Exhaust flap regulation | EXHAUST_FLAP_REG | EU noise limits (stricter) | US noise limits | EU has tighter noise regs |
| Cold start noise limit | KALTSTART_LAUTST | EU limit (stricter) | US limit | EU quieter cold start |
| Speed limiter | GESCHW_BEGRENZER | 250 km/h (or delimited) | 155 mph (or delimited) | |
| Fuel grade | KRAFTSTOFF | RON 98 (Super Plus) | AKI 93 (Premium) | |
| Particulate filter regen | OPF_REGEN | EU cycle | US cycle | |
| 2WD mode (Competition) | RWD_MODE | aktiv | aktiv | Same on both |

---

## Model-Specific Notes

| Body Code | Additional Differences |
|-----------|----------------------|
| G01 | X3: cornering light in fog default differs |
| G05 | X5: iconic glow availability varies by market |
| G11 | 7 Series: rear seat entertainment region-locked |
| G20 | 3 Series: ISA added on 2022+ LCI builds |
| G26 | 4 GC / i4: EV section applies to i4 only; ICE same as G20 |
| G29 | Z4: convertible top speed limit 50 km/h EU, 30 mph US |
| G30 | 5 Series: iconic glow market-dependent |
| G42 | 2 Coupe: ISA on all builds (2022+ only platform) |
| G70 | New 5: BMW OS 8.5, interaction bar lighting same both regions |
| G80 | M3: exhaust/noise biggest regional difference |
| G82 | M4: same as G80; G83 convertible top speed differs |
