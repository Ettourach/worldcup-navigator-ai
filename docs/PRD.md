# WorldCup Navigator AI PRD

## Overview
WorldCup Navigator AI is a hackathon project for the Google Cloud Rapid Agent Hackathon. It helps World Cup 2026 fans plan a complete multi-city trip around their team's matches using Gemini, Google Cloud Agent Builder, and MongoDB via MCP.

## Problem Statement
Planning a World Cup trip is fragmented. Fans need to search schedules, compare host cities, estimate costs, and coordinate travel across multiple destinations. Doing this manually is slow, confusing, and hard to adapt when budgets or match availability change.

## Solution
Build an AI travel agent that accepts a fan's favorite team, budget, and departure city, then generates a practical itinerary that includes match options, route planning, estimated costs, and saved trip plans.

## Target Users
- World Cup fans following one team across multiple cities
- Travelers who need a budget-aware itinerary fast
- Hackathon judges looking for a clear, useful AI agent demo

## User Story
As a fan, I want to enter my team, budget, and departure city so I can instantly get a realistic World Cup travel plan with matches, routes, costs, and a saved itinerary.

## Agent Workflow
1. Collect user inputs such as team, budget, departure city, and travel preferences.
2. Retrieve the selected team's World Cup match schedule.
3. Identify feasible match combinations and host cities.
4. Plan a multi-city travel route across those cities.
5. Estimate transport, hotel, and food costs.
6. Generate a day-by-day itinerary.
7. Save and retrieve the itinerary using MongoDB through MCP.

## Core Tools
- Match tool: gets match schedules for the selected team.
- Budget tool: estimates total trip cost and checks budget fit.
- Itinerary tool: builds the final travel plan and day-by-day schedule.
- MongoDB MCP tool: stores and loads itineraries for later access.

## MVP Features
- Team-based match schedule lookup
- Budget-aware travel planning
- Multi-city routing across host cities
- Cost estimates for transport, hotel, and food
- Save and retrieve plans from MongoDB
- Clean conversational flow for a 3-minute demo

## Success Criteria
- A user can generate a useful itinerary in one conversation.
- The agent returns schedule, route, and cost outputs reliably.
- Itineraries can be stored and retrieved through MongoDB MCP.
- The demo clearly shows value to non-technical judges.
- The product is polished enough for a strong Devpost submission.