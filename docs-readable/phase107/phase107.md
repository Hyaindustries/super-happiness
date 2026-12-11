# Phase 107: Minified, pretty printed, code golf, enterprise

## Minified and pretty printed in one file
The shipped file is readable and pretty printed. A second minified copy in the same file would hurt repair and review. The conflict is recorded in ASSUMPTIONS.

## Code golf
Core golf form: `c=0; setInterval(()=>c+=b,100); b.onclick=()=>c++`. This loses saves, tabs, and costs.

## Enterprise
The enterprise form is the full game script with named sections, DATA config, derived math, and save handling. Extra class layers were removed because they added no player value.
