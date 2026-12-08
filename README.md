# Live GDP — output, currency drag, overtakes and projections

A single-file static site. Open `index.html` in any browser — no build step, no server, no dependencies.

Built on **IMF World Economic Outlook, October 2026**, valued at **live ECB exchange rates**.

---

## The five features in this build

### 1. Overtake radar
Every ranking change the IMF's October 2026 projections contain between now and 2031, plus a
head-to-head picker for any two of the ten.

Seven crossings are detected from the published path:

| Year | Crossing | Gap |
|---|---|---|
| 2027 | United Kingdom passes Japan | +$21B |
| 2027 | India passes Japan | +$53B |
| 2027 | India passes United Kingdom | +$32B |
| 2027 | Italy passes Russia | +$97B |
| 2027 | Brazil passes Russia | +$121B |
| 2027 | Brazil passes Italy | +$24B |
| 2031 | India passes Germany | +$443B |

India goes from 6th in 2026 to 4th in 2027 — passing both Japan and the UK in the same year, on
margins of $53B and $32B. Those are thin enough that a currency move decides them, which is the
point the page is making.

A crossing is reported only for years where **both** economies have a published figure. France,
Russia, Italy and Brazil have no 2028, 2029 or 2031 figures in this dataset, so nothing is
interpolated across those gaps.

### 2. Release calendar
Twenty scheduled releases, sorted by date, with countdowns.

- **16 confirmed** — taken from the BEA 2027 schedule, the Eurostat euro-indicators calendar, and
  MoSPI's Advance Release Calendar 2026-27.
- **4 expected** — China NBS, Japan Cabinet Office, UK ONS and Brazil IBGE have not published 2027
  dates. These show the usual window ("mid-Feb") and carry no countdown rather than a guessed day.

The next confirmed release is MoSPI's First Advance Estimates for FY 2026-27 on 7 January 2027.
Below the calendar is a recap of the most recent real event: what the October 2026 edition changed
from April's, country by country.

### 3. Provenance panel
Every series on the page with its series ID, source, vintage date and current status. A freshness
banner states how old the vintage is and when the next edition is expected, and turns amber past
210 days.

Each live figure also carries a `title` tooltip with its series and edition.

### 4. Projection bands
A fan chart per country, 2026–2031, where the band is **not** a guess.

The band comes from the spread of the *same 2026 figure* across three IMF editions — April 2021,
April 2026, October 2026. That spread measures how far a forecast made roughly five years ahead
ended up from the mark. It is placed at the 2031 horizon and narrowed toward today by the square
root of the distance, so 2027 carries about 45% of the full width.

Japan's band is the widest (25% at the horizon) because the yen's fall, not its output, moved its
dollar figure. India's is 5.8%.

The square-root widening is a modelling choice, not a measured quantity. The band means "how wrong
this kind of forecast has been", not "there is a 90% chance of this".

### 5. PPP toggle
A third valuation mode beside spot and vintage. In PPP mode the FX drag column becomes a
PPP-to-nominal multiple, because purchasing power parity is a price-level adjustment, not a
currency conversion.

India is 4.7× larger at PPP; Germany only 1.2×. China leads at $44.6T against the US at $32.6T.

---

## Existing features

- **Live counters** — output produced so far this year, per second and per day, for the world and
  each of the ten economies.
- **Spot / vintage toggle** — the gap between them is the currency drag.
- **Growth decomposition** — real growth versus prices and currency, per country.
- **Live FX** — ECB reference rates fetched in the browser, with a baked fallback that announces
  itself in the header pill.

---

## Files

```
index.html   the whole site — markup, CSS, data and engine
README.md    this file
```

---

## How the numbers are calculated

```
spotUSD  = gdp2026_USD × ( fxBase2026 / fxSpot )
liveYTD  = spotUSD × ( seconds elapsed in 2026 / seconds in 2026 )
FX drag  = fxBase2026 / fxSpot − 1
band(h)  = halfRange(vintages) × √(h / 5)
```

`fxBase2026` is the 2026 average rate the IMF converted at, approximated by the mean of six ECB
observations: 16 Feb, 15 Apr, 15 Jun, 17 Aug, 15 Oct, 8 Dec.

---

## Updating the data

One object at the top of the `<script>` in `index.html`:

```js
{ code:"IN", name:"India", ccy:"INR",
  gdp2026:4060.207,   // IMF NGDPD, current USD, billions
  growth:7.01,        // IMF NGDP_RPCH, real %
  nomYoy:3.9,         // % change in nominal USD GDP, 2025 -> 2026
  pc:2750,            // GDP per capita, USD
  ppp:19192.617,      // IMF PPPGDP, international dollars, billions
  fxBase:93.6833, fxSpot:92.54,
  path:[4060.207,4521,4996,5542,6130,6744],  // 2026..2031, null = not published
  vintage:[4.53,4.15,4.06] }                 // Apr 2021, Apr 2026, Oct 2026, trillions
```

`fxBase: null` switches a country to "no live FX" — that is how Russia is handled, because the ECB
suspended rouble reference rates in 2022.

Release dates live in the `CALENDAR` array. Set `confirmed:true` with a `date` for a published
schedule; set `date:null` with a `window` and `short` label for an unpublished one.

After changing data, bump the build stamp in the footer.

---

## Deploying

Any static host — Cloudflare Pages, GitHub Pages, Netlify. Drag the folder in.

Do **not** use Vercel's Hobby tier if you add ads, payments or affiliate links: Hobby is licensed
for personal, non-commercial use only.

---

## Sources

- IMF World Economic Outlook database, October 2026 — nominal GDP (NGDPD), real growth
  (NGDP_RPCH), GDP per capita (NGDPDPC), PPP GDP (PPPGDP), projections 2026–2031.
- European Central Bank daily euro reference rates, via the Frankfurter API.
- U.S. Bureau of Economic Analysis, 2027 release schedule.
- Eurostat euro-indicators release calendar, 2027.
- Ministry of Statistics and Programme Implementation, India — Advance Release Calendar 2026-27.

---

## What this model does not do

- **No quarterly seasonality.** Output is spread evenly across the calendar; Q4 is usually the
  largest quarter, so the second half is understated.
- **No fiscal-year adjustment.** India and Japan run April–March years, but the IMF standardises to
  calendar years in this series.
- **PPP is not a currency conversion.** The PPP mode swaps the whole measure rather than converting it.
- **Revisions will happen.** The October edition alone cut India's 2026 figure by $93B from April's.
- **The ticker is interpolation.** Statistics offices publish quarterly. Nothing here is measured
  in real time.
- **Gaps in the projection path.** Four countries lack 2028, 2029 and 2031 figures, so crossings
  involving them are only detected in years where both values exist.
- **The FX baseline is an approximation.** Six sample points is not the true annual average.

---

## Next, if you keep going

The top of the ROI table from the planning round: **provenance** and **PPP** are now done, and
**overtake radar** and the **calendar** are in. The next two worth building are the **weekly currency
drag digest** (the only feature that brings someone back on a Tuesday) and the **vintage tracker** —
archiving every IMF and national release into your own store, which is the one asset a competitor
cannot copy, because they cannot copy history they never saved.
