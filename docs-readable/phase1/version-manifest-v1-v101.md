# Version manifest v1 to v101

Each entry lists the version name, the huge change, the deletion reason, the rollback plan, and the changelog entry. All versions were deleted at publishing. The shipped file is the final merge.

## v1: Click: Giant Cookie Screen
- Huge change: Replace all UI with one full screen cookie button.
- Deletion reason: No goals, buildings, or saves existed.
- Rollback plan: Discard v1 and restore the empty template. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v1, in which case delete the saved text and start fresh.
- Changelog entry: v1 Click: Giant Cookie Screen: Replace all UI with one full screen cookie button.

## v2: Click: Cookie Counter
- Huge change: Add a cookies counter above the button.
- Deletion reason: A counter alone gave no reason to return.
- Rollback plan: Discard v2 and restore v1. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v2, in which case delete the saved text and start fresh.
- Changelog entry: v2 Click: Cookie Counter: Add a cookies counter above the button.

## v3: Click: Click Power One
- Huge change: Make each click bake 1 cookie and show floating +1 text.
- Deletion reason: Floating text stayed too long on fast clicks.
- Rollback plan: Discard v3 and restore v2. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v3, in which case delete the saved text and start fresh.
- Changelog entry: v3 Click: Click Power One: Make each click bake 1 cookie and show floating +1 text.

## v4: Click: Click Upgrades
- Huge change: Add Reinforced Whisk, Golden Spatula, and Turbo Finger Workout.
- Deletion reason: Click only play made idle buildings feel weak.
- Rollback plan: Discard v4 and restore v3. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v4, in which case delete the saved text and start fresh.
- Changelog entry: v4 Click: Click Upgrades: Add Reinforced Whisk, Golden Spatula, and Turbo Finger Workout.

## v5: Click: Baker Click Bonus
- Huge change: Give each baker a small click power bonus.
- Deletion reason: Bonus was invisible in the Staff tab.
- Rollback plan: Discard v5 and restore v4. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v5, in which case delete the saved text and start fresh.
- Changelog entry: v5 Click: Baker Click Bonus: Give each baker a small click power bonus.

## v6: Click: Keyboard Cookie
- Huge change: Make the cookie a real button for Enter and Space.
- Deletion reason: Focus outline hid behind the cookie border.
- Rollback plan: Discard v6 and restore v5. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v6, in which case delete the saved text and start fresh.
- Changelog entry: v6 Click: Keyboard Cookie: Make the cookie a real button for Enter and Space.

## v7: Click: Click Milestone Toast
- Huge change: Show a toast at 100, 1K, and 10K total baked.
- Deletion reason: Toasts stacked over the cookie on mobile.
- Rollback plan: Discard v7 and restore v6. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v7, in which case delete the saved text and start fresh.
- Changelog entry: v7 Click: Click Milestone Toast: Show a toast at 100, 1K, and 10K total baked.

## v8: Click: Rapid Click Guard
- Huge change: Cap frame delta after tab sleep to stop jumps.
- Deletion reason: Guard also slowed a slow device for one tick.
- Rollback plan: Discard v8 and restore v7. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v8, in which case delete the saved text and start fresh.
- Changelog entry: v8 Click: Rapid Click Guard: Cap frame delta after tab sleep to stop jumps.

## v9: Click: Click Sound Draft
- Huge change: Add optional click sounds with Web Audio.
- Deletion reason: Sound needs assets the file forbids externally.
- Rollback plan: Discard v9 and restore v8. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v9, in which case delete the saved text and start fresh.
- Changelog entry: v9 Click: Click Sound Draft: Add optional click sounds with Web Audio.

## v10: Click: Click Bounce
- Huge change: Scale the cookie briefly on each press.
- Deletion reason: Bounce on every press felt unstable.
- Rollback plan: Discard v10 and restore v9. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v10, in which case delete the saved text and start fresh.
- Changelog entry: v10 Click: Click Bounce: Scale the cookie briefly on each press.

## v11: Buildings: Three Buildings
- Huge change: Add Hand Mixer, Oven, and Bakery with fixed income.
- Deletion reason: Only three rows made mid game empty.
- Rollback plan: Discard v11 and restore v10. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v11, in which case delete the saved text and start fresh.
- Changelog entry: v11 Buildings: Three Buildings: Add Hand Mixer, Oven, and Bakery with fixed income.

## v12: Buildings: Nine Buildings
- Huge change: Add Van, Factory, Warehouse, Marketing Dept, R&D Lab, and Franchise.
- Deletion reason: Late costs were untested and too steep.
- Rollback plan: Discard v12 and restore v11. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v12, in which case delete the saved text and start fresh.
- Changelog entry: v12 Buildings: Nine Buildings: Add Van, Factory, Warehouse, Marketing Dept, R&D Lab, and Franchise.

## v13: Buildings: Growth Costs
- Huge change: Set cost growth from 1.14 to 1.25 per building.
- Deletion reason: Growth felt unfair on the Franchise row.
- Rollback plan: Discard v13 and restore v12. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v13, in which case delete the saved text and start fresh.
- Changelog entry: v13 Buildings: Growth Costs: Set cost growth from 1.14 to 1.25 per building.

## v14: Buildings: Locked Rows
- Huge change: Hide buildings until total baked reaches a reveal point.
- Deletion reason: Hidden rows wasted space for first players.
- Rollback plan: Discard v14 and restore v13. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v14, in which case delete the saved text and start fresh.
- Changelog entry: v14 Buildings: Locked Rows: Hide buildings until total baked reaches a reveal point.

## v15: Buildings: Buy x10
- Huge change: Add a x10 purchase mode.
- Deletion reason: Mode label did not state the total cost.
- Rollback plan: Discard v15 and restore v14. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v15, in which case delete the saved text and start fresh.
- Changelog entry: v15 Buildings: Buy x10: Add a x10 purchase mode.

## v16: Buildings: Buy Max
- Huge change: Add Max mode using a logarithmic affordable count.
- Deletion reason: Max rounded down and left tiny change.
- Rollback plan: Discard v16 and restore v15. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v16, in which case delete the saved text and start fresh.
- Changelog entry: v16 Buildings: Buy Max: Add Max mode using a logarithmic affordable count.

## v17: Buildings: Cost Labels
- Huge change: Show total cost for the selected buy count.
- Deletion reason: Long costs wrapped on narrow screens.
- Rollback plan: Discard v17 and restore v16. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v17, in which case delete the saved text and start fresh.
- Changelog entry: v17 Buildings: Cost Labels: Show total cost for the selected buy count.

## v18: Buildings: Owned Counts
- Huge change: Show owned count and total output per row.
- Deletion reason: Total output ignored some multipliers in draft.
- Rollback plan: Discard v18 and restore v17. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v18, in which case delete the saved text and start fresh.
- Changelog entry: v18 Buildings: Owned Counts: Show owned count and total output per row.

## v19: Buildings: Upkeep Rows
- Huge change: Add upkeep cost per building per second.
- Deletion reason: Upkeep was invisible until profit went red.
- Rollback plan: Discard v19 and restore v18. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v19, in which case delete the saved text and start fresh.
- Changelog entry: v19 Buildings: Upkeep Rows: Add upkeep cost per building per second.

## v20: Buildings: Building Doubling
- Huge change: Add upgrades that double one building type.
- Deletion reason: Cards repeated the same layout too many times.
- Rollback plan: Discard v20 and restore v19. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v20, in which case delete the saved text and start fresh.
- Changelog entry: v20 Buildings: Building Doubling: Add upgrades that double one building type.

## v21: Upgrades: Upgrade Tab
- Huge change: Create the Upgrades tab with empty cards.
- Deletion reason: Cards with no conditions confused players.
- Rollback plan: Discard v21 and restore v20. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v21, in which case delete the saved text and start fresh.
- Changelog entry: v21 Upgrades: Upgrade Tab: Create the Upgrades tab with empty cards.

## v22: Upgrades: Visibility Rules
- Huge change: Reveal upgrades by total baked or building count.
- Deletion reason: Reveal points fired before players could pay.
- Rollback plan: Discard v22 and restore v21. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v22, in which case delete the saved text and start fresh.
- Changelog entry: v22 Upgrades: Visibility Rules: Reveal upgrades by total baked or building count.

## v23: Upgrades: Click Upgrades
- Huge change: Add click multipliers up to x6 total.
- Deletion reason: Click upgrades outpaced buildings early.
- Rollback plan: Discard v23 and restore v22. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v23, in which case delete the saved text and start fresh.
- Changelog entry: v23 Upgrades: Click Upgrades: Add click multipliers up to x6 total.

## v24: Upgrades: Building Upgrades
- Huge change: Add doubling for Mixer, Oven, Bakery, Van, and Factory.
- Deletion reason: Five similar cards crowded the grid.
- Rollback plan: Discard v24 and restore v23. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v24, in which case delete the saved text and start fresh.
- Changelog entry: v24 Upgrades: Building Upgrades: Add doubling for Mixer, Oven, Bakery, Van, and Factory.

## v25: Upgrades: Global Upgrades
- Huge change: Add Secret Family Recipe and Artisan Training.
- Deletion reason: Stack order with research was unclear.
- Rollback plan: Discard v25 and restore v24. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v25, in which case delete the saved text and start fresh.
- Changelog entry: v25 Upgrades: Global Upgrades: Add Secret Family Recipe and Artisan Training.

## v26: Upgrades: Demand Upgrades
- Huge change: Add Shiny Packaging and Radio Jingle demand.
- Deletion reason: Demand gain was not explained in Business.
- Rollback plan: Discard v26 and restore v25. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v26, in which case delete the saved text and start fresh.
- Changelog entry: v26 Upgrades: Demand Upgrades: Add Shiny Packaging and Radio Jingle demand.

## v27: Upgrades: Upkeep Upgrade
- Huge change: Add Energy Saving Ovens at minus 40 percent upkeep.
- Deletion reason: Cut applied before wages in draft math.
- Rollback plan: Discard v27 and restore v26. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v27, in which case delete the saved text and start fresh.
- Changelog entry: v27 Upgrades: Upkeep Upgrade: Add Energy Saving Ovens at minus 40 percent upkeep.

## v28: Upgrades: Research Upgrade
- Huge change: Add Coffee for Researchers at x2 research points.
- Deletion reason: RP income doubled with no visible rate change.
- Rollback plan: Discard v28 and restore v27. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v28, in which case delete the saved text and start fresh.
- Changelog entry: v28 Upgrades: Research Upgrade: Add Coffee for Researchers at x2 research points.

## v29: Upgrades: Morale Upgrade
- Huge change: Add Ergonomic Chairs with staff and morale floor.
- Deletion reason: Floor values conflicted with research floors.
- Rollback plan: Discard v29 and restore v28. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v29, in which case delete the saved text and start fresh.
- Changelog entry: v29 Upgrades: Morale Upgrade: Add Ergonomic Chairs with staff and morale floor.

## v30: Upgrades: Owned List
- Huge change: List owned upgrades by name in the tab footer.
- Deletion reason: List grew long and wrapped badly.
- Rollback plan: Discard v30 and restore v29. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v30, in which case delete the saved text and start fresh.
- Changelog entry: v30 Upgrades: Owned List: List owned upgrades by name in the tab footer.

## v31: Business: Price Slider
- Huge change: Add a price slider from $0.50 to $5.00.
- Deletion reason: Price changed money with no demand note.
- Rollback plan: Discard v31 and restore v30. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v31, in which case delete the saved text and start fresh.
- Changelog entry: v31 Business: Price Slider: Add a price slider from $0.50 to $5.00.

## v32: Business: Base Demand
- Huge change: Tie demand to price with a clamped formula.
- Deletion reason: Demand stayed high at the top price in draft.
- Rollback plan: Discard v32 and restore v31. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v32, in which case delete the saved text and start fresh.
- Changelog entry: v32 Business: Base Demand: Tie demand to price with a clamped formula.

## v33: Business: Reputation Band
- Huge change: Raise reputation near $1.50 to $2.75, lower it above $3.50.
- Deletion reason: Reputation moved too fast at high prices.
- Rollback plan: Discard v33 and restore v32. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v33, in which case delete the saved text and start fresh.
- Changelog entry: v33 Business: Reputation Band: Raise reputation near $1.50 to $2.75, lower it above $3.50.

## v34: Business: Reputation Meter
- Huge change: Show reputation as a 0 to 100 meter.
- Deletion reason: Meter implied more precision than the model had.
- Rollback plan: Discard v34 and restore v33. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v34, in which case delete the saved text and start fresh.
- Changelog entry: v34 Business: Reputation Meter: Show reputation as a 0 to 100 meter.

## v35: Business: Demand Display
- Huge change: Show demand multiplier and marketer plus upgrade bonus.
- Deletion reason: Business text duplicated the finance table.
- Rollback plan: Discard v35 and restore v34. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v35, in which case delete the saved text and start fresh.
- Changelog entry: v35 Business: Demand Display: Show demand multiplier and marketer plus upgrade bonus.

## v36: Business: Loan 1K
- Huge change: Add borrow 1K cookies with per second interest.
- Deletion reason: Interest hid outside the Business tab.
- Rollback plan: Discard v36 and restore v35. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v36, in which case delete the saved text and start fresh.
- Changelog entry: v36 Business: Loan 1K: Add borrow 1K cookies with per second interest.

## v37: Business: Loan 100K and 10M
- Huge change: Add large loan buttons for late play.
- Deletion reason: Large loans broke the first hour balance.
- Rollback plan: Discard v37 and restore v36. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v37, in which case delete the saved text and start fresh.
- Changelog entry: v37 Business: Loan 100K and 10M: Add large loan buttons for late play.

## v38: Business: Repay Buttons
- Huge change: Add repay 10 percent and repay all.
- Deletion reason: Draft repay could exceed debt owed.
- Rollback plan: Discard v38 and restore v37. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v38, in which case delete the saved text and start fresh.
- Changelog entry: v38 Business: Repay Buttons: Add repay 10 percent and repay all.

## v39: Business: Finance Table
- Huge change: Break out revenue, upkeep, wages, interest, and profit.
- Deletion reason: Negative profit needed a clear color cue.
- Rollback plan: Discard v39 and restore v38. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v39, in which case delete the saved text and start fresh.
- Changelog entry: v39 Business: Finance Table: Break out revenue, upkeep, wages, interest, and profit.

## v40: Business: Profit Colors
- Huge change: Color profit green when positive and red when negative.
- Deletion reason: Color alone carried meaning for some players.
- Rollback plan: Discard v40 and restore v39. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v40, in which case delete the saved text and start fresh.
- Changelog entry: v40 Business: Profit Colors: Color profit green when positive and red when negative.

## v41: Staff: Baker Role
- Huge change: Add bakers at +3 percent production each.
- Deletion reason: Wage cost was hidden in draft rows.
- Rollback plan: Discard v41 and restore v40. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v41, in which case delete the saved text and start fresh.
- Changelog entry: v41 Staff: Baker Role: Add bakers at +3 percent production each.

## v42: Staff: Marketer Role
- Huge change: Add marketers at +0.02 demand each, capped at +0.60.
- Deletion reason: Cap was not stated on the row.
- Rollback plan: Discard v42 and restore v41. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v42, in which case delete the saved text and start fresh.
- Changelog entry: v42 Staff: Marketer Role: Add marketers at +0.02 demand each, capped at +0.60.

## v43: Staff: Researcher Role
- Huge change: Add researchers at +0.10 RP per second each.
- Deletion reason: RP had no spending UI yet.
- Rollback plan: Discard v43 and restore v42. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v43, in which case delete the saved text and start fresh.
- Changelog entry: v43 Staff: Researcher Role: Add researchers at +0.10 RP per second each.

## v44: Staff: Hire Costs
- Huge change: Scale hire cost by 1.35 per owned staff member.
- Deletion reason: First hire cost differed by role without a note.
- Rollback plan: Discard v44 and restore v43. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v44, in which case delete the saved text and start fresh.
- Changelog entry: v44 Staff: Hire Costs: Scale hire cost by 1.35 per owned staff member.

## v45: Staff: Fire Buttons
- Huge change: Add fire with count and wage updates.
- Deletion reason: Fire at zero needed a disabled state.
- Rollback plan: Discard v45 and restore v44. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v45, in which case delete the saved text and start fresh.
- Changelog entry: v45 Staff: Fire Buttons: Add fire with count and wage updates.

## v46: Staff: Wage Levels
- Huge change: Add cut x0.6, standard x1.0, and generous x1.8.
- Deletion reason: Morale drift rates were guesses.
- Rollback plan: Discard v46 and restore v45. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v46, in which case delete the saved text and start fresh.
- Changelog entry: v46 Staff: Wage Levels: Add cut x0.6, standard x1.0, and generous x1.8.

## v47: Staff: Morale Drift
- Huge change: Drift morale up or down by wage level with upgrade floors.
- Deletion reason: Morale pinned at the floor in tests.
- Rollback plan: Discard v47 and restore v46. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v47, in which case delete the saved text and start fresh.
- Changelog entry: v47 Staff: Morale Drift: Drift morale up or down by wage level with upgrade floors.

## v48: Staff: Morale Multiplier
- Huge change: Scale staff output by morale from 0.7 to 1.3.
- Deletion reason: Multiplier also scaled baker production twice in draft.
- Rollback plan: Discard v48 and restore v47. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v48, in which case delete the saved text and start fresh.
- Changelog entry: v48 Staff: Morale Multiplier: Scale staff output by morale from 0.7 to 1.3.

## v49: Staff: Team Party
- Huge change: Add a morale party for a scaled cookie cost.
- Deletion reason: Party cost grew too fast per staff member.
- Rollback plan: Discard v49 and restore v48. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v49, in which case delete the saved text and start fresh.
- Changelog entry: v49 Staff: Team Party: Add a morale party for a scaled cookie cost.

## v50: Staff: Staff Summary
- Huge change: Show total wages per role at current wage level.
- Deletion reason: Summary duplicated the finance table.
- Rollback plan: Discard v50 and restore v49. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v50, in which case delete the saved text and start fresh.
- Changelog entry: v50 Staff: Staff Summary: Show total wages per role at current wage level.

## v51: Research: Research Points
- Huge change: Add RP income from researchers and baking milestones.
- Deletion reason: Milestone RP triggered more than once in draft.
- Rollback plan: Discard v51 and restore v50. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v51, in which case delete the saved text and start fresh.
- Changelog entry: v51 Research: Research Points: Add RP income from researchers and baking milestones.

## v52: Research: Milestone RP
- Huge change: Grant +2 RP at 10K, 100K, 1M and each decade.
- Deletion reason: Toast fired during event modals.
- Rollback plan: Discard v52 and restore v51. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v52, in which case delete the saved text and start fresh.
- Changelog entry: v52 Research: Milestone RP: Grant +2 RP at 10K, 100K, 1M and each decade.

## v53: Research: Better Flour
- Huge change: Add first research row at 5 RP for x1.5 production.
- Deletion reason: Cost was low beside milestone income.
- Rollback plan: Discard v53 and restore v52. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v53, in which case delete the saved text and start fresh.
- Changelog entry: v53 Research: Better Flour: Add first research row at 5 RP for x1.5 production.

## v54: Research: Chocolate Science
- Huge change: Add x1.5 production at 25 RP.
- Deletion reason: Same effect text as Better Flour confused players.
- Rollback plan: Discard v54 and restore v53. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v54, in which case delete the saved text and start fresh.
- Changelog entry: v54 Research: Chocolate Science: Add x1.5 production at 25 RP.

## v55: Research: Demand Forecasting
- Huge change: Add +0.20 demand at 20 RP.
- Deletion reason: Demand bonus needed a Business tab note.
- Rollback plan: Discard v55 and restore v54. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v55, in which case delete the saved text and start fresh.
- Changelog entry: v55 Research: Demand Forecasting: Add +0.20 demand at 20 RP.

## v56: Research: Efficient Scheduling
- Huge change: Add minus 30 percent upkeep and morale floor 35.
- Deletion reason: Upkeep cut conflicted with the upgrade cut.
- Rollback plan: Discard v56 and restore v55. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v56, in which case delete the saved text and start fresh.
- Changelog entry: v56 Research: Efficient Scheduling: Add minus 30 percent upkeep and morale floor 35.

## v57: Research: Quantum Ovens
- Huge change: Add x2 production at 120 RP.
- Deletion reason: Late jump made earlier rows feel pointless.
- Rollback plan: Discard v57 and restore v56. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v57, in which case delete the saved text and start fresh.
- Changelog entry: v57 Research: Quantum Ovens: Add x2 production at 120 RP.

## v58: Research: Viral Marketing AI
- Huge change: Add +0.30 demand and stronger marketers at 80 RP.
- Deletion reason: Marketer strength had no visible value.
- Rollback plan: Discard v58 and restore v57. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v58, in which case delete the saved text and start fresh.
- Changelog entry: v58 Research: Viral Marketing AI: Add +0.30 demand and stronger marketers at 80 RP.

## v59: Research: Infinite Dough Loop
- Huge change: Add x2 production at 250 RP.
- Deletion reason: Top cost gated most players from research.
- Rollback plan: Discard v59 and restore v58. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v59, in which case delete the saved text and start fresh.
- Changelog entry: v59 Research: Infinite Dough Loop: Add x2 production at 250 RP.

## v60: Research: Global Taste Map
- Huge change: Add x1.5 production and +0.15 demand at 180 RP.
- Deletion reason: Row combined two effects in one line.
- Rollback plan: Discard v60 and restore v59. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v60, in which case delete the saved text and start fresh.
- Changelog entry: v60 Research: Global Taste Map: Add x1.5 production and +0.15 demand at 180 RP.

## v61: Events: Event Timer
- Huge change: Trigger a random event every 75 to 150 seconds.
- Deletion reason: First event fired during the tutorial minute.
- Rollback plan: Discard v61 and restore v60. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v61, in which case delete the saved text and start fresh.
- Changelog entry: v61 Events: Event Timer: Trigger a random event every 75 to 150 seconds.

## v62: Events: Event Modal
- Huge change: Pause event timing while a modal choice is open.
- Deletion reason: Modal trapped keyboard focus in draft.
- Rollback plan: Discard v62 and restore v61. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v62, in which case delete the saved text and start fresh.
- Changelog entry: v62 Events: Event Modal: Pause event timing while a modal choice is open.

## v63: Events: Chocolate Shortage
- Huge change: Offer rush fee or cocoa nibs with rep and morale effects.
- Deletion reason: Fraction costs ignored a minimum charge.
- Rollback plan: Discard v63 and restore v62. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v63, in which case delete the saved text and start fresh.
- Changelog entry: v63 Events: Chocolate Shortage: Offer rush fee or cocoa nibs with rep and morale effects.

## v64: Events: Influencer Visit
- Huge change: Offer free samples or full price after a celebrity visit.
- Deletion reason: RP reward did not scale with progress.
- Rollback plan: Discard v64 and restore v63. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v64, in which case delete the saved text and start fresh.
- Changelog entry: v64 Events: Influencer Visit: Offer free samples or full price after a celebrity visit.

## v65: Events: Oven Breakdown
- Huge change: Offer proper repair, tape fix, or new part.
- Deletion reason: Tape fix had no later consequence.
- Rollback plan: Discard v65 and restore v64. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v65, in which case delete the saved text and start fresh.
- Changelog entry: v65 Events: Oven Breakdown: Offer proper repair, tape fix, or new part.

## v66: Events: Award Nomination
- Huge change: Offer campaign hard or stay humble.
- Deletion reason: Bonus text promised RP scaled cookies.
- Rollback plan: Discard v66 and restore v65. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v66, in which case delete the saved text and start fresh.
- Changelog entry: v66 Events: Award Nomination: Offer campaign hard or stay humble.

## v67: Events: Slow Week
- Huge change: Offer flash sale or ride it out.
- Deletion reason: Flash sale text was unclear in draft.
- Rollback plan: Discard v67 and restore v66. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v67, in which case delete the saved text and start fresh.
- Changelog entry: v67 Events: Slow Week: Offer flash sale or ride it out.

## v68: Events: Investor Offer
- Huge change: Offer cash now plus debt, or stay independent.
- Deletion reason: Debt fraction could exceed current cookies.
- Rollback plan: Discard v68 and restore v67. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v68, in which case delete the saved text and start fresh.
- Changelog entry: v68 Events: Investor Offer: Offer cash now plus debt, or stay independent.

## v69: Events: Cookie of the Week
- Huge change: Offer a staff flavor launch with morale and RP.
- Deletion reason: Launch with zero staff still paid rewards.
- Rollback plan: Discard v69 and restore v68. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v69, in which case delete the saved text and start fresh.
- Changelog entry: v69 Events: Cookie of the Week: Offer a staff flavor launch with morale and RP.

## v70: Events: Inspector Gamble
- Huge change: Add a 50/50 inspection outcome with rep swing.
- Deletion reason: Gamble result text contradicted the sub note.
- Rollback plan: Discard v70 and restore v69. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v70, in which case delete the saved text and start fresh.
- Changelog entry: v70 Events: Inspector Gamble: Add a 50/50 inspection outcome with rep swing.

## v71: Prestige: Rebrand Button
- Huge change: Add rebrand gain from run baked with a divisor of 100K.
- Deletion reason: Players could rebrand for 1 point too easily.
- Rollback plan: Discard v71 and restore v70. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v71, in which case delete the saved text and start fresh.
- Changelog entry: v71 Prestige: Rebrand Button: Add rebrand gain from run baked with a divisor of 100K.

## v72: Prestige: Prestige Multiplier
- Huge change: Add +10 percent production per prestige point.
- Deletion reason: Multiplier hid inside derived math.
- Rollback plan: Discard v72 and restore v71. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v72, in which case delete the saved text and start fresh.
- Changelog entry: v72 Prestige: Prestige Multiplier: Add +10 percent production per prestige point.

## v73: Prestige: Prestige Persistence
- Huge change: Keep points through reset and rebrand.
- Deletion reason: Draft reset erased points by mistake.
- Rollback plan: Discard v73 and restore v72. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v73, in which case delete the saved text and start fresh.
- Changelog entry: v73 Prestige: Prestige Persistence: Keep points through reset and rebrand.

## v74: Prestige: Prestige Confirm
- Huge change: Confirm rebrand and list what resets.
- Deletion reason: Confirm text omitted loan debt removal.
- Rollback plan: Discard v74 and restore v73. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v74, in which case delete the saved text and start fresh.
- Changelog entry: v74 Prestige: Prestige Confirm: Confirm rebrand and list what resets.

## v75: Prestige: Prestige Display
- Huge change: Show points and permanent multiplier in Stats.
- Deletion reason: Display updated only after a manual save.
- Rollback plan: Discard v75 and restore v74. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v75, in which case delete the saved text and start fresh.
- Changelog entry: v75 Prestige: Prestige Display: Show points and permanent multiplier in Stats.

## v76: Prestige: Offline Progress
- Huge change: Grant capped offline gains at 50 percent for 2 hours.
- Deletion reason: Offline modal showed on quick reloads.
- Rollback plan: Discard v76 and restore v75. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v76, in which case delete the saved text and start fresh.
- Changelog entry: v76 Prestige: Offline Progress: Grant capped offline gains at 50 percent for 2 hours.

## v77: Prestige: Offline Cap
- Huge change: Cap away time at 2 hours before earning math.
- Deletion reason: Cap text appeared even under the cap.
- Rollback plan: Discard v77 and restore v76. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v77, in which case delete the saved text and start fresh.
- Changelog entry: v77 Prestige: Offline Cap: Cap away time at 2 hours before earning math.

## v78: Prestige: Save Format
- Huge change: Store full state JSON under one localStorage key.
- Deletion reason: Old saves broke when fields were renamed.
- Rollback plan: Discard v78 and restore v77. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v78, in which case delete the saved text and start fresh.
- Changelog entry: v78 Prestige: Save Format: Store full state JSON under one localStorage key.

## v79: Prestige: Load Fallback
- Huge change: Merge saved state over defaults and survive corrupt text.
- Deletion reason: Corrupt text still opened a broken page in draft.
- Rollback plan: Discard v79 and restore v78. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v79, in which case delete the saved text and start fresh.
- Changelog entry: v79 Prestige: Load Fallback: Merge saved state over defaults and survive corrupt text.

## v80: Prestige: Reset Flow
- Huge change: Reset run state, keep prestige, and confirm first.
- Deletion reason: Reset removed the save before the confirm in draft.
- Rollback plan: Discard v80 and restore v79. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v80, in which case delete the saved text and start fresh.
- Changelog entry: v80 Prestige: Reset Flow: Reset run state, keep prestige, and confirm first.

## v81: Interface: Header Stats
- Huge change: Show cookies, rate, price, profit, expenses, and click power in one bar.
- Deletion reason: Bar wrapped badly on narrow screens.
- Rollback plan: Discard v81 and restore v80. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v81, in which case delete the saved text and start fresh.
- Changelog entry: v81 Interface: Header Stats: Show cookies, rate, price, profit, expenses, and click power in one bar.

## v82: Interface: Memory Panel
- Huge change: Show JS heap use from performance.memory in the header.
- Deletion reason: Blank on browsers that hide heap values.
- Rollback plan: Discard v82 and restore v81. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v82, in which case delete the saved text and start fresh.
- Changelog entry: v82 Interface: Memory Panel: Show JS heap use from performance.memory in the header.

## v83: Interface: Memory Estimate
- Huge change: Show a labelled estimate when heap values are hidden.
- Deletion reason: Estimate needed a clear note that it is not exact.
- Rollback plan: Discard v83 and restore v82. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v83, in which case delete the saved text and start fresh.
- Changelog entry: v83 Interface: Memory Estimate: Show a labelled estimate when heap values are hidden.

## v84: Interface: Stats Tab
- Huge change: Show lifetime totals, play time, prestige, and events seen.
- Deletion reason: Play time counted while the tab slept in draft.
- Rollback plan: Discard v84 and restore v83. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v84, in which case delete the saved text and start fresh.
- Changelog entry: v84 Interface: Stats Tab: Show lifetime totals, play time, prestige, and events seen.

## v85: Interface: Toasts
- Huge change: Show short result messages in a corner box.
- Deletion reason: Toasts stacked over controls on mobile.
- Rollback plan: Discard v85 and restore v84. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v85, in which case delete the saved text and start fresh.
- Changelog entry: v85 Interface: Toasts: Show short result messages in a corner box.

## v86: Interface: Floating Numbers
- Huge change: Show +N at the click point for one second.
- Deletion reason: Floats lingered on rapid clicking.
- Rollback plan: Discard v86 and restore v85. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v86, in which case delete the saved text and start fresh.
- Changelog entry: v86 Interface: Floating Numbers: Show +N at the click point for one second.

## v87: Interface: Small Screens
- Huge change: Stack cards in one column and shrink the cookie.
- Deletion reason: Tabs still overflowed at 320 px in draft.
- Rollback plan: Discard v87 and restore v86. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v87, in which case delete the saved text and start fresh.
- Changelog entry: v87 Interface: Small Screens: Stack cards in one column and shrink the cookie.

## v88: Interface: Focus Ring
- Huge change: Add a visible focus outline on every control.
- Deletion reason: Outline hid behind the cookie border.
- Rollback plan: Discard v88 and restore v87. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v88, in which case delete the saved text and start fresh.
- Changelog entry: v88 Interface: Focus Ring: Add a visible focus outline on every control.

## v89: Interface: No Emoji UI
- Huge change: Remove emoji markers from headings and buttons.
- Deletion reason: Plain labels lost some flavor.
- Rollback plan: Discard v89 and restore v88. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v89, in which case delete the saved text and start fresh.
- Changelog entry: v89 Interface: No Emoji UI: Remove emoji markers from headings and buttons.

## v90: Interface: Simple Palette
- Huge change: Use off-white, white panels, and one brown accent.
- Deletion reason: Light theme was kept as the shipped style.
- Rollback plan: Discard v90 and restore v89. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v90, in which case delete the saved text and start fresh.
- Changelog entry: v90 Interface: Simple Palette: Use off-white, white panels, and one brown accent.

## v91: Themes and Formats: Dark Draft
- Huge change: Switch panels to dark brown with light text.
- Deletion reason: Dim text contrast was too low.
- Rollback plan: Discard v91 and restore v90. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v91, in which case delete the saved text and start fresh.
- Changelog entry: v91 Themes and Formats: Dark Draft: Switch panels to dark brown with light text.

## v92: Themes and Formats: Chaos Draft
- Huge change: Add rainbow gradients and glow to every card.
- Deletion reason: Chaos theme was dropped for readability.
- Rollback plan: Discard v92 and restore v91. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v92, in which case delete the saved text and start fresh.
- Changelog entry: v92 Themes and Formats: Chaos Draft: Add rainbow gradients and glow to every card.

## v93: Themes and Formats: Pop Revision
- Huge change: Double padding and font weights on all buttons.
- Deletion reason: Oversized controls crowded small screens.
- Rollback plan: Discard v93 and restore v92. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v93, in which case delete the saved text and start fresh.
- Changelog entry: v93 Themes and Formats: Pop Revision: Double padding and font weights on all buttons.

## v94: Themes and Formats: CSS Cookie
- Huge change: Draw the cookie with CSS circles and chips.
- Deletion reason: CSS cookie was kept in the shipped file.
- Rollback plan: Discard v94 and restore v93. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v94, in which case delete the saved text and start fresh.
- Changelog entry: v94 Themes and Formats: CSS Cookie: Draw the cookie with CSS circles and chips.

## v95: Themes and Formats: Base64 Hero
- Huge change: Embed one base64 hero image in the file.
- Deletion reason: Image added weight with no gameplay value.
- Rollback plan: Discard v95 and restore v94. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v95, in which case delete the saved text and start fresh.
- Changelog entry: v95 Themes and Formats: Base64 Hero: Embed one base64 hero image in the file.

## v96: Themes and Formats: Whitespace Sample
- Huge change: Encode a short message in space and tab symbols.
- Deletion reason: Whitespace code cannot run as a web page.
- Rollback plan: Discard v96 and restore v95. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v96, in which case delete the saved text and start fresh.
- Changelog entry: v96 Themes and Formats: Whitespace Sample: Encode a short message in space and tab symbols.

## v97: Themes and Formats: Brainfuck Port
- Huge change: Write a Brainfuck program that prints COOKIE.
- Deletion reason: Brainfuck cannot style, save, or click.
- Rollback plan: Discard v97 and restore v96. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v97, in which case delete the saved text and start fresh.
- Changelog entry: v97 Themes and Formats: Brainfuck Port: Write a Brainfuck program that prints COOKIE.

## v98: Themes and Formats: Code Golf Core
- Huge change: Reduce the click loop to a few characters.
- Deletion reason: Golf code broke readability and saves.
- Rollback plan: Discard v98 and restore v97. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v98, in which case delete the saved text and start fresh.
- Changelog entry: v98 Themes and Formats: Code Golf Core: Reduce the click loop to a few characters.

## v99: Themes and Formats: Enterprise Core
- Huge change: Wrap the loop in factory classes and audit logs.
- Deletion reason: Enterprise layers added no player value.
- Rollback plan: Discard v99 and restore v98. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v99, in which case delete the saved text and start fresh.
- Changelog entry: v99 Themes and Formats: Enterprise Core: Wrap the loop in factory classes and audit logs.

## v100: Themes and Formats: Vanilla Final
- Huge change: Return to plain HTML, CSS, and JavaScript.
- Deletion reason: Kept because it runs from one file open.
- Rollback plan: Discard v100 and restore v99. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v100, in which case delete the saved text and start fresh.
- Changelog entry: v100 Themes and Formats: Vanilla Final: Return to plain HTML, CSS, and JavaScript.

## v101: Final Merge
- Huge change: Merge the kept parts into one index file and delete version history.
- Deletion reason: Kept as the shipped file because it runs on open.
- Rollback plan: Discard v101 and restore v100. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v101, in which case delete the saved text and start fresh.
- Changelog entry: v101 Final Merge: Merge the kept parts into one index file and delete version history.
