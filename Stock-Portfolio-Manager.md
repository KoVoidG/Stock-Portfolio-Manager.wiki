# Project 

Global Academy Stock Portfolio Manager

## Project Description:

The Stock Portfolio Manager is a full-stack web application that allows users to log in, view real-time stock prices, buy and sell shares, and manage a personal stock portfolio. 

It combines a Java/Spark backend with a modern, responsive HTML/CSS/JavaScript frontend to create a realistic stock trading simulation used for educational purposes at "Global Academy". The backend uses Yahoo Finance API for live stock data and persists portfolio data to a local JSON file for session-to-session continuity.

## Core Features & Functionality

| Features       | Description    | Technology Used       |
|----------------|----------------|----------------|
| **User Authentication**          | Hardcoded login (`alice` / `secret`). Server generates a 24-hour UUID token on successful login.                  | Spark Java + UUID + ConcurrentHashMap                 |
| **Token-Based Authorization**    | All protected pages receive `?token=...&username=...` in the URL. Server validates token on every request.       | URL query parameters (no cookies, no sessions)        |
| **Live Stock Prices**            | Real-time prices fetched directly from Yahoo Finance (no API key required) for any valid symbol.                 | `Stock.fetchTodaysPrice()` + HttpURLConnection + Gson |
| **Stock Information Lookup**     | Dedicated page with dropdown of 8 popular stocks. Shows company name, exchange, current price, price when bought (if owned), and owner username. | `/stock/:symbol` endpoint + vanilla JS + localStorage |
| **Buy / Add Stocks**             | Enter symbol + quantity → server automatically fetches live price, company name & exchange and adds to portfolio. | `POST /api/stocks` + Yahoo Finance lookup             |
| **Portfolio Management**         | Full view of holdings: symbol, company, quantity, bought price, live price, total value per stock + grand total. | `GET /api/stocks` + live price refresh                |
| **Sell Stocks (Partial or Full)**| Modern modal with +/− quantity buttons, live sale summary, and confirm button. Supports selling any amount.     | `POST /api/stocks/:symbol` (update) or `/delete`      |
| **Portfolio Persistence**        | All changes automatically saved to `portfolio_data.json`. Portfolio loads on server startup – survives restarts. | Gson + File I/O (`PortfolioPersistence.java`)      |
| **Auto-Refresh**                 | Portfolio page refreshes prices and values every 30 seconds without reloading the page.                         | `setInterval(..., 30000)` in portfolio.html           |
| **Responsive Glassmorphism UI**  | Beautiful modern design with blur effects, modals, animations, and fully mobile-friendly layout.                 | Pure HTML5 + CSS3 (no frameworks)                     |
| **Popular Stocks Dropdown**      | 8 major tech stocks pre-listed for instant exploration (AAPL, MSFT, GOOGL, AMZN, TSLA, META, NFLX, NVDA).       | Hardcoded in `stock_app.html`                         |
| **CORS Enabled**                 | Works from any origin – perfect for local development or deployment.                                            | Spark CORS headers (`Access-Control-Allow-Origin: *`) |


## User Flow

1. User visits the login page (index.html) with the Global Academy logo and a "Login" button.
2. Clicks Login → enters alice / secret
3. Redirected to Welcome dashboard (welcome.html) with token and username in query params.
4. User Can choose:
   * Stock Info → Redirect to stock_app.html: Pick a stock from dropdown (e.g., TSLA) and fetch/view details (company, symbol, exchange,    current price, bought price if owned, owner username).
   * My Portfolio → Redirect to portfolio.html: Add new stocks (symbol + quantity, auto-fetches details), view holdings table (with live prices), sell via modal (select quantity, view summary, confirm).
5. Back buttons return to welcome.html; Logout returns user to login.html (tokens are not cleared, but navigation resets).

## Target Use Case

* High school / university Java + Web Development courses
* FinTech / stock market education projects







