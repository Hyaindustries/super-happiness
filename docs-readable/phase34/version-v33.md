# Phase 34: Version 33 artifact

Version: v33
Name: Business: Reputation Band

## Artifact diff from v32
- Each tick, adjust reputation by +0.15/s in band, -0.35/s above 3.50, -0.05/s below 0.75.
- Clamp reputation to 0..100.
- repMult = 0.6 + 0.8 * (reputation/100) scales gross output.

Before this version the shipped-code shape matched v32 for every section not listed above. Only the lines above change. Apply the diff to the v32 file to rebuild v33.

## Rationale
Reputation was static, so a price band drove slow reputation movement. In the Business group, money rules must be stated before they bite, so business changes were judged on visible costs and caps in this step. The benefit was concrete: Raise reputation near $1.50 to $2.75, lower it above $3.50. Expected benefit: Fair prices ($1.50 to $2.75) build reputation. Prices above $3.50 reduce it. The risk accepted in this draft was: Reputation moved too fast in early tests at high prices.

## Changelog entry
v33 Business: Reputation Band: Raise reputation near $1.50 to $2.75, lower it above $3.50.

## Deletion reason
Reputation moved too fast at high prices. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v33 and restore v32. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v33, in which case delete the saved text and start fresh. Concrete rollback for v33: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Raise reputation near $1.50 to $2.75, lower it above $3.50.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v32.

## Checks for this version
- The diff above is complete for v33. No section outside the diff changes from v32.
- The rollback above returns to v32 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
