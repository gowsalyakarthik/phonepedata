📊 PhonePe Pulse Data Visualization Dashboard

This project is an interactive Streamlit dashboard that visualizes PhonePe Pulse transaction data with insights into transactions, users, insurance, and district/state-wise trends. It uses PostgreSQL as the backend database, Pandas for data processing, and Plotly for interactive visualizations.

🚀 Features

📈 Transaction Analytics

Year-wise & quarter-wise transaction amount and count

State-wise and district-wise comparisons

Insurance-related transactions visualization

🗺 Geospatial Insights

State and district-level transaction analysis

Interactive charts for transaction amount vs count

👥 User Metrics

User registration & activity tracking

Growth trends over time

🔎 Business Case Studies

Comparative analysis of business patterns across states

Key insights for financial inclusion and digital payment adoption

🎨 Interactive Visualizations

Built with Plotly (bar charts, line charts, maps)

Responsive UI with Streamlit

🛠️ Tech Stack

Frontend/UI: Streamlit

Visualization: Plotly Express

Database: PostgreSQL

Data Handling: Pandas

APIs: Python Requests

⚙️ Installation & Setup

Clone this repository:

git clone https://github.com/yourusername/phonepe-dashboard.git
cd phonepe-dashboard


Install dependencies:

pip install -r requirements.txt


Setup PostgreSQL Database:

Create a database phonepe

Import the dataset into PostgreSQL

Run the Streamlit App:

streamlit run phonepe.py

📂 Project Structure
📦 phonepe-dashboard
 ┣ 📜 phonepe.py             # Main Streamlit app
 ┣ 📜 requirements.txt       # Dependencies
 ┣ 📜 README.md              # Project description
 ┣ 📂 data/                  # Dataset (if any)
 ┣ 📂 scripts/               # Utility functions

📊 Sample Visuals

Transaction Trends by year and quarter

State-wise analysis of transactions

District-level insights into insurance and user growth

📌 Future Enhancements

✅ Add real-time API data updates

✅ Integrate Machine Learning for trend prediction

✅ Enhance UI with custom themes and navigation
