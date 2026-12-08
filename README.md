# Live GDP

Live GDP is a self-contained dashboard covering 56 economies. It combines IMF World Economic Outlook (WEO) estimates with exchange rates, and shows how nominal-dollar rankings, currency movements, and forecast revisions relate to one another. Detailed projection paths and vintage comparisons are available for ten economies.

The dashboard is a modelled visualization. Its counter spreads an annual estimate evenly through the year; it does not measure economic output second by second.

## Run it

Open `index.html` in a modern browser. The site has no build step, server, package installation, or runtime dependency. It requests current exchange rates from the Frankfurter API, which distributes ECB reference rates. If the request fails, the page uses the exchange rates baked into the data and labels them as cached.

## What the dashboard includes

- An annual-output counter for the world and ten economies, with spot-rate and IMF-vintage valuation modes.
- A country table with nominal GDP, real growth, nominal-dollar change, GDP per capita, exchange-rate effect, and PPP comparison.
- A growth decomposition that separates real growth from the combined contribution of prices and currency.
- A radar of crossings detected in the published 2026–2031 IMF projection paths, plus a pairwise comparison chart.
- Projection fan charts for the ten economies, based on revisions to the 2026 estimate across three IMF WEO editions.
- A release calendar with dated events and undated expected windows, and a recap of changes between April and October 2026 WEO estimates.
- A provenance and freshness panel listing source series, vintage, date, and status.
- A multicolor annual nominal-GDP-additions chart for the ten largest economies, using World Bank current-US-dollar history through 2025 and the IMF 2026 estimate.
- Head-to-head line charts and projection charts extending complete IMF paths through 2050 using a clearly marked nominal-dollar CAGR scenario after 2031.

## Data and units

Country values and paths are stored in billions of US dollars, except GDP per capita (US dollars) and PPP GDP (billions of international dollars). The data are hard-coded in the `DATA` object near the top of the script in `index.html`. The release schedule is in the `CALENDAR` array.

The WEO vintage is October 2026. The site uses nominal GDP (`NGDPD`), real GDP growth (`NGDP_RPCH`), GDP per capita (`NGDPDPC`), and PPP GDP (`PPPGDP`). Projection paths are only present where this data set contains a published number; missing values are kept as `null` and are not interpolated.

The `DATA.countries` block records 56 economies. Deep projections and three-vintage comparisons are available for ten. The annual additions chart embeds World Bank GDP (current US$) history for those same ten economies for 2000–2025; 2026 is the IMF WEO estimate. The chart displays changes in nominal current dollars, which include inflation and exchange-rate effects and are not real GDP growth.

## Calculation notes

The spot-valued annual estimate adjusts IMF nominal GDP using the ratio of the baked FX baseline to the latest fetched FX rate:

```text
spot GDP = IMF GDP × (baseline local-currency-per-USD rate / current local-currency-per-USD rate)
FX effect = baseline rate / current rate − 1
counter = spot GDP × elapsed fraction of the calendar year
projection half-width at horizon k = historical half-range × √(k / 5)
```

The baseline is an approximation derived from six ECB observations during 2026, not the IMF's exact annual average conversion rate. Live FX rates are not available for every currency. For countries with no usable rate, the interface cannot make the same spot-rate adjustment.

PPP is a separate purchasing-power valuation, not a currency conversion. Its multiple compares PPP GDP with nominal GDP.

The projection band is an illustrative historical revision range, not a statistical confidence interval or probability forecast. It uses the spread of the same 2026 estimate across April 2021, April 2026, and October 2026 WEO editions, then narrows that range toward the present using a square-root rule.

For complete 2026–2031 projection paths, the dashboard extends the 2031 value to 2050 at the path's nominal-dollar CAGR over 2026–2031. These mechanical trend scenarios are not IMF forecasts. Incomplete paths are not extended, and missing published years break crossing comparisons. The historical-revision band ends at 2031 and is not applied to scenario years.

## Calendar and sources

The calendar combines selected release schedules from the US Bureau of Economic Analysis (BEA), Eurostat, and India's Ministry of Statistics and Programme Implementation (MoSPI), along with expected windows where dates are not published. Calendar entries are maintained in the source file and should be checked against the issuing agency before relying on them.

Primary data sources:

- [IMF World Economic Outlook database](https://data.imf.org/Datasets/WEO)
- [World Bank World Development Indicators: GDP (current US$), NY.GDP.MKTP.CD](https://data.worldbank.org/indicator/NY.GDP.MKTP.CD)
- [European Central Bank reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html), accessed through the [Frankfurter API](https://frankfurter.dev/)
- [US Bureau of Economic Analysis](https://www.bea.gov/news/schedule)
- [Eurostat release calendar](https://ec.europa.eu/eurostat/news/release-calendar)
- [MoSPI](https://www.mospi.gov.in/)

## Limitations

- GDP is reported periodically, not continuously. The counter is a time-based interpolation of an annual figure; it does not represent measured output at that instant.
- Output is spread evenly over the calendar year, so seasonal patterns are omitted.
- The IMF series are calendar-year estimates and projections; national fiscal-year conventions may differ.
- Nominal GDP in US dollars changes with exchange rates and prices as well as real output. A ranking change does not by itself mean real production changed by the same amount.
- The FX baseline is approximated from six observations, and live FX availability varies by currency.
- Forecasts and historical estimates can be revised. The WEO vintage is October 2026, so the figures may become stale as new releases appear.
- Some projection paths have gaps. Crossings are only evaluated at years where both economies have published values.
- Scenario paths hold the 2026–2031 nominal-dollar CAGR constant for nearly two decades. Small differences in that assumed rate compound substantially, so 2050 comparisons are illustrative and highly assumption-sensitive.
- The projection fan chart is a modelling choice based on a very small number of vintages; it should be read as a visual indication of past revision spread, not a calibrated uncertainty range.

## Updating the site

Edit `DATA` to update GDP values, rates, paths, and vintages. Edit `CALENDAR` to update event dates. Preserve `null` for unpublished projection values rather than filling gaps with interpolations unless the interface and methodology are deliberately changed. Update the source notes, vintage date, cached FX date, and footer build stamp whenever the underlying data changes.

## Deployment

Because the project is a static HTML page, it can be hosted on any static hosting service that serves `index.html` (for example, GitHub Pages, Cloudflare Pages, or Netlify). No server-side component is included.
