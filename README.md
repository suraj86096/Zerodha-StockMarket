# Zerodha StockMarket Clone

A full-stack stock trading dashboard inspired by Zerodha's Kite platform, built using the MERN stack (MongoDB, Express, React, Node.js). The application replicates the core trading experience — a watchlist, a summary dashboard, and order/holdings views — with a clean, responsive UI.

## Features

- 📊 **Dashboard** — Overview of portfolio holdings, funds, and market summary
- 📈 **Watchlist** — Track selected stocks with live-style price data
- 🧾 **Orders & Holdings** — View current holdings and order history
- 💻 **Responsive UI** — Built with React for a smooth, desktop-first trading experience
- 🔗 **REST API backend** — Node.js/Express server handling data and business logic
- 🗄️ **MongoDB** — Persistent storage for user holdings, orders, and watchlist data

## Tech Stack

**Frontend**
- React.js
- CSS / Component-based styling

**Backend**
- Node.js
- Express.js

**Database**
- MongoDB (Mongoose ODM)

## Project Structure

```
Zerodha-StockMarket/
├── backend/       # Express server, REST API routes, MongoDB models
├── frontend/       # React app - main trading UI
├── dashboard/      # React app - dashboard/summary view
└── README.md
```

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- MongoDB (local instance or MongoDB Atlas connection string)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/suraj86096/Zerodha-StockMarket.git
   cd Zerodha-StockMarket
   ```

2. **Set up the backend**
   ```bash
   cd backend
   npm install
   ```
   Create a `.env` file in the `backend` folder:
   ```
   PORT=3002
   MONGO_URL=your_mongodb_connection_string
   ```
   Start the backend server:
   ```bash
   npm start
   ```

3. **Set up the frontend**
   ```bash
   cd ../frontend
   npm install
   npm start
   ```

4. **Set up the dashboard**
   ```bash
   cd ../dashboard
   npm install
   npm start
   ```

The app should now be running with the backend on `http://localhost:3002` and the frontend/dashboard on their respective React dev ports (typically `3000` and `3001`).

## Future Improvements

- Integrate real-time stock price data via a live market API
- Add user authentication and multi-user support
- Add buy/sell order simulation with portfolio P&L tracking
- Deploy to a cloud platform (Render/Vercel/Netlify + MongoDB Atlas)

## Author

**Suraj Patel**
[GitHub](https://github.com/suraj86096) · [LinkedIn](https://www.linkedin.com/in/suraj-developer/)
-**Pawan Kumar**
