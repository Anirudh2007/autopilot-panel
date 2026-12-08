# Panel design

The panel is the face of an autopilot, so it is styled as a cockpit mode-control panel: a matte grey enclosure,
one lit screen, and four hardware keys.

## Character
Instrument panel. Terse. Dependable at a glance from a phone.

## The one bold move
The dark screen is the only lit surface. State, the current step and today's run-time live there. Everything else
is flat matte panel and ink, so the eye lands on the screen first.

## Tokens (all in `:root` of index.html)
- Colour: panel greys (`--panel`, `--panel-2`, `--panel-3`, `--field`), ink (`--ink`, `--ink-2`), screen
  (`--screen`, `--glow`, `--dim`). State lamps `--green` / `--amber` / `--red` / `--off` mean running / needs you or
  slowing down / stopped / idle, and are never used for decoration. Amber is the one accent: things waiting on you.
- Type: Barlow Condensed for placards (headings, state, key labels), IBM Plex Sans for reading. Scale 1.25 on 16px:
  13, 16, 20, 25, 31, 39. Numbers use tabular figures.
- Space: 4px steps (4, 8, 12, 16, 24, 32).
- Shape: one 6px radius. Round only for lamps and count badges. Borders, not shadows; the keys keep a 3px travel shadow.

## Rules
- Phone first: the screen shows state, the current step and the day's gauge; details fold away. The four mode keys
  sit in one row, pause lengths in one scrollable row, so the inbox starts on the first screen.
- Lists are separated by rules, not boxed in cards. Only inbox items, which need an action, get a box; approvals get
  an amber edge.
- Copy is plain and calm: sentence case, no exclamation marks, buttons name what they do.
- New needs get a token, never a one-off value.
