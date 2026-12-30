# Vault / Personal banking

Independent concept developed with AI assistance. No client relationship or user study is implied.

## Problem
An account balance can hide money already earmarked for recurring bills.

## Hypothetical persona
Mina is paid monthly and wants to protect next month’s rent.

## User flow
Select account → Reserve funds → Choose goal → Review transfer → Confirmation

## Design decision
Show spendable cash beside the reserved balance and preview the remaining amount before moving funds.

## Trade-off
Preset amounts limit precision but remove typing for common transfers. A later iteration needs a custom amount.

## Proposed usability test
Give a participant a $200 savings target. Ask how much remains spendable before and after confirming. This is a test plan. There are no observed outcomes yet.

## Design system
Action #403593, surface #e2ddff, ink #14242D, white #FFFFFF. Segoe UI with Arial fallback, 16px body, 26px screen heading, 44–72px case heading. 8px spacing scale. Components include a progress indicator, choice rows, review list, back action and confirmation. The selected row displays a check mark as well as color. At 820px the preview moves before the critique and uses the full available width.

Open index.html and switch to wireframe mode to inspect each step. Edit tokens.json for reference and the CSS variables in index.html to restyle. The SVG board has editable text and shapes for vector design tools.
