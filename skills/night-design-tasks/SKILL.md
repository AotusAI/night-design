---
name: Night Shift Design Tasks
description: Night Shift design tasks with a rendered Done when check. Use when queueing accessibility, token, responsive, dark, component, RTL or watch work.
trigger: manual
---
# Night Shift design tasks

A design task runs overnight and is checked by rendering the app, not by a model. Its **Done when** is `aotus design verify <goal>`:

| Goal | Passes when |
|---|---|
| `a11y` | No serious or critical accessibility findings (axe, contrast, target size) |
| `responsive` | No horizontal overflow, overlap or clipped text at 390, 768 and 1440 px |
| `dark` | Contrast passes with the dark and the light color scheme |
| `rtl` | The right-to-left checks pass with `dir=rtl` |
| `tokens` | No off-system values; with `--visual`, at most 2% of elements change layout |
| `components` | No hand-built duplicates of design-system components; with `--visual`, the look does not change |
| `watch` | No serious design finding that is new since the task started |

How to write a good one:

1. Name the routes. "Fix accessibility on `/`, `/pricing` and `/checkout`" beats "fix accessibility". Put the same routes in the check with `--route`.
2. Keep the scope small enough for one night: a few pages, one goal.
3. Make sure the app starts with its dev command (`design.json` `devServer.command`), or pass `--start` and `--url`.
4. Add `--install-browser` so the job can fetch a headless browser.
5. Use `--max-drift <percent>` only when a token change is meant to move things.

The morning digest shows the check before and after the agent, and the review page shows before and after screenshots for 30 days.
