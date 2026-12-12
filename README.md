# Free Algo Trading App for Angel One

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Broker: Angel One](https://img.shields.io/badge/Broker-Angel%20One-orange.svg)

Create rule-based equity and options bots, configure their risk settings, and monitor their activity in one workspace. The app integrates with Angel One broker and SmartStream services; broker access and market-data availability depend on your account and configuration.

The project is MIT-licensed and can be self-hosted. Angel One brokerage, exchange charges, taxes, and hosting costs are separate.

> **Risk warning:** Trading involves risk, including the possible loss of capital. Paper or historical results do not guarantee future performance. Review bot settings and broker configuration before enabling live trading.

## Features

- **Three strategy layers:** Configure Action, Trend, and Trend Strength independently, with candle intervals from 30 seconds to 30 minutes.
- **Visual rule builder:** Combine technical indicators and rule operators to define entry and exit conditions.
- **Equity and options bots:** Build equity bots or configure options contracts and expiries when available.
- **Risk and order controls:** Set order type, quantity, stop loss, profit target, execution frequency, and trailing-profit behavior.
- **Paper and live workflows:** Observe a bot in paper mode or activate it for live trading with a configured broker account.
- **Symbol search and watchlists:** Find available instruments and manage a personal watchlist.
- **Bot monitoring:** Review status, position, LTP, P&L, and status history.
- **Execution visibility:** Inspect per-minute execution snapshots, including each layer's interval, rule outcomes, and indicator values.
- **Configuration import and tutorials:** Import supported bot JSON and use the in-app tutorial to learn the workflow.
- **Angel One integration:** Connect broker functionality and market-feed subscriptions through the backend integration.

## Why this app stands out

No trading platform is best for every trader. This app is designed for people who want a self-hostable, configurable workflow:

1. **Keep signals distinct.** Use separate Action, Trend, and Trend Strength intervals instead of forcing every rule onto one timeframe.
2. **Go from setup to monitoring in one place.** Configure symbols, rules, order settings, and bots, then review their recorded behavior in the same application.
3. **Make risk settings explicit.** Quantity, stop loss, and profit target are visible as part of bot configuration.
4. **Try paper mode first.** Review how a bot behaves before deciding whether to enable live trading.
5. **See the reasoning behind evaluations.** Recorded layer results include intervals, rule status, and indicator values to support review and debugging.
6. **Use an open license.** The MIT license permits reuse and modification subject to its terms.

## Technology

- **Backend:** Java 21, Spring Boot, Spring WebFlux, R2DBC, and SQLite
- **Frontend:** React, Material UI, and Redux
- **Broker integration:** Angel One SmartAPI and SmartStream

The backend and frontend are maintained in separate repositories. For local development, check them out side-by-side:

```text
workspace/
  antalgo/       # backend
  antalgo-ui/    # frontend
```

## Development setup

### Requirements

- JDK 21
- Node.js and npm
- Angel One account and broker configuration for broker-connected features

### Start the backend

From the backend repository:

```powershell
# Windows PowerShell
.\mvnw.cmd spring-boot:run
```

On macOS or Linux:

```bash
./mvnw spring-boot:run
```

### Start the frontend

From the UI repository:

```bash
npm ci
npm start
```

The frontend defaults to the current host on port `8081` for the API. Set `REACT_APP_API_URL` if the backend is hosted elsewhere. Keep broker credentials, authentication secrets, and other private configuration out of public commits.

To build frontend assets for the backend, run `npm run build` in the UI repository. With the repositories side-by-side, the build script places production assets in the backend's static resources directory.

## Known development limitations

- The backend `executeBacktest` endpoint currently returns placeholder data. Do not use the Backtest page as evidence of verified historical performance until the endpoint is implemented and validated.
- The current SBIN market-feed implementation replays historical ticks from a local CSV and excludes SBIN from live SmartStream subscriptions. Change this development behavior before expecting live SBI prices.
- Live trading may place real orders. Broker fees, taxes, network conditions, and execution quality are outside the application's control.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).

## Support

For setup questions or bug reports, open an issue in the GitHub repository.
