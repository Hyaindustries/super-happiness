# Phase 83: Version 82 artifact

Version: v82
Name: Interface: Memory Panel

## Artifact diff from v81
- memorySnapshot reads usedJSHeapSize, totalJSHeapSize, jsHeapSizeLimit.
- Header shows MB used / limit plus save size when heap exists.
- Update memory on a 1000 ms interval separate from the game tick.

Before this version the shipped-code shape matched v81 for every section not listed above. Only the lines above change. Apply the diff to the v81 file to rebuild v82.

## Rationale
Memory use was requested on the site itself, so a header memory stat was added. In the Interface group, the player reads rates constantly, so interface changes were judged on header clarity and small screens in this step. The benefit was concrete: Show JS heap use from performance.memory in the header. Expected benefit: performance.memory shows used heap and limit in the header every second. The risk accepted in this draft was: Browsers that hide heap showed a blank stat in this draft.

## Changelog entry
v82 Interface: Memory Panel: Show JS heap use from performance.memory in the header.

## Deletion reason
Blank on browsers that hide heap values. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v82 and restore v81. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v82, in which case delete the saved text and start fresh. Concrete rollback for v82: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Show JS heap use from performance.memory in the header.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v81.

## Checks for this version
- The diff above is complete for v82. No section outside the diff changes from v81.
- The rollback above returns to v81 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
