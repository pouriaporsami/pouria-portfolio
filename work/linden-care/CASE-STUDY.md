# Linden / Appointment booking

Independent concept developed with AI assistance. No client relationship or user study is implied.

## Problem
Patients can lose their selected clinician when they change appointment times.

## Hypothetical persona
Sam has a changing work schedule and needs a visit after 4 pm.

## User flow
Choose clinician → Available times → Visit type → Review visit → Confirmation

## Design decision
Pair each appointment with a named clinician and show the visit format and time zone at review.

## Trade-off
Clinician-first browsing supports continuity. A time-first alternative may work better for urgent scheduling.

## Proposed usability test
Ask users to switch to a video visit without losing the time slot. Record backtracks and wrong formats. This is a test plan. There are no observed outcomes yet.

## Design system
Action #00666a, surface #c3eeed, ink #14242D, white #FFFFFF. Segoe UI with Arial fallback, 16px body, 26px screen heading, 44–72px case heading. 8px spacing scale. Components include a progress indicator, choice rows, review list, back action and confirmation. The selected row displays a check mark as well as color. At 820px the preview moves before the critique and uses the full available width.

Open index.html and switch to wireframe mode to inspect each step. Edit tokens.json for reference and the CSS variables in index.html to restyle. The SVG board has editable text and shapes for vector design tools.
