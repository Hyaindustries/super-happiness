# ASSUMPTIONS: conflicts and resolutions

## Conflicts
- 101 versions, each in its own reply, cannot fit in one reply. Resolution: record versions in files and do work phase by phase on CONTINUE.
- Review after every line cannot fit here. Resolution: keep review notes as documents.
- A whole site in Whitespace cannot run in a browser. Resolution: keep the Whitespace text and give a readable English translation. The working game stays HTML.
- Brainfuck CSS cannot style a page. Resolution: record the port and its limit. Real CSS stays in the HTML file.
- TypeScript, JSX, Sass, and a bundler conflict with no build step. Resolution: use vanilla HTML, CSS, and JavaScript.
- A framework with no dependencies conflicts with the single file rule. Resolution: load no framework.
- Embedded DATA conflicts with fetching DATA from an API. Resolution: keep DATA embedded. No fetch.
- A database with no backend has no server to query. Resolution: use localStorage only.
- Offline play conflicts with real time multiplayer. Resolution: ship offline progress only.
- 100 locales conflict with English copy only. Resolution: keep locale keys, keep English copy.
- Auth with no login and payment with no provider would add dead buttons. Resolution: add neither.
- A 1M row seed would harm load time. Resolution: do not ship it.
- A code review after every line, and 101 text replies, exceed one turn. Resolution: the docs folder is the record.

## Standing rules
- No em dashes in user text.
- One phase per reply. End with the exact phase line when in MAX-CHURN MODE.
- A working single file game wins every direct conflict.
