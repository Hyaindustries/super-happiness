# Phase 82: Version 81 artifact

Version: v81
Name: Interface: Header Stats

## Artifact diff from v80
- Add stat boxes stCookies, stCps, stPrice, stProfitBox, stExp, stClick.
- updateHeader writes all values each tick from derived data.
- Negative net shows expenses note and red per-second text.

Before this version the shipped-code shape matched v80 for every section not listed above. Only the lines above change. Apply the diff to the v80 file to rebuild v81.

## Rationale
Players needed all key rates in one place, so a header stats bar was added. In the Interface group, the player reads rates constantly, so interface changes were judged on header clarity and small screens in this step. The benefit was concrete: Show cookies, rate, price, profit, expenses, and click power in one bar. Expected benefit: Cookies, per second, price, profit, expenses, and click power are visible on every tab. The risk accepted in this draft was: The bar wrapped badly on narrow screens in this draft.

## Changelog entry
v81 Interface: Header Stats: Show cookies, rate, price, profit, expenses, and click power in one bar.

## Deletion reason
Bar wrapped badly on narrow screens. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v81 and restore v80. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v81, in which case delete the saved text and start fresh. Concrete rollback for v81: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Show cookies, rate, price, profit, expenses, and click power in one bar.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v80.

## Checks for this version
- The diff above is complete for v81. No section outside the diff changes from v80.
- The rollback above returns to v80 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
