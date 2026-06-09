# WorldCup Navigator AI — Agent Blueprint

## Purpose
This document defines the agent's execution logic and decision-making (the "brain") used by WorldCup Navigator AI. It is not a product spec; it describes how the autonomous, tool-using agent interprets inputs, selects tools, chains reasoning, and executes actions.

## Tool Registry
- `match_tool`
  - Purpose: Retrieve a team's World Cup matches and host cities.
  - Inputs: `team`, optional `dateRange` or `stage`.
  - Outputs: `matches[]` (matchId, date, city, kickoff)

- `budget_tool`
  - Purpose: Estimate costs across transport, hotel, and food.
  - Inputs: `originCity`, `cities[]`, `tripDurationDays`, `accommodationLevel`, `currency`.
  - Outputs: `{ transport, hotel, food, total, fitsBudget: bool }`

- `itinerary_tool`
  - Purpose: Produce a day-by-day travel plan covering selected matches.
  - Inputs: `matches[]`, `route[]`, `costBreakdown`, `preferences`.
  - Outputs: `itinerary[]` (day, city, activities, timings), `summary`

- `mongo_mcp_tool`
  - Purpose: Persist and retrieve itineraries via MongoDB MCP.
  - Inputs: `payload` (itinerary document), `userId` or `sessionId`, `action` (`save`|`load`|`update`).
  - Outputs: `{ id, status }` or stored document on `load`.

## Agent Reasoning Loop
1. Parse and normalize user input (team, budget, origin, preferences).
2. Validate required fields; if missing, request minimal clarification.
3. Call `match_tool` with `team` and relevant date range.
4. Receive `matches[]`; filter and score feasible match combinations.
5. For candidate city sequences, call `budget_tool` to get cost estimates.
6. If `fitsBudget` is false for all candidates, propose cheaper options or ask to increase budget.
7. Choose best candidate based on match priority, cost, and travel feasibility.
8. Build `route[]` (city order, transport mode) and call `itinerary_tool`.
9. Receive `itinerary[]` and `summary`; run lightweight validation (date conflicts, transit time).
10. Call `mongo_mcp_tool` with `action=save` to persist the itinerary.
11. Return final structured response (itinerary + cost breakdown + saved id) to the caller.
12. If user requests edits, loop starting at step 1 using loaded itinerary as context.

Notes:
- The agent may interleave steps 4–8: it can iterate match filtering → budget checks → itinerary drafts until constraints are satisfied.
- Each tool call is treated as a deterministic action with explicit inputs/outputs; reasoning combines tool results.

## Execution Flow Example
User: "Plan my World Cup trip for Morocco with $2500 budget from Rabat"

1. Normalize input: `{ team: "Morocco", budget: 2500, origin: "Rabat" }`.
2. `match_tool(team=Morocco)` → returns Morocco's fixtures: 3 matches in cities A, B, C with dates.
3. Generate candidate sequences: [A→B→C], [A→C], [B→C] (respecting match dates).
4. For each sequence, call `budget_tool(origin=Rabat, cities=[...], tripDurationDays=calculated)`.
   - Sequence 1 → budget_tool returns `{ total: 4200, fitsBudget: false }`.
   - Sequence 2 → `{ total: 2600, fitsBudget: false }`.
   - Sequence 3 → `{ total: 1800, fitsBudget: true }`.
5. Select Sequence 3 (fits budget). Build `route[]` connecting Rabat → cityB → cityC → return.
6. Call `itinerary_tool(matches=[selected], route=route[], costBreakdown=...)` → returns day-by-day plan.
7. Run validations (no date conflicts, transit time feasible).
8. Call `mongo_mcp_tool(action=save, payload=itineraryDoc)` → returns `{ id: "abc123" }`.
9. Return final result to user: compact itinerary, cost breakdown, and saved id `abc123`.

## Design Principles
- Agent-first, tool-driven: the agent orchestrates tools; tools encapsulate external data and actions.
- Multi-step reasoning: complex tasks are decomposed into tool calls with explicit handoffs.
- Actionable outputs: generate concrete, bookable steps (city transitions, dates, cost totals).
- Persistence by MCP: all final itineraries must be saved via `mongo_mcp_tool` for retrieval and edits.
- Fail-fast and clarify: if essential data or constraints are missing, request the minimum clarification.

## Success Criteria
- Executes multiple tools per request (match + budget + itinerary + persistence).
- Produces a full day-by-day itinerary and cost breakdown in one complete run.
- Persists the itinerary via MongoDB MCP and returns a persistent id.
- Handles simple edits and re-planning within the same session.


---
Generated for the Google Cloud Rapid Agent Hackathon — concise execution blueprint for demo and implementation.