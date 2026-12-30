# Roam / Travel booking

Independent concept developed with AI assistance. No client relationship or user study is implied.

## Problem
Nightly rates make stays of different lengths difficult to compare.

## Hypothetical persona
Tara needs a flexible city break for two and has a fixed total budget.

## User flow
Destination → Hotel for two → Length of stay → Trip summary → Confirmation

## Design decision
Show the full stay price before confirmation and keep cancellation terms next to the rate.

## Trade-off
Bundling fees makes comparisons faster, but the final review still needs a clear breakdown.

## Proposed usability test
Ask a traveller to price three nights in Porto with free cancellation. Compare the expected and displayed totals. This is a test plan. There are no observed outcomes yet.

## Design system
Action #855019, surface #f6e2b9, ink #14242D, white #FFFFFF. Segoe UI with Arial fallback, 16px body, 26px screen heading, 44–72px case heading. 8px spacing scale. Components include a progress indicator, choice rows, review list, back action and confirmation. The selected row displays a check mark as well as color. At 820px the preview moves before the critique and uses the full available width.

Open index.html and switch to wireframe mode to inspect each step. Edit tokens.json for reference and the CSS variables in index.html to restyle. The SVG board has editable text and shapes for vector design tools.
