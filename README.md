# Regional Road Express Transit JSON Analysis

## 📌 Project Abstract
Regional Road Express Transit JSON Analysis is a MERN-stack web application designed to analyze route-wise financial data. Users can upload JSON files containing revenue and expense data to instantly generate profit/loss reports, identify best/worst performing routes, and visualize data through interactive charts.

## 🚀 Features
- **File Upload:** Secure interface to upload JSON datasets.
- **Automated Analysis:** instantly calculates Profit or Loss for every route.
- **Data Persistence:** Automatically stores uploaded historical data in the backend.
- **Visualization:** Interactive Bar Charts for Revenue vs. Expense and Net Profit/Loss.
- **Smart Insights:** Highlights the "Most Profitable" and "Highest Loss" routes.
- **Responsive UI:** Clean, modern interface styled with CSS.

## 🛠 Tech Stack
- **Frontend:** React.js, Vite, Recharts, Axios
- **Backend:** Node.js, Express.js, Multer, File System (FS)
- **Styling:** Custom CSS
- **Data Format:** JSON

## 📂 Project Structure
```text
RoadExpressAnalysis/
├── backend/
│   ├── uploads/         # Stores the uploaded JSON files history
│   ├── server.js        # Main API logic and processing
│   └── package.json     # Backend dependencies
├── frontend/
│   ├── src/
│   │   ├── App.jsx      # Main Frontend UI logic
│   │   ├── App.css      # Styling
│   └── package.json     # Frontend dependencies
└── README.md
Username:admin
password:1234