# Phase 2: Version 1 artifact

Version: v1
Name: Click: Giant Cookie Screen

## Full artifact
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Cookie Tycoon v1</title>
<style>
  body{margin:0;font-family:system-ui,sans-serif;background:#faf7f0;color:#2b2118}
  .screen{min-height:100vh;display:grid;place-items:center;text-align:center}
  #cookie{
    width:min(420px,80vw);height:min(420px,80vw);border-radius:50%;
    border:2px solid #a97c3f;background:#c98d4b;cursor:pointer;
  }
  #cookie:active{transform:scale(.97)}
  .n{font-size:28px;font-weight:700;margin-top:16px}
</style>
</head>
<body>
<div class="screen">
  <div>
    <button id="cookie" aria-label="Bake a cookie"></button>
    <div class="n" id="count">0 cookies</div>
    <p>Click the cookie to bake.</p>
  </div>
</div>
<script>
"use strict";
let cookies = 0;
const countEl = document.getElementById("count");
document.getElementById("cookie").addEventListener("click", function () {
  cookies += 1;
  countEl.textContent = cookies + (cookies === 1 ? " cookie" : " cookies");
});
</script>
</body>
</html>
```

## Rationale
This version tests the core action alone. One large target removes doubt about what to press. A counter gives immediate proof that the click worked. No other systems exist yet, so any failure points to the click handler or the counter update.

## Diff from the empty template
- Add a full screen centered layout.
- Add one cookie button with a brown CSS circle.
- Add a counter element under the cookie.
- Add a click listener that adds 1 and updates the counter text.
- No buildings, upgrades, saves, tabs, or styles beyond the circle.

## Changelog entry
v1 Click: Giant Cookie Screen: Replace all UI with one full screen cookie button.

## Deletion reason
No goals, buildings, or saves existed. The player had no reason to return after the first clicks. This version was deleted at publishing and its click idea was kept in the final merge.

## Rollback plan
Discard v1 and restore the empty template. Re-open the file and confirm a blank page with the title. No save data exists in v1, so no localStorage cleanup is needed.

## Checks for this version
- The cookie is a real button.
- Clicks increase the counter by 1.
- The page loads with no script errors in a syntax check.
