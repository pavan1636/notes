# CONCEPT 001 — What is Frontend?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Frontend is everything the USER SEES and CLICKS on a website.
In our project: React.js

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a restaurant:
  Frontend = The dining room
  - What customers see (tables, menu, decor)
  - Where customers sit and interact
  - But food is NOT made here

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. Frontend runs INSIDE the browser (Chrome, Firefox) — NOT on a server
2. Frontend has NO permanent memory — data is lost on page refresh
3. Frontend must ASK the backend for data through API calls

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. User opens http://localhost:5173 in browser
  2. Browser downloads the React JavaScript files from the server
  3. Browser RUNS those JavaScript files locally
  4. React builds the visual interface on screen
  5. When user clicks a button, React sends a request to the backend

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  YOUR COMPUTER
  ┌──────────────────────────────────┐
  │  BROWSER (Chrome)                │
  │                                  │
  │  ┌──────────────────────────┐    │
  │  │  React App               │    │
  │  │  (downloaded and running │    │
  │  │   inside your browser)   │    │
  │  │                          │    │
  │  │  Shows: Dashboard        │    │
  │  │  Shows: Charts           │    │
  │  │  Shows: Buttons          │    │
  │  └──────────────────────────┘    │
  └──────────────────────────────────┘
  ↕ Sends/receives data via API
  Backend Server (separate)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: tracksphere/frontend/
  Technology:    React.js + Vite
  Port:          5173
  Shows:         Health dashboard, charts, badges, AI chat

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"Frontend is the client-side layer of an application.
It runs in the user's web browser and handles the user interface.
In our project we use React.js which is served by Vite on port 5173.
The frontend has no direct database access — it communicates with
the backend through REST API calls to fetch or save data."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Thinking frontend stores data permanently
✅ Frontend only displays data. All storage happens in the database.
