# Project 

Kygfolio Manager

## Project Description:

The Kygfolio Manager is a full-stack web application that allows users to log in, view real-time stock prices, buy and sell shares, keep purchase history and manage a personal stock portfolio. 

It combines a Java/Spark backend with a modern, responsive HTML/CSS/JavaScript frontend to create a realistic stock trading simulation used for educational purposes at "Global Academy". The backend uses Yahoo Finance API for live stock data and persists portfolio data to a local JSON file for session-to-session continuity.

## Core Features & Functionality

| Feature                        | Description                                                                                   | Technology Used                                                                                   |
|-------------------------------|------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| **User Authentication**        | Hardcoded user `alice` / `secret`                                                             | Spark Java + `UUID.randomUUID()` + `ConcurrentHashMap<String,String>`                            |
| **Session Management**         | Secure cookie-based auth with 24-hour expiry                                                  | HTTP cookies (`authToken`, `username`) + `Max-Age=86400`                                          |
| **Token Validation**           | Server tracks valid tokens in memory                                                          | `ConcurrentHashMap` + token-to-username mapping                                                   |
| **Live Stock Prices**          | Real-time prices fetched directly from Yahoo Finance (no API key)                             | `HttpURLConnection` → `https://query1.finance.yahoo.com/v8/finance/chart/{symbol}` + Gson       |
| **Stock Information Lookup**   | Page with custom-styled dropdown of 8 popular stocks (AAPL, MSFT, etc.)                       | Vanilla JS + Custom CSS dropdown + `/stock/:symbol` endpoint                                     |
| **Buy / Add Stocks**           | Enter symbol + quantity → server auto-fetches price, name & exchange                         | `POST /api/stocks` + `Stock.fetchTodaysPrice()` + `Portfolio.addStock()`                          |
| **Sell Stocks (Partial/Full)** | Modal with +/− buttons, live profit/loss preview, confirm button                             | Vanilla JS modal + `POST /api/stocks/:symbol` (quantity update)                                   |
| **Cost Basis Tracking**        | Weighted average cost basis (total invested ÷ total shares)                                   | `Portfolio.costBasis` map + proportional reduction on sell  |
| **Profit/Loss Tracking**        | Real-time P/L per stock (current value - cost basis) and total portfolio P/L  | Portfolio.calculateProfitLoss() + live price updates + frontend rendering in holdings table  |
| **Purchase History**           | Timestamped transaction log, filterable by stock                                              | `Portfolio.Purchase` inner class + `/api/stocks/:symbol/history` + dynamic filter buttons        |
| **Portfolio Persistence**      | All holdings, cost basis, and history saved across server restarts                           | Gson + `portfolio_data.json` in `src/main/resources/data/` + `PortfolioPersistence.java`         |
| **Auto-Refresh Prices**        | Portfolio values update every 30 seconds without page reload                                  | `setInterval(fetchHoldingsAndRender, 30000)` + live Yahoo Finance calls                           |
| **Responsive Glassmorphism UI**| Pastel-brown theme with blur, animations, custom dropdowns, fully mobile-friendly            | Pure HTML5 + CSS3 (Flexbox/Grid, backdrop-filter, cubic-bezier transitions, no frameworks)      |
| **Custom Dropdown Components**| Beautiful, accessible, animated dropdowns without <select>                                    | Vanilla JS + data attributes + CSS `::before` SVG arrows                                          |
| **CORS Support**               | Allows frontend to run from any origin                                   | Spark `before()` filter with `Access-Control-Allow-Origin: *`                                    |
| **Logout**                     | Invalidates server-side token and redirects to login                                         | `POST /logout` → removes token from `validTokens` map                                             |


## User Flow

1. Open `http://localhost:8080/` → lands on `index.html` (cute cat + "Kygforlio" landing page)  
2. Click **Login** → `login.html`  
3. Enter `alice` / `secret` → server sets two cookies:  
   - `authToken=uuid...` (max-age 24 hours)  
   - `username=alice`  
4. Redirected to `welcome.html`  
5. From Welcome page choose:  
   **Stock Info** → `stock_app.html`  
   - Pick any of the 8 popular stocks from the custom dropdown  
   - Instantly see live price, company name, exchange, and **price when you bought it** (or “Not owned” if you don’t hold it yet)  

   **Portfolio** → `portfolio.html` (the main feature page)  
   - See full holdings table with live prices and values (auto-refreshes every 30 seconds)
   - Total portfolio profit/loss is displayed prominently at the top
   - **Add/Buy** a new stock: enter symbol + quantity → server fetches live price & details and adds it  
   - **Sell** any holding: click the sell button → modal opens → use +/− buttons or type quantity → see live profit/loss preview → confirm  
   - **View Purchase History**: expandable section below the holdings table  
     - Shows every single buy transaction with timestamp, quantity, price, and total cost  
     - Filter by “All Stocks” or click any symbol to see only that stock’s history 
     - Timestamps show relative time (“3 minutes ago”, etc.)  
6. All pages automatically redirect to login if cookies are missing/invalid  
7. Click **Logout** → token removed from server + cookies remain (but irrelevant)
8. All changes (buys, sells, history) are automatically saved to `portfolio_data.json` and survive server restarts.

## File Overview

| File                     | Purpose                                      |
|--------------------------|----------------------------------------------|
| `index.html`             | Landing page with cat GIF                    |
| `login.html`             | Login form + cookie-setting logic            |
| `welcome.html`           | Dashboard after login                        |
| `stock_app.html`         | Stock lookup page (8 popular stocks)         |
| `portfolio.html`         | Main portfolio management UI with profit/loss display and show purchase history|
| `Server.java`            | Spark routes, auth, API endpoints            |
| `Portfolio.java`         | Core business logic + cost basis             |
| `PortfolioPersistence.java` | Save/load JSON persistence                |
| `Stock.java`             | Model + Yahoo Finance price fetching         |

## Target Use Case

* High school / university Java + Web Development courses
* FinTech / stock market education projects

## Deployment – Docker + Render.com (One-Click Live Demo)

Our stock portfolio app is now fully containerized and deployed with Docker!  
Anyone can run it locally in 5 seconds or see the live version online.

### Live Demo (Always Up-to-Date)
https://kygfolio.onrender.com/

Login: `alice` / `secret`






