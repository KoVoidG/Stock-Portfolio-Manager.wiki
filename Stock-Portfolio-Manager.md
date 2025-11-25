# Project 

Global Academy Stock Portfolio Manager

## Project Description:

The Stock Portfolio Manager is a full-stack web application that allows users to log in, view real-time stock prices, buy and sell shares, and manage a personal stock portfolio. 

It combines a Java/Spark backend with a modern, responsive HTML/CSS/JavaScript frontend to create a realistic stock trading simulation used for educational purposes at "Global Academy".

## Core Features & Functionality

| Features       | Description    | Technology Used       |
|----------------|----------------|----------------|
| User Authentication   | Secure login system (username: alice, password: secret) with session persistence via localStorage   | Spark Java + JSON + localStorage   |
| Stock Information Lookup   | View current price, company name, and exchange for any supported stock (AAPL, TSLA, NVDA, etc.)   | /stock/:symbol REST endpoint  |
| Buy & Add Stocks  | Add any quantity of shares to user's portfolio at the current live market price  | POST /api/stocks   |
| Portfolio Management  | See all user's holdings with: symbol, company, quantity, current price, total value  | GET /api/stocks + live price refresh   |
| Sell Stocks  | Remove ("sell all") any stock from user's portfolio with one click  | Auto-refresh every 30 seconds   |
| Responsive & Beautiful UI  | Modern glassmorphism design with animations, mobile-friendly layout, and intuitive navigation  | Pure HTML/CSS/JS (no frameworks)   |
| Pre-loaded Popular Stocks  | Comes with 8 major tech stocks (Apple, Tesla, Nvidia, etc.) ready to explore  | Hardcoded in server on startup   |
| CORS Enabled  | Fully accessible from any browser, works locally or deployed  | Spark CORS headers  |


## User Flow

1. User visits the login page (index.html) with the Global Academy logo
2. Clicks Login → enters alice / secret
3. Redirected to Welcome dashboard (welcome.html)
4. User Can choose:
   * Stock Info → Pick a stock (e.g., TSLA) and see stock price and details
   * My Portfolio → Buy shares, watch value grow/shrink with market, sell holdings
5. Logout returns user to login screen

## Target Use Case

* High school / university Java + Web Development courses
* FinTech / stock market education projects







