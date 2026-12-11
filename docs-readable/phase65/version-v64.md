# Phase 65: Version 64 artifact

Version: v64
Name: Events: Influencer Visit

## Artifact diff from v63
- Add event e2 with rep/rp and cookiesFrac choices.
- applyEffects adds flat RP and fraction cookies through gainCookies.
- Event sub text states both outcomes.

Before this version the shipped-code shape matched v63 for every section not listed above. Only the lines above change. Apply the diff to the v63 file to rebuild v64.

## Rationale
A fame event gave a reputation route, so Influencer Visit was added. In the Events group, events interrupt routine, so event changes were judged on stated costs and one modal at a time in this step. The benefit was concrete: Offer free samples or full price after a celebrity visit. Expected benefit: Free samples give +8 reputation and +10 RP. Full price gives +10 percent cookies and -2 reputation. The risk accepted in this draft was: Flat +10 RP does not scale with late progress.

## Changelog entry
v64 Events: Influencer Visit: Offer free samples or full price after a celebrity visit.

## Deletion reason
RP reward did not scale with progress. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v64 and restore v63. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v64, in which case delete the saved text and start fresh. Concrete rollback for v64: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Offer free samples or full price after a celebrity visit.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v63.

## Checks for this version
- The diff above is complete for v64. No section outside the diff changes from v63.
- The rollback above returns to v63 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
