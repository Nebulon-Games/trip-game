# Trip Game - Design Brief

## Concept
A map-based strategy game where the player must find the fastest and/or cheapest way to get from one location to another on the planet. Each challenge has its own story/narrative.

## Core Gameplay
1. Player receives a challenge with a story (e.g., courier delivery, race, aid mission, smuggler run)
2. They see a stylized world map with their start and end points
3. They choose from 3-4 route options, each combining different transport modes (flight, train, boat, bus, car)
4. Each option shows trade-offs (cost vs time vs distance)
5. Player picks a route → a ~20-30 second animated trip plays out
6. Live metrics display during the trip: cost ticker, distance odometer, time clock
7. Score calculated from multiple axes

## Visual Style
- Stylized/illustrated world map (NOT Google Maps)
- Soft, warm aesthetic — watercolor or hand-drawn feel
- Animated route lines with vehicle icons
- Clean, modern UI for metrics and scoring

## Scoring Axes
- ⏱️ Time
- 💰 Cost
- 🌍 Distance/Miles
- 🌱 Carbon Footprint (optional)
- Different challenges weight these differently

## Story Types (each challenge gets one)
1. **Courier** — "Deliver this rare artifact from Cairo to São Paulo"
2. **Race** — "Beat the clock: London to Tokyo in under 24 hours"
3. **Aid Worker** — "Medical supplies needed in Nairobi, budget: $2000"
4. **Smuggler** (lighthearted) — "Get these exotic spices from Mumbai to Paris without breaking the bank"
5. **Explorer** — "Reach Machu Picchu using only ground transportation"

## Challenge Modifiers
- Speed run (time priority)
- Budget mode (cost cap)
- No flights (ground/sea only)
- Mystery destination (revealed one leg at a time)
- Weather disruption (route changes mid-trip)

## Tech Stack
- Single HTML file with inline CSS/JS (or minimal files)
- Canvas/SVG for the world map
- CSS animations for the trip playback
- No external API dependencies — all route data is curated/built-in
- Mobile-friendly responsive design

## MVP Features (v1)
1. Stylized world map (SVG-based)
2. 3-5 playable challenges with stories
3. Route selection UI (3-4 options per challenge)
4. Animated trip playback (~25 seconds)
5. Live metrics during trip (cost, distance, time)
6. Score screen with breakdown
7. Challenge select menu
8. Sound effects (optional, subtle)

## Map Requirements
- Show major cities as nodes
- Routes drawn as curved/great-circle paths
- Different line styles per transport mode (dashed for air, solid for rail, dotted for sea, etc.)
- Vehicle icon moves along the route
- Waypoint markers appear as vehicle passes through

## Transport Modes & Characteristics
| Mode | Speed | Cost/km | Carbon | Visual |
|------|-------|---------|--------|--------|
| ✈️ Flight | Fast | High | High | Dashed arc |
| 🚂 Train | Medium | Medium | Low | Solid line |
| 🚌 Bus | Slow | Low | Medium | Dotted line |
| 🚗 Car | Medium | Medium | Medium | Thin solid |
| 🚢 Ship | Slowest | Low | Medium | Wavy line |
