# Phase 75: Version 74 artifact

Version: v74
Name: Prestige: Prestige Confirm

## Artifact diff from v73
- confirm() message includes gain and (gain*10) percent forever text.
- Text lists cookies, buildings, upgrades, staff, research, and loans as removed.
- Cancel changes nothing. Confirm replaces state and saves.

Before this version the shipped-code shape matched v73 for every section not listed above. Only the lines above change. Apply the diff to the v73 file to rebuild v74.

## Rationale
Rebrand had no guardrail, so a confirmation lists what resets before points are granted. In the Prestige group, prestige ends a run, so prestige changes were judged on gain math, persistence, and confirmation text in this step. The benefit was concrete: Confirm rebrand and list what resets. Expected benefit: Confirm text states gain, bonus percent, and removed systems including loans. The risk accepted in this draft was: An early draft omitted loan debt from the reset list.

## Changelog entry
v74 Prestige: Prestige Confirm: Confirm rebrand and list what resets.

## Deletion reason
Confirm text omitted loan debt removal. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v74 and restore v73. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v74, in which case delete the saved text and start fresh. Concrete rollback for v74: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Confirm rebrand and list what resets.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v73.

## Checks for this version
- The diff above is complete for v74. No section outside the diff changes from v73.
- The rollback above returns to v73 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
