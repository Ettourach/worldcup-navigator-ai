# WorldCup Navigator AI Architecture

## System Architecture
WorldCup Navigator AI uses Google Cloud Agent Builder for orchestration and Gemini for reasoning. The agent calls specialized tools for match lookup, budgeting, itinerary creation, and MongoDB persistence through MCP.

Flow:
User -> Frontend -> Backend API -> Agent Builder + Gemini -> Tools -> MongoDB MCP -> Response

## Agent Workflow
1. The user submits team, budget, departure city, and preferences.
2. The backend sends the request to Agent Builder.
3. Gemini interprets the request and selects the required tool calls.
4. The match tool returns relevant fixtures and host cities.
5. The budget tool estimates total cost based on route and trip length.
6. The itinerary tool composes the final trip plan.
7. The MongoDB MCP tool saves the itinerary and enables later retrieval.
8. The backend returns a concise summary to the frontend.

## Tool Design
### Match Tool
Inputs:
- team
- date range or tournament stage

Outputs:
- match list
- host city
- kickoff time

### Budget Tool
Inputs:
- origin city
- host cities
- trip duration
- accommodation level
- food preference

Outputs:
- transport estimate
- hotel estimate
- food estimate
- total estimate
- budget fit status

### Itinerary Tool
Inputs:
- match schedule
- route options
- budget estimate
- user preferences

Outputs:
- day-by-day itinerary
- travel sequence
- booking reminders
- final trip summary

### MongoDB MCP Tool
Inputs:
- itinerary payload
- user or session identifier
- optional trip title

Outputs:
- saved itinerary id
- stored document
- retrieval result

## MongoDB Schema
Collection: itineraries

```json
{
  "_id": "ObjectId",
  "userId": "string",
  "tripTitle": "string",
  "favoriteTeam": "string",
  "departureCity": "string",
  "budget": 3500,
  "currency": "USD",
  "matches": [
    {
      "matchId": "string",
      "city": "string",
      "date": "2026-06-15",
      "kickoffTime": "18:00"
    }
  ],
  "route": [
    {
      "from": "string",
      "to": "string",
      "mode": "flight",
      "durationHours": 4.5
    }
  ],
  "costBreakdown": {
    "transport": 1200,
    "hotel": 1400,
    "food": 600,
    "total": 3200
  },
  "itinerary": [
    {
      "day": 1,
      "city": "string",
      "activities": ["string"]
    }
  ],
  "createdAt": "date",
  "updatedAt": "date"
}
```

## MCP Integration
MongoDB is accessed through MCP so the agent can read and write itineraries without embedding database logic into the conversation layer. This keeps the system modular, supports reuse across sessions, and makes trip retrieval simple.

## Frontend + Backend Structure
### Frontend
- Lightweight chat or form-based UI
- Inputs for team, budget, departure city, and preferences
- Results view for itinerary, route, and costs
- Saved trips panel for retrieval

### Backend
- API endpoint for user requests
- Agent Builder orchestration layer
- Tool adapters for schedule, budget, and itinerary logic
- MCP bridge for MongoDB persistence

## Deployment Plan
- Frontend on Vercel for fast hackathon delivery
- Backend API on Google Cloud or serverless functions
- Gemini and Agent Builder on Google Cloud
- MongoDB Atlas connected through MCP
- Optional logging and caching for demo stability

## Demo Focus
The 3-minute demo should show a fan entering a team and budget, the agent generating a multi-city itinerary, and the plan being saved and reopened from MongoDB.