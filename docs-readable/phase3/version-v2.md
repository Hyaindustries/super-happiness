# Phase 3: Version 2 artifact

Version: v2
Name: Click: Cookie Counter

## Full artifact
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Cookie Tycoon v2</title>
<style>
  body{margin:0;font-family:system-ui,sans-serif;background:#faf7f0;color:#2b2118}
  .screen{min-height:100vh;display:grid;place-items:center;text-align:center;padding:16px}
  #count{font-size:32px;font-weight:700}
  #rate{color:#7a6a58;font-size:14px;margin:4px 0 18px}
  #cookie{
    width:min(340px,78vw);height:min(340px,78vw);border-radius:50%;
    border:2px solid #a97c3f;background:#c98d4b;cursor:pointer;
  }
  #cookie:active{transform:scale(.97)}
  .hint{color:#7a6a58;font-size:14px;margin-top:14px}
</style>
</head>
<body>
<div class="screen">
  <div>
    <div id="count">0 cookies</div>
    <div id="rate">Click power: 1 cookie per click</div>
    <button id="cookie" aria-label="Bake a cookie"></button>
    <p class="hint">Click the cookie to bake. The counter stays at the top so you can watch progress without looking at the button.</p>
  </div>
</div>
<script>
"use strict";
let cookies = 0;
const countEl = document.getElementById("count");
function fmt(n){
  if(n < 1000) return String(Math.floor(n));
  const units = [[1e9,"B"],[1e6,"M"],[1e3,"K"]];
  for (const pair of units){
    if (n >= pair[0]) return (n / pair[0]).toFixed(1).replace(/\.0$/, "") + pair[1];
  }
  return String(Math.floor(n));
}
function render(){
  countEl.textContent = fmt(cookies) + (cookies === 1 ? " cookie" : " cookies");
}
document.getElementById("cookie").addEventListener("click", function () {
  cookies += 1;
  render();
});
</script>
</body>
</html>
```

## Rationale
Version 1 put the counter under the cookie. Players had to look down after each click. Version 2 moves the counter above the cookie and adds a fixed click power line. The counter now stays in the same place on every click. Number formatting with K, M, and B keeps large counts readable.

## Diff from v1
- Move the counter above the cookie.
- Increase the counter font size to 32px.
- Add a click power line under the counter.
- Reduce the cookie size from 420px max to 340px max so the counter fits without scrolling.
- Add a `fmt()` helper for K, M, and B suffixes.
- Add a `render()` function so the counter updates in one place.
- Add a hint sentence that explains why the counter sits on top.
- Keep the same click handler result: plus 1 cookie per click.

## Changelog entry
v2 Click: Cookie Counter: Add a cookies counter above the button.

## Deletion reason
A counter alone gave no reason to return. There were still no buildings, upgrades, saves, or goals. This version was deleted at publishing. The top counter idea was kept in the final merge.

## Rollback plan
Discard v2 and restore v1. Confirm that the counter returns under the cookie and that clicks still add 1. No save data exists in v2, so no localStorage cleanup is needed.

## Checks for this version
- The counter sits above the cookie.
- Clicks update the counter by 1.
- Counts at 1,000 and above show a K suffix.
- The embedded script passes a syntax check.
