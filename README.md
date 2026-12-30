# Awesome Ukraine - Europe Cross-Border Transit Directory

> Structured open-source reference for international coach corridors, EU/Poland land-border customs limits, passenger checkpoints (including Shehyni outbound reconstruction and EU EES biometrics), and carrier prepayment conditions between Ukraine and Central Europe.

[![Transit Platform](https://img.shields.io/badge/Live_Timetables-GoBusia.com-blue)](https://gobusia.com/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23700757.svg)](https://doi.org/10.5281/zenodo.23700757)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--2421--7423-green.svg)](https://orcid.org/0009-0003-2421-7423)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

With Ukrainian civil airspace closed, international motor coaches and passenger rail carry all scheduled cross-border passenger traffic between Ukraine and the European Union. This directory maintains verified station addresses, checkpoint operational statuses, legal customs thresholds, and empirical carrier payment breakdowns as open CSV and JSON datasets (updated `2026-12-30`, `v1.7.0`).

## Open Data Files (CSV & JSON)

All tabular datasets are published under CC-BY-4.0 and mirrored on [Hugging Face Datasets (teambusia)](https://huggingface.co/datasets/teambusia/ukraine-europe-bus-transit-hubs):

| File | Scope | Primary Sources |
|---|---|---|
| [`data/eu_ukraine_bus_customs_rules_2026.csv`](./data/eu_ukraine_bus_customs_rules_2026.csv) | Food, tobacco, vapes, alcohol, medications, cash, pets (C1-C4, C6) | EUR-Lex 2019/2122, 2019/2072, 576/2013; Polish KAS (`podatki.gov.pl`); GIF |
| [`data/border_checkpoints_ua_pl_2026.csv`](./data/border_checkpoints_ua_pl_2026.csv) | Active & restricted UA-PL/UA-MD coach checkpoints (`2026-12-02`), Shehyni outbound suspension, eCherha rules | `echerha.gov.ua`, `granica.gov.pl`, `dpsu.gov.ua`, `customs.gov.ua` |
| [`data/carrier_payment_conditions_2026.csv`](./data/carrier_payment_conditions_2026.csv) | Network-wide prepayment vs cash-at-boarding shares (`19,899` sampled trips across `132` routes, `2026-12-02` + Nov baselines) | GoBusia D1 `schedule_cells` snapshots |
| [`data/airport_feeder_corridors_2026.csv`](./data/airport_feeder_corridors_2026.csv) | Airport feeder bus metrics for Krakow-Balice (KRK) regional UA corridors (`672` sampled trips) & Odesa-Chisinau RMO (`168` sampled trips) | GoBusia D1 `schedule_cells` (`2026-12-03` & `2026-12-07`) |
| [`data/holiday_schedule_volatility_dec_2026.csv`](./data/holiday_schedule_volatility_dec_2026.csv) | December 2026 holiday schedule volatility across 8 non-pilot UA-PL corridors (`2026-12-09..29`, `1.45x` to `2.22x` daily swings) | GoBusia D1 `schedule_cells` (`2026-12-08`) |
| [`data/new_year_2027_schedule_window.csv`](./data/new_year_2027_schedule_window.csv) | New Year's Eve (`2026-12-31`) trough vs Jan 2, 2027 peak across 8 non-pilot UA-PL corridors (`2026-12-23..2027-01-07`, `1.81x` to `19.0x` swings) | GoBusia D1 `schedule_cells` (`2026-12-22`) |
| [`data/january_2027_corridor_baseline.csv`](./data/january_2027_corridor_baseline.csv) | Early January 2027 post-holiday stabilization & last-minute Dec 31 contraction across 8 non-pilot UA-PL corridors (`2026-12-30..2027-01-14`, `2.93x` to `21.0x` swings) | GoBusia D1 `schedule_cells` (`2026-12-29`) |
| [`data/open_data_customs_and_payment_stats.json`](./data/open_data_customs_and_payment_stats.json) | Machine-readable summary metrics, December 2026 - January 2027 border/rail/airport/holiday notes & canonical references | Aggregated JSON export (`2026-12-30`) |

---

## December 2026 Border Checkpoints & EU EES Biometrics

All regular commercial coaches crossing from Ukraine to Poland operate under the electronic border queue (**eCherha**). Note two major operational constraints active in December 2026:

1. **Shehyni - Medyka outbound coach suspension:** Per Ukrainian State Border Guard Service (`dpsu.gov.ua`) and State Customs (`customs.gov.ua`), regular outbound coach exits from Ukraine to Poland through **Shehyni - Medyka** have been suspended since **2026-09-20** until approximately **November 2027** due to bus-lane reconstruction on the Polish side. Inbound coaches (Poland -> Ukraine), passenger cars, and pedestrians still cross normally.
2. **EU Entry/Exit System (EES) biometrics:** Operational at EU external land borders since **2026-04-10**. Paper stamps for short stays are replaced by digital records; first-time entrants aged 12+ complete a facial photo and 4 fingerprint scans, adding coach dwell time during initial border crossings.

| Checkpoint (UA / PL or MD) | Road Corridor | Outbound (UA -> PL/MD) Bus | Inbound (PL/MD -> UA) Bus | Typical Buffer | Notes |
|---|---|---|---|---|---|
| **Shehyni - Medyka** | M11 / DK28 | **Suspended until ~2027-11** | Active | `3.0 - 7.0 hrs` | Polish bus-lane reconstruction (`2026-09-20` start); outbound coaches rerouted |
| **Krakovets - Korczowa** | M10 / A4 | Active | Active | `2.5 - 6.0 hrs` | Primary Lviv corridor absorbing redirected Shehyni traffic; direct Polish A4 access |
| **Smilnytsia - Kroscienko** | T14-01 / DW890 | Active | Active | `2.0 - 5.0 hrs` | Subcarpathian (Podkarpackie) alternative crossing |
| **Nyzhankovychi - Malhowice** | Regional / DW885 | Active | Active | `2.0 - 4.5 hrs` | Alternative south of Przemysl; confirm carrier eCherha slot |
| **Rava-Ruska - Hrebenne** | M09 / DK17 | Active | Active | `2.5 - 5.5 hrs` | Key Lviv-Lublin-Warsaw coach crossing |
| **Ustyluh - Zosin** | N22 / DK74 | Active | Active | `2.0 - 4.5 hrs` | Alternative Volyn route toward Lublin and Warsaw |
| **Yahodyn - Dorohusk** | M07 / DK12 | **Suspended since 2022-06-27** | **Suspended** | N/A | Freight/special transit only (`echerha.gov.ua` / `granica.gov.pl`) |
| **Palanca - Maiaky-Udobne** | M15 | Active (UA-MD) | Active | `1.0 - 2.5 hrs` | Fastest road link from Odesa and Dnipro to Chisinau Airport (RMO) |

Detailed Ukrainian-language overview: [Poland Border in December 2026: Shehyni, EES & Rail Changes](https://gobusia.com/blog/kordon-polshcha-hruden-2026-shehyni-ees-potiahy/).

---

## EU & Poland Land-Border Customs Rules for Bus Passengers (2026)

Land-border coach rules differ sharply from air-travel allowances. These thresholds apply per adult passenger entering Poland / the EU by bus:

| Category | Item / Substance | Allowed Land-Border Limit | Legal Basis & Key Exception |
|---|---|---|---|
| **C1: Animal-Origin Food** | Pork lard (salo, CN 1501 00), meat, sausages, dairy | **0 kg (prohibited)** | EUR-Lex 2019/2122 & 2021/630 (`wetgiw.gov.pl`); exception `<=2 kg` sealed infant/medical food only |
| **C1: Fresh Produce** | Apples, potatoes, fresh vegetables & most fresh fruit | **0 kg without phytosanitary certificate** | EUR-Lex 2016/2031 & 2019/2072 (since `2019-12-14`); only bananas, pineapples, coconuts, dates, durians exempt |
| **C1: Exempt Foods** | Gutted fish; honey & eggs; bread, chocolate, coffee | Fish `<=20 kg`; honey/eggs `<=2 kg`; dry goods `<=300 EUR` | EUR-Lex 2019/2122; zero meat or dairy ingredients allowed |
| **C2: Tobacco (17+)** | Cigarettes, cigarillos, cigars, smoking tobacco | **40 cigarettes (2 packs)**, 20 cigarillos, 10 cigars, or 50 g tobacco | *Ustawa o podatku akcyzowym* Art. 36(1)(5); land bus limit is 40, not 200 |
| **C2: Vapes & Heated** | E-liquid and heated tobacco sticks (IQOS/glo) | **10 ml e-liquid**; **8 g (0.008 kg)** heated tobacco | *Ustawa o podatku akcyzowym* Art. 36(1)(5) (`podatki.gov.pl`) |
| **C2: Alcohol (17+)** | Spirits, wine, beer | 1 L `>22%` ABV OR 2 L `<=22%` ABV + 4 L wine + 16 L beer | *Ustawa o podatku akcyzowym* Art. 36(1)(5) |
| **C3: Standard Meds** | Non-narcotic personal medications | Up to **5 smallest factory packages** | *Prawo farmaceutyczne* Art. 68(5); original retail boxes required |
| **C3: Controlled Meds** | Phenobarbital (Corvalol, Valocordin, Barboval), codeine, tramadol | **Excluded from 5-pack rule** | Requires GIF permit or notarized medical records (`gif.gov.pl`); confiscation/prosecution risk |
| **C4: Cash & Return** | Currency declaration; PL to UA return imports | Declare cash `>=10,000 EUR` (WDD + bank cert `<=90` days); PL->UA food `<=200 EUR` (`<=2 kg/item`), goods `<=500 EUR` (`<=50 kg`) | `granica.gov.pl`, `puesc.gov.pl`, `customs.gov.ua` (CMU 434) |
| **C6: Pets** | Dogs, cats, ferrets | Microchip + rabies vaccine + vet passport + **antibody titer `>=0.5 IU/ml` + 3-month wait** | EU 576/2013 (`wetgiw.gov.pl`, wartime exemptions ended `2023-07-01`); rigid carrier `5-10 kg` |

Detailed Ukrainian-language passenger breakdown: [EU Bus Customs Guide on GoBusia](https://gobusia.com/blog/shcho-mozhna-vozyty-cherez-kordon-avtobusom/).

---

## Carrier Payment & No-Prepayment Statistics (D1 Snapshot: 2026-12-02)

Many cross-border coach routes allow cash or card settlement at boarding rather than full online prepayment. Full-network aggregation from GoBusia D1 `schedule_cells` (`2026-12-02`, covering `1,833` future schedule cells across `132` active corridors, `60,299` scheduled options, and `19,899` earliest-trip JSON samples):

| Payment Condition Code | Rule Summary | Sampled Trips (`2026-12-02`) | Share (%) |
|---|---|---|---|
| `none` | **No prepayment required**; pay driver at boarding after confirmation | `10,770` | **54.1%** |
| `deposit_3plus` | 1-ticket (`4,883`) or 30% (`48`) deposit **only for groups of 3+ passengers** | `4,931` | **24.8%** |
| `full_online` | 100% online prepayment required at booking | `3,443` | **17.3%** |
| `partial_prepay_or_2plus` | Partial fixed/percentage prepayment or 2+ group deposit | `526` | **2.6%** |
| `promo_special` | Carrier promotional discount fare terms | `229` | **1.2%** |

For solo travelers and pairs (`1-2` passengers), **78.9%** (`15,701` of `19,899` sampled departures) in the `2026-12-02` full-network dataset did not require 100% online prepayment upfront (compared to `91.1%` in the `2026-11-25` 18-corridor subset of `3,543` trips, and `53.6%` `none` / `28.1%` `3+` in the `2026-11-22` 683-trip baseline). Ticket prices are omitted intentionally because carrier fares change dynamically.

Payment condition reference: [How to Read Bus Payment Conditions on GoBusia](https://gobusia.com/blog/oplata-pry-posadtsi/).

---

## New Year 2027 Schedule Window (Dec 23, 2026 - Jan 7, 2027, Snapshot: 2026-12-22)

Across 8 non-pilot Ukraine - Poland corridors in the 16-day New Year window (`2026-12-23..2027-01-07`), **7 of 8 corridors** hit their lowest departure count on **New Year's Eve (`2026-12-31`)**, while **6 of 8** peak on **January 2, 2027** (`data/new_year_2027_schedule_window.csv`):

| Corridor | 16-Day Avg/Day | Dec 25 | Dec 31 (NYE) | Jan 1 | Jan 2 | Peak/Min Ratio | No-Prepay Share |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Kyiv - Warsaw** | `145.4` | `162` | `91` (min) | `143` | `179` (max) | `1.97x` | `42.5%` |
| **Lviv - Rzeszow** | `57.9` | `61` | `42` | `45` | `64` (`70` Jan 3) | `2.00x` | `31.2%` |
| **Lviv - Katowice** | `51.7` | `53` | `30` (min) | `35` | `63` (max) | `2.10x` | `62.5%` |
| **Ternopil - Warsaw** | `34.9` | `32` | `15` (min) | `33` | `39` (`46` Dec 26) | `3.07x` | `42.7%` |
| **Zhytomyr - Krakow** | `33.9` | `35` | `13` (min) | `34` | `41` (max) | `3.15x` | `26.0%` |
| **Ternopil - Krakow** | `31.7` | `33` | `21` (min) | `28` | `38` (max) | `1.81x` | `51.0%` |
| **Rivne - Lublin** | `28.6` | `33` | `3` (min) | `26` | `44` (max) | `14.67x` | `35.5%` |
| **Zhytomyr - Lublin** | `25.2` | `36` | `2` (min) | `28` | `38` (max) | `19.00x` | `33.5%` |

### Early January 2027 Post-Holiday Stabilization (Snapshot: 2026-12-29)

A follow-up snapshot taken 48 hours before New Year's Eve (`2026-12-29`, covering `2026-12-30..2027-01-14`, `data/january_2027_corridor_baseline.csv`) shows **8 of 8 corridors** hitting their minimum on Dec 31 (`kyiv-warsaw` contracted further from `91` to `61` trips; `lviv-rzeszow` `42` -> `18`; `rivne-lublin` `3` -> `2`, a **`21.0x`** swing against Jan 9's `42` trips). On `kyiv-warsaw`, last-minute peak demand also compressed no-prepayment availability from `77.0%` (Nov 30) and `42.5%` (Dec 22) down to **`22.6%`** (Dec 29), while `lviv-katowice` held steady at **`62.2%`**. From Jan 5 onward, daily volumes stabilize (`kyiv-warsaw` `156.1`/day, `lviv-rzeszow` `66.1`/day, `lviv-katowice` `59.6`/day).

---

## Major Departure Hubs, Dnipro December Alternatives & Canonical Corridors

### Kyiv (Ukraine)
- **Central Bus Station (Avtovokzal "Tsentralnyi"):** Nauky Ave, 1/2 (Demiivska Metro).
- **Bus Station "Kyiv" (AS-ZLV):** Symona Petliury St, 32 (adjacent to Kyiv Central Railway Station, platforms 3 and 9).
- **Dachna Bus Station:** Beresteiskyi Ave, 142 (Zhytomyrska Metro, western exit).

### Dnipro (Ukraine) - December 2026 Rail Cancellation Coach Alternatives
With Ukrzaliznytsia canceling/shortening several Dnipro-west Ukraine train pairs from `2026-12-03`, `12-06`, `12-07`, and `12-08` ahead of the `2026-12-13` annual rail timetable change, GoBusia D1 (`2026-12-02`) tracks direct and connecting coach volumes from **Dnipro Central Bus Station** (128th TDF Brigade St, 10 / formerly Kurchatova St, 10) and **Central Railway Station forecourt**:
- **Dnipro -> Warsaw (`dnipro-warsaw`):** avg `51.6` options/day (`10-77`/day), `66.3%` (`134/202` sampled) no prepayment.
- **Dnipro -> Chisinau (`dnipro-chisinau`):** avg `27.2` options/day (`24-30`/day), `91.0%` (`142/156` sampled) no prepayment.
- **Dnipro -> Krakow (`dnipro-krakow`):** avg `25.0` options/day (`19-35`/day), `53.2%` (`83/156` sampled) no prepayment.
- **Dnipro -> Lublin (`dnipro-lublin`):** avg `11.5` options/day (`7-29`/day), `58.3%` (`67/115` sampled) no prepayment.
- Ukrainian-language guide: [Cancelled Dnipro - Lviv Trains from Dec 3: Bus Options](https://gobusia.com/blog/skasovani-potiahy-dnipro-lviv-hruden-2026-avtobus/).

### Lviv (Ukraine)
- **Lviv Central Bus Station:** Stryiska St, 109.
- **Bus Station #8 (Dvirtseva):** Dvirtseva Sq, 1 (in front of Lviv Main Railway Station).

### Warsaw & Krakow (Poland)
- **Warszawa Zachodnia:** Al. Jerozolimskie 144 (main international coach hub, underground link to SKM/PKP trains).
- **Warsaw Chopin Airport (WAW):** Bus terminal at Terminal 1 arrivals (`ul. Zwirki i Wigury 1`). Average corridor volume (`2026-11-24..25` D1 sample): `118.9` daily trip options for Warsaw - Kyiv (direct and connecting).
- **Krakow MDA:** ul. Bosacka 18 (adjacent to Krakow Glowny railway station).

### Canonical Corridor Schedules (No UTM)
- [GoBusia Portal](https://gobusia.com/)
- [Kyiv - Warsaw Bus Schedule](https://gobusia.com/kyiv-warsaw/) (`121-208` daily options in `2026-11-30` D1 snapshot for `2026-12-01..22`; Tue avg `150.5`, Fri avg `175.0`; `77.0%` no prepayment)
- [Warsaw - Kyiv Bus Schedule](https://gobusia.com/warsaw-kyiv/)
- [Warsaw Chopin Airport (WAW) Buses](https://gobusia.com/avtobusy-z-aeroportu-shopena/)
- [Krakow-Balice Airport (KRK) Buses](https://gobusia.com/avtobusy-z-aeroportu-balice/) (`68.6%` airport boarding across `672` sampled trips to Kharkiv, Vinnytsia, Dnipro, Poltava; `100%` transfer in Lviv/Kyiv in `2026-12-07` D1 snapshot)
- [Odesa - Chisinau Airport (RMO) Bus Schedule](https://gobusia.com/odesa-chisinau/) (`103.6` avg options/day, `70.8%` no prepayment, `67.3%` RMO airport drop-off in `2026-12-03` D1 snapshot)
- [Chisinau - Kyiv Bus Schedule](https://gobusia.com/chisinau-kyiv/)

---

## Attribution & Methodology

Curated by the **GoBusia Dispatch & Research Team** (project lead Dmitry, ORCID `0009-0003-2421-7423`). Schedule figures come from direct `schedule_cells` database snapshots (`2026-11-22`, `2026-11-25`, `2026-11-30`, and `2026-12-02`) and include both direct coaches and transfer itineraries. Legal limits come from official EUR-Lex, Polish KAS/GIF, EU EES, and Ukrainian Customs/DPSU texts.

Pull requests with verified terminal coordinates or official checkpoint updates are welcome.
