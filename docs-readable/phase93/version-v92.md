# Phase 93: Version 92 artifact

Version: v92
Name: Themes and Formats: Chaos Draft

## Artifact diff from v91
- Chaos values are documented in modes-light-dark-chaos.md only.
- No chaos CSS ships in index.html.
- Simple palette (v90) remains governing.

Before this version the shipped-code shape matched v91 for every section not listed above. Only the lines above change. Apply the diff to the v91 file to rebuild v92.

## Rationale
A chaos draft tested maximum color and glow for contrast with the simple theme. In the Themes and Formats group, presentation drafts were judged against the simple palette and one file rule in this step. The benefit was concrete: Add rainbow gradients and glow to every card. Expected benefit: Rainbow gradients and card glow were recorded then rejected. The risk accepted in this draft was: Glow on every card removed hierarchy and readability.

## Changelog entry
v92 Themes and Formats: Chaos Draft: Add rainbow gradients and glow to every card.

## Deletion reason
Chaos theme was dropped for readability. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v92 and restore v91. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v92, in which case delete the saved text and start fresh. Concrete rollback for v92: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add rainbow gradients and glow to every card.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v91.

## Checks for this version
- The diff above is complete for v92. No section outside the diff changes from v91.
- The rollback above returns to v91 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
