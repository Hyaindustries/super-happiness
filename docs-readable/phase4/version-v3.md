# Phase 4: Version 3 artifact

Version: v3
Name: Click: Click Power One

## Full artifact
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Cookie Tycoon v3</title>
<style>
  body{margin:0;font-family:system-ui,sans-serif;background:#faf7f0;color:#2b2118}
  .screen{min-height:100vh;display:grid;place-items:center;text-align:center;padding:16px}
  .stage{position:relative;display:inline-block}
  #count{font-size:32px;font-weight:700}
  #rate{color:#7a6a58;font-size:14px;margin:4px 0 18px}
  #cookie{
    width:min(340px,78vw);height:min(340px,78vw);border-radius:50%;
    border:2px solid #a97c3f;background:#c98d4b;cursor:pointer;
    touch-action:manipulation;user-select:none;-webkit-user-select:none;
  }
  #cookie:active{transform:scale(.97)}
  .hint{color:#7a6a58;font-size:14px;margin-top:14px;max-width:420px}
  .floatnum{
    position:absolute;font-weight:700;color:#8a5a24;pointer-events:none;
    font-size:20px;text-shadow:0 1px 2px #fff;animation:rise 1s ease-out forwards;z-index:5;
  }
  @keyframes rise{to{transform:translateY(-80px);opacity:0}}
</style>
</head>
<body>
<div class="screen">
  <div>
    <div id="count">0 cookies</div>
    <div id="rate">Click power: 1 cookie per click</div>
    <div class="stage" id="stage">
      <button id="cookie" aria-label="Bake a cookie"></button>
    </div>
    <p class="hint">Click the cookie to bake. A floating +1 shows at the click point and fades in one second. The counter above the cookie is the permanent total.</p>
  </div>
</div>
<script>
"use strict";
let cookies = 0;
const countEl = document.getElementById("count");
const stageEl = document.getElementById("stage");
const CLICK_POWER = 1;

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
function spawnFloat(event){
  const span = document.createElement("span");
  span.className = "floatnum";
  span.textContent = "+" + CLICK_POWER;
  const rect = stageEl.getBoundingClientRect();
  let x = rect.width / 2;
  let y = 60;
  if (event && typeof event.clientX === "number" && event.clientX){
    x = event.clientX - rect.left;
    y = event.clientY - rect.top;
  }
  span.style.left = (x - 12) + "px";
  span.style.top = (y - 12) + "px";
  stageEl.appendChild(span);
  setTimeout(function(){ span.remove(); }, 1000);
}
document.getElementById("cookie").addEventListener("click", function (event) {
  cookies += CLICK_POWER;
  render();
  spawnFloat(event);
});
</script>
</body>
</html>
```

## Rationale
Version 2 updated the counter above the cookie, but the player got feedback only in that distant number. Version 3 adds feedback at the click point. Each click shows a floating +1 that rises and fades in one second. The counter still records the permanent total. The named CLICK_POWER constant makes the value easy to change in later versions.

## Diff from v2
- Wrap the cookie button in a positioned stage container.
- Add a floatnum style with a rise animation.
- Add a CLICK_POWER constant set to 1.
- Add spawnFloat(event) to create, position, and remove a +1 label.
- Position the label at the pointer when clientX is present.
- Fall back to the center of the cookie for keyboard activation.
- Remove each floating label after 1000 ms.
- Change the click handler to add CLICK_POWER instead of a literal 1.
- Add touch-action and user-select rules to the cookie.
- Keep the top counter, formatted numbers, and hint text from v2.

## Changelog entry
v3 Click: Click Power One: Make each click bake 1 cookie and show floating +1 text.

## Deletion reason
Floating text stayed too long on fast clicks. Rapid clicking stacked many labels over the cookie. The one second life was long at high click rates. This version was deleted at publishing. The floating label idea was kept in the final merge with the same one second life at the click point.

## Rollback plan
Discard v3 and restore v2. Confirm that clicks add 1 and update only the top counter, with no floating labels. No save data exists in v3, so no localStorage cleanup is needed.

## Checks for this version
- Each click adds exactly CLICK_POWER cookies.
- A +1 label appears at the click point.
- Keyboard activation shows the label at the cookie center.
- Each label removes itself after one second.
- The embedded script passes a syntax check.
