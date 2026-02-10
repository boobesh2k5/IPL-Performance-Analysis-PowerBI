📊 IPL Performance Analysis Dashboard (2008–2025)

Created by M Boobeshwaran

📷 Dashboard Preview

Main Report View
![IPL Dashboard Report View](screenshots/Report%20View.png)

📌 Project Overview

This project is a comprehensive and interactive **Power BI dashboard** designed to analyze **team and player performance in the Indian Premier League (IPL)** across seasons from **2008 to 2025**.

The dashboard enables users to select any season using slicers and instantly explore tournament insights through **dynamically calculated KPIs, advanced DAX measures, and interactive visuals**. The solution focuses on accuracy, automation, and clean analytical presentation aligned with real-world business reporting standards.

🎯 Business Objective

The primary objective of this project is to:
- Enable **season-wise IPL analysis**
- Provide **quick, data-driven insights** for teams and players
- Automate complex calculations such as **points table, cap holders, and match outcomes**
- Present insights in a **clear, interactive, and professional dashboard**


📈 Key Features & Insights

🔹 Season-Level Analysis
- Select any IPL season (2008–2025) using a slicer
- View **Winner** and **Runner-Up** teams
- Dynamically rendered **team logos** based on selected season



🔹 Player Performance Analytics

🟠 Orange Cap (Top Run Scorer)
- Player name
- Total runs scored in the season
- Team represented
- Dynamically rendered player image

🟣 Purple Cap (Top Wicket Taker)
- Player name
- Total wickets taken
- Team represented
- Dynamically rendered player image

🔹 Batting Milestones
- Top player by:
  - Total Fours
  - Total Sixes
  - Centuries
  - Half-Centuries
- Player name, team name, and dynamic player image
🔹 Season KPIs
- Total Matches Played
- Total Teams Participated
- Total Venues Used
- Total Fours
- Total Sixes
- Total Centuries
- Total Half-Centuries

All KPIs update dynamically based on the selected season.


🏏 Dynamic Points Table

A fully automated **Points Table** calculated using official IPL rules, including:

- Team Logo (dynamic)
- Team Name
- Matches Played
- Matches Won
- Matches Lost
- No Result
- Tie
- Total Points  

📌 Points Calculation Logic : Total Points = (Wins × 2) + (Ties × 1) + (No Results × 1)


Advanced DAX logic is used to handle:
- Role-playing dimensions (Team1, Team2, Match Winner)
- USERELATIONSHIP-based calculations
- Accurate aggregation without duplication

🧠 Technical Highlights

- Advanced **DAX calculations** using:
  - `CALCULATE`, `FILTER`, `SUMMARIZE`, `MAXX`
  - Role-playing dimensions
  - Conditional logic for wins, losses, ties, and no results
- Dynamic image rendering using **HTML Content Visual**
- Optimized **data model** with fact and dimension tables
- Controlled interactivity:
  - Slicers enabled for exploration
  - Filters and unwanted interactions locked for view-only experience



🛠 Tools & Technologies Used

- **Power BI Desktop**
- **DAX (Data Analysis Expressions)**
- **Power Query**
- **Microsoft Excel**
- **CSV Files**
- **HTML Content Visual**
- **Data Modeling (Star Schema & Role-Playing Dimensions)**



📂 Dataset Information

- `ball_by_ball_data.csv` – Ball-level match data
- `ipl_matches_data.csv` – Match-level details
- `teams_data.csv` – Team master data
- `players-data-updated.csv` – Player details and images


📌 Usage Note

Due to Power BI tenant restrictions, the report is shared as a **local Power BI project**.  
This repository contains:
- Complete dataset
- Power BI report file
- DAX logic
- Documentation for portfolio and learning purposes



👤 Author

Created by M Boobeshwaran**  
Aspiring Data Analyst | Power BI | DAX | Data Visualization

Created by M Boobeshwaran**

