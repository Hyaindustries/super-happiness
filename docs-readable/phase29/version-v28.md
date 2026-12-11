# Phase 29: Version 28 artifact

Version: v28
Name: Upgrades: Research Upgrade

## Artifact diff from v27
- Add u_rp cost 50000 cond totalBaked 10000 effect rpMult 2.
- Multiply (researcher RP + buildings*0.001) by rpMult in computeDerived.
- Show RP per second in the Research tab header.

Before this version the shipped-code shape matched v27 for every section not listed above. Only the lines above change. Apply the diff to the v27 file to rebuild v28.

## Rationale
Research points were slow without researchers, so a research rate upgrade was added. In the Upgrades group, one time boosts must be visible, affordable, and ordered, so upgrade changes were judged on reveal timing in this step. The benefit was concrete: Add Coffee for Researchers at x2 research points. Expected benefit: Coffee for Researchers doubles RP per second and rewards staffing the Lab. The risk accepted in this draft was: The rate change was not visible until the Research tab label was added.

## Changelog entry
v28 Upgrades: Research Upgrade: Add Coffee for Researchers at x2 research points.

## Deletion reason
RP income doubled with no visible rate change. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v28 and restore v27. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v28, in which case delete the saved text and start fresh. Concrete rollback for v28: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add Coffee for Researchers at x2 research points.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v27.

## Checks for this version
- The diff above is complete for v28. No section outside the diff changes from v27.
- The rollback above returns to v27 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
