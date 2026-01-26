IPL Dashboard

A React application that displays IPL team details and match statistics with an intuitive and responsive user interface.

🚀 Features

Displays IPL teams list with logos

Shows latest match details for each team

Displays recent matches and match statistics

Dynamic routing for team-specific dashboards

Responsive layout for all screen sizes

🛠️ Tech Stack

React JS

JavaScript (ES6+)

HTML5

CSS3

React Router

📸 Application Preview

The dashboard provides an overview of IPL teams. Clicking on a team navigates to a detailed page showing the latest match and recent match history.

📂 Project Structure
src/
│── components/
│   ├── Home/
│   ├── TeamCard/
│   ├── TeamMatches/
│   ├── MatchCard/
│   ├── LatestMatch/
│── App.js
│── index.js
│── App.css

⚙️ Functionality Overview

Team data is fetched and rendered dynamically

React Router is used for navigation between team dashboards

Match data is displayed using reusable components

Conditional rendering ensures smooth UI loading and error handling

🧠 Key Concepts Used

React Router

Component reusability

Props and State

Conditional rendering

API data handling

Responsive design

▶️ How to Run Locally
git clone <repository-url>
cd ipl-dashboard
npm install
npm start

📌 Future Enhancements

Add points table view

Implement match filtering by season

Improve UI with animations

Cache API data for performance
