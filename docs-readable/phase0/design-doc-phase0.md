# Design doc: Cookie Tycoon

## Goal
The player starts in a kitchen bakery. The player grows to a global cookie business.

## Core actions
- Click the big cookie.
- Buy buildings.
- Buy upgrades.
- Set sell price.
- Hire and fire staff.
- Take and repay loans.
- Spend research points.
- Choose event outcomes.
- Rebrand for permanent prestige points.

## Balance
Early buildings cost 15, 100, and 1,100 cookies. Growth is 1.14 to 1.25. The first minute must show clear progress. Expenses must never push stored cookies below zero.

## Economy
Demand falls as price rises. Reputation rises near a fair price and falls at high prices. Wages raise morale at high level and lower it when cut. Loans add cookies now and charge interest each second. Upkeep and wages reduce net cookies per second.

## Interface
Use plain buttons and text. Show disabled states. State event costs before the player clicks. Confirm reset and rebrand. Keep the palette simple: off-white background, white panels, one brown accent.

## Memory panel
Show real JS heap values when available. Otherwise state that the values are estimates.
