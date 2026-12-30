# Curb / Ride booking

Independent concept developed with AI assistance. No client relationship or user study is implied.

## Problem
Airport passengers often know their terminal but miss the exact pick-up door.

## Hypothetical persona
Nora lands with two suitcases and needs to share a meeting point with a driver.

## User flow
Choose pickup → Choose ride → Payment → Confirm ride → Confirmation

## Design decision
Show the door number before asking for a car. Keep the meeting point visible when the rider compares fares.

## Trade-off
A map-first view gives more context outdoors, but a named door is easier to verify inside a terminal.

## Proposed usability test
Ask five first-time visitors to book from Door C, then change payment. Record wrong-door bookings and time to correction. This is a test plan. There are no observed outcomes yet.

## Design system
Action #16533d, surface #d9efbc, ink #14242D, white #FFFFFF. Segoe UI with Arial fallback, 16px body, 26px screen heading, 44–72px case heading. 8px spacing scale. Components include a progress indicator, choice rows, review list, back action and confirmation. The selected row displays a check mark as well as color. At 820px the preview moves before the critique and uses the full available width.

Open index.html and switch to wireframe mode to inspect each step. Edit tokens.json for reference and the CSS variables in index.html to restyle. The SVG board has editable text and shapes for vector design tools.
