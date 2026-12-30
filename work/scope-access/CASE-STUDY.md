# Scope / SaaS administration

Independent concept developed with AI assistance. No client relationship or user study is implied.

## Problem
Inviting a collaborator can accidentally grant access to an entire workspace.

## Hypothetical persona
Leila manages external contributors on a short contract.

## User flow
Workspace → Access level → Expiry → Review access → Confirmation

## Design decision
Default to read access and name the affected workspace again on the confirmation screen.

## Trade-off
A separate review costs a click. It also makes overbroad access easier to catch.

## Proposed usability test
Ask a team lead to give a contractor read-only access to Atlas for one week. Record incorrect permissions. This is a test plan. There are no observed outcomes yet.

## Design system
Action #3444ac, surface #d7e0ff, ink #14242D, white #FFFFFF. Segoe UI with Arial fallback, 16px body, 26px screen heading, 44–72px case heading. 8px spacing scale. Components include a progress indicator, choice rows, review list, back action and confirmation. The selected row displays a check mark as well as color. At 820px the preview moves before the critique and uses the full available width.

Open index.html and switch to wireframe mode to inspect each step. Edit tokens.json for reference and the CSS variables in index.html to restyle. The SVG board has editable text and shapes for vector design tools.
