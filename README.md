# FlashAlpha.Historical (.NET)

Official .NET SDK for the **FlashAlpha Historical API** — point-in-time
replay of the live analytics endpoints. Ask what GEX, gamma flip, VRP,
narrative, max pain, or the full stock summary looked like at any **minute
back to 2017-01-03**, in the same response shape as the live API.

> **Point-in-time replay since 2017.** Backtest dealer positioning (GEX, VRP,
> vanna/charm, max pain) at any minute since 2017-01-03, then trade the same
> endpoints live. No look-ahead, no training-serving skew. The Historical API
> starts at the **Growth tier** (the last 12 months); the **Alpha tier** covers
> the full archive since 2017.

```bash
dotnet add package FlashAlpha.Historical
```

.NET 8.0+. Same `X-Api-Key` you use for `lab.flashalpha.com`. Growth plan or
higher: Growth covers the last 12 months on the endpoints the Growth plan has
live; Alpha covers the full archive and the Alpha-only endpoints (VRP, advanced
volatility).

## Quickstart

```csharp
using FlashAlpha.Historical;

using var hx = new FlashAlphaHistoricalClient("YOUR_API_KEY");

// One snapshot — what dealer positioning looked like during the COVID crash
var snap = await hx.ExposureSummaryAsync("SPY", "2020-03-16T15:30:00");
Console.WriteLine(snap.GetProperty("regime").GetString());
// → "negative_gamma"
```

The `at` parameter accepts strings (`"2026-03-05T15:30:00"` or
`"2026-03-05"`) and `DateTime` overloads. A date-only `at` resolves to the
session close: 15:55 ET for exposure endpoints such as `gex`.

### Sample response

A GEX replay for AAPL, one expiry, at 11:30 ET on 2026-03-20:

```csharp
var gex = await hx.GexAsync("AAPL", "2026-03-20T11:30:00", expiration: "2026-03-27");
```

> Sample response, trimmed. Values are illustrative, not market data. Your key returns live numbers in the same shape.

```json
{
  "symbol": "AAPL",
  "underlying_price": 250.0,
  "as_of": "2026-03-20T11:30:00",
  "gamma_flip": 246.5,
  "gamma_flip_status": "available",
  "net_gex": 412500000,
  "net_gex_label": "positive",
  "strikes": [
    {
      "strike": 245.0,
      "call_gex": 38200000,
      "put_gex": -51700000,
      "net_gex": -13500000,
      "call_oi": 8400,
      "put_oi": 11300
    },
    {
      "strike": 250.0,
      "call_gex": 96400000,
      "put_gex": -42100000,
      "net_gex": 54300000,
      "call_oi": 21500,
      "put_oi": 9200
    },
    {
      "strike": 255.0,
      "call_gex": 71800000,
      "put_gex": -9600000,
      "net_gex": 62200000,
      "call_oi": 16900,
      "put_oi": 2300
    }
  ],
  "endpoint_version": "2026.12.04",
  "archive_as_of": {
    "equity_feed": "2026-03-20T15:30:00Z",
    "equity_options_feed": "2026-03-20T15:30:00Z",
    "oi_feed": "2026-03-19T20:00:00Z"
  }
}
```

The full response lists every strike of the expiry. `archive_as_of` shows when the
replayed rows were stored; see [Data provenance](#data-provenance-data_as_of) below.

## sell-window replay: what did it say on any session since 2018?

[sell-window](https://flashalpha.com/docs/lab-api-strategies-sell-window?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-dotnet&utm_content=sell-window) answers "should you sell options today?" every session for SPY, QQQ and IWM. Option sellers get wiped out on a few bad days. sell-window tells you which days to stay out, and on the days it says sell, it hands you the trades: which expiry, which strikes and how to exit. Every session, for SPY, QQQ and IWM. More than 5 million backtests led to this one endpoint.

This package replays the answer for any past session, strikes included, so you can check the backtest yourself or test your own rules on the same calls.

```csharp
using FlashAlpha.Historical;

using var hx = new FlashAlphaHistoricalClient("YOUR_API_KEY");
var answer = await hx.SellWindowTypedAsync("SPY", "2026-10-16T09:35:00");

foreach (var window in answer!.Windows!)
{
    Console.WriteLine($"{window.Expiry} {window.Action}"); // sell, skip or unavailable
    foreach (var trade in window.Candidates ?? new())
        Console.WriteLine($"  {trade.Structure} {trade.MidCredit} {trade.Exit}");
}
```

The backtests entered at 09:35 ET, so `at=<session>T09:35:00` returns the backtest's entry strikes. The session switches at the close, so an `at` after the close, including a date-only `at` (read as 16:00 ET), returns the answer for the next session. An `at` before the archive starts returns every window as `unavailable`. An `at` before the open can return candidates without legs, because no chain is available yet. A malformed or future `at` returns `400 invalid_at`.

From the live launch on, the action and trades match what the live endpoint answered at that time. Before it they are rebuilt from the archive with the same rules.

| Backtest, 2018 to 2026 | Following sell-window | Selling the same trades every day |
|---|---|---|
| Max drawdown at the same trade size | $255k | $959k |
| Worst month at the same trade size | -$171k | -$307k |
| Sharpe ratio | 0.76 | 0.61 |
| Total P&L at the same max drawdown | $3.55M | $2.32M |
| Worst day at the same max drawdown | -$258k | -$385k |

Cut the risk or earn more. Keep your trade size and the deepest drawdown falls 73%. Or size up about 3.8 times, until the deepest drawdown matches, and you earn 53% more. These are two separate choices, not one result.

**Plans:** Live answers need Basic or higher through November 2026, and Growth or higher from December 1, 2026. Backtesting past sessions needs Growth or higher: Growth covers the last 12 months, Alpha the full archive. For live answers, use [flashalpha-dotnet](https://github.com/FlashAlpha-lab/flashalpha-dotnet).

**Read more:** [API docs](https://flashalpha.com/docs/historical-sell-window?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-dotnet&utm_content=sell-window) | [trading guide](https://flashalpha.com/articles/complete-guide-trading-sell-window-spy-qqq-iwm?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-dotnet&utm_content=sell-window) | [every backtested trade](https://flashalpha.com/articles/sell-window-backtest-every-trade-2018-2026?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-dotnet&utm_content=sell-window) | [sell-window in depth](https://github.com/FlashAlpha-lab/flashalpha-historical-dotnet/blob/main/docs/sell-window.md) | [plans](https://flashalpha.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-dotnet&utm_content=sell-window) | [live forward test on Discord](https://discord.gg/UtH22J8df2)

*Backtest on SPY, QQQ and IWM, January 2018 to October 2026, at halfway fills and $1 per contract. At one contract set per signal, following it made $945,541 on 20,883 trades; selling every day made $2,321,150 on 56,975. At 3.76 times the contracts, both fell $958,924 at their deepest, and the worst month was -$642,135 against -$307,241. Past results do not guarantee future returns, and short options can lose more than the premium collected. The skip call applies to new trades, so it cannot protect open positions from a sudden shock. This is data, not investment advice.*

## Data provenance: `data_as_of`

Every successful response carries `data_as_of`, reporting when each upstream feed last
delivered to the node that answered, plus `endpoint_version` identifying the deployment
that produced it. Every endpoint on this replay service returns a JSON object, so unlike
the live SDK there is no bare-array case where the envelope is unavailable.

```csharp
var gex = await client.GexTypedAsync("SPY", "2024-03-15T14:30:00Z");

gex.ArchiveAsOf.EquityOptionsFeed;  // "2024-03-15T14:29:58.100Z"  the rows replayed
gex.ArchiveAsOf.OiFeed;             // "2024-03-14T20:00:00.000Z"  prior session's close
gex.DataAsOf.EquityOptionsFeed;     // null - a replay node consumes no live feed
gex.EndpointVersion;                // the deployment that answered
```

Every response model inherits `FlashAlphaResponse`, which carries `EndpointVersion`,
`DataAsOf` and `ArchiveAsOf`, so the envelope is a typed member on all of them rather
than a field the deserializer silently drops.

| Field | Feed | Expected cadence |
|---|---|---|
| `node` | Which node answered | Nodes hydrate independently |
| `equity_feed` | Equity and ETF spot quotes | seconds, during market hours |
| `equity_options_feed` | Equity and ETF option quotes | seconds, during market hours |
| `index_feed` | Index spot (SPX, RUT, VIX and the other index roots) | seconds, during market hours |
| `index_options_feed` | Index option quotes | seconds, during market hours |
| `futures_feed` | Futures prices | seconds, during the futures session |
| `futures_options_feed` | Futures option quotes | seconds, during the futures session |
| `flow_feed` | Classified options and stock trade tape | seconds, during market hours |
| `oi_feed` | Settled open interest | daily, dated to the prior 16:00 ET close |
| `macro_feed` | VIX, VVIX, SKEW, MOVE, SPX, Fear & Greed | minutes; reports its OLDEST component |

Historical responses carry a second object, `archive_as_of`, in the same shape: the
vintage of the archive rows actually replayed for the timestamp you requested. Its
every feed in `data_as_of` is `null`, because a replay node reads the archive and consumes no
live feed.

`archive_as_of` is what makes an archive gap detectable. Request a moment with no row
and the query returns the most recent earlier row; nothing else in the response
distinguishes the two. Point-in-time work should read it and drop or flag observations
whose inputs precede the requested instant by more than the study tolerates.

### How to read it

- **Check the feeds your call depends on.** A GEX call on an equity is answered from
  `equity_feed`, `equity_options_feed` and `oi_feed`. `futures_feed` being `null` in that
  response says nothing about the answer.
- **Compare against the cadence, not the clock.** `oi_feed` at the previous session's
  close is correct: settled open interest is published once per session, so on a Monday
  the newest figure that exists is Friday's. An options feed an hour behind during the
  regular session is not correct.
- **`null` means "not seen on this node", not "broken".** A node that has never been
  asked for a futures symbol has never opened that feed.
- **Spot and options are separate on purpose.** They arrive over different pipes and can
  fail independently.
- **It evidences feed activity, not per-contract freshness.** An illiquid strike may not
  have quoted for hours while its feed is healthy.
- **`data_as_of` is not `as_of`.** `as_of` is response-generation time or the newest
  contract in the payload, depending on the endpoint. `data_as_of` describes the feeds
  behind it.

Full reference: [response envelope docs](https://flashalpha.com/docs/lab-api-overview?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-dotnet&utm_content=data-provenance#response-envelope) and the
[methodology whitepaper](https://flashalpha.com/methodology?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-dotnet&utm_content=data-provenance#freshness-reporting).
## Backtesting

```csharp
using FlashAlpha.Historical;

using var hx = new FlashAlphaHistoricalClient(Environment.GetEnvironmentVariable("FLASHALPHA_API_KEY")!);

var bt = new Backtester(hx, Backtester.StockSummaryEndpoint, "SPY");

var results = await bt.RunAsync(
    Replay.IterDays(new(2024, 1, 2), new(2024, 3, 29)),
    (at, snap) => new
    {
        Vrp = snap.GetProperty("volatility").GetProperty("vrp").GetDouble(),
        Regime = snap.GetProperty("exposure").GetProperty("regime").GetString(),
    });

Console.WriteLine($"days replayed: {results.Count}");
```

### Minute-level

```csharp
await foreach (var step in Replay.RunAsync(
    hx, Backtester.ExposureSummaryEndpoint, "SPY",
    Replay.IterMinutes(new(2025, 1, 15), new(2025, 1, 15), stepMinutes: 15)))
{
    Console.WriteLine($"{step.At} {step.Response.GetProperty("regime").GetString()}");
}
```

## API surface

Every analytics method takes a required `at` string (or `DateTime` overload):

| Method | Endpoint |
|---|---|
| `TickersAsync(symbol?)` | `/v1/tickers` |
| `StockQuoteAsync(t, at)` | `/v1/stockquote/{t}` |
| `OptionQuoteAsync(t, at, expiry?, strike?, type?)` | `/v1/optionquote/{t}` |
| `SurfaceAsync(s, at)` | `/v1/surface/{s}` |
| `GexAsync(s, at, expiration?, minOi?)` | `/v1/exposure/gex/{s}` |
| `DexAsync(s, at, expiration?)` | `/v1/exposure/dex/{s}` |
| `VexAsync(s, at, expiration?)` | `/v1/exposure/vex/{s}` |
| `ChexAsync(s, at, expiration?)` | `/v1/exposure/chex/{s}` |
| `ExposureSummaryAsync(s, at)` | `/v1/exposure/summary/{s}` |
| `ExposureLevelsAsync(s, at)` | `/v1/exposure/levels/{s}` |
| `NarrativeAsync(s, at)` | `/v1/exposure/narrative/{s}` |
| `ZeroDteAsync(s, at, strikeRange?)` | `/v1/exposure/zero-dte/{s}` |
| `ExpiryImpactAsync(s, at, expiry?, limit?)` / `ExpiryImpactTypedAsync(s, at, expiry?, limit?)` | `/v1/exposure/expiry-impact/{s}` |
| `StrikeDependencyAsync(s, at, strike)` / `StrikeDependencyTypedAsync(s, at, strike)` | `/v1/exposure/strike-dependency/{s}` |
| `MaxPainAsync(s, at, expiration?)` | `/v1/maxpain/{s}` |
| `StockSummaryAsync(s, at)` | `/v1/stock/{s}/summary` |
| `VolatilityAsync(s, at)` | `/v1/volatility/{s}` |
| `AdvVolatilityAsync(s, at)` | `/v1/adv_volatility/{s}` |
| `VrpAsync(s, at)` | `/v1/vrp/{s}` |
| `SellWindowAsync(s, at)` / `SellWindowTypedAsync(s, at)` | `/v1/strategies/sell-window/{s}` |

### Expiry impact and strike dependency replay (SPY, QQQ)

Replay either calculation at any minute with `at`. A date-only `at` uses 15:55 ET.
Results are model reconstructions from archived quotes. Requires Growth or higher (Growth: the last 12 months; Alpha: the full archive).

```csharp
using FlashAlpha.Historical;
using FlashAlpha.Historical.Models;

using var hx = new FlashAlphaHistoricalClient("YOUR_API_KEY");

ExpiryImpactResponse? impact = await hx.ExpiryImpactTypedAsync("SPY", "2026-10-09T15:55:00", limit: 5);
Console.WriteLine(impact!.Impact!.RemovedGrossSharePct); // % of gross GEX in the excluded expiry
Console.WriteLine(impact.Impact.NetSignChanged);         // did the net sign flip without it?

StrikeDependencyResponse? level = await hx.StrikeDependencyTypedAsync("SPY", "2026-10-09T15:55:00", 670);
Console.WriteLine(level!.DominantExpiry);                // yyyy-MM-dd
Console.WriteLine(level.DominantExpirySharePct);
```

## Errors

```csharp
using FlashAlpha.Historical;

try {
    await hx.ExposureSummaryAsync("SPY", "2017-01-01");
}
catch (NoDataException) { /* outside coverage / inside gap */ }
catch (InvalidAtException) { /* 400 invalid_at */ }
catch (TierRestrictedException ex) {
    Console.WriteLine($"need {ex.RequiredPlan}, have {ex.CurrentPlan}");
}
```

| Exception | Status |
|---|---|
| `FlashAlphaHistoricalException` | base |
| `AuthenticationException` | 401 |
| `TierRestrictedException` | 403 — plan too low, or a date older than 12 months on Growth |
| `InvalidAtException` | 400 — bad `at` format |
| `NoDataException` | 404 — outside coverage / inside gap |
| `SymbolNotFoundException` | 404 — symbol not at this `at` |
| `NoCoverageException` | 404 — symbol not in historical dataset |
| `InsufficientDataException` | 404 — surface grid too sparse |
| `RateLimitException` | 429 |
| `ServerException` | 5xx |

## License

MIT

## Get access

The Historical API starts at the **Growth tier ($299/mo)**, which replays GEX and
aggregate vanna and charm exposure at any minute in the last 12 months. The
**Alpha tier ($1,499/mo)** adds VRP and the full archive, with SPY from 2017-01-03.

Quant teams, prop desks, and vol funds:
**[flashalpha.com/for-quant-teams](https://flashalpha.com/for-quant-teams?utm_source=github&utm_medium=readme&utm_campaign=repo-flashalpha-historical-dotnet)**
