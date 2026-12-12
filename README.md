# Night Shift design templates

Seven Night Shift task templates for design work. Each one fills the task composer with a prompt and a **Done when** check, `aotus design verify <goal>`, that renders the app in a headless browser and passes or fails without a model:

- Fix accessibility across the app (`a11y`)
- Apply token changes everywhere (`tokens --visual`)
- Make these screens responsive (`responsive`)
- Add a dark theme (`dark`)
- Migrate to the design system (`components --visual`)
- Right-to-left pass (`rtl`)
- Watch for design regressions (`watch`)

You read and edit the prompt and the check before the task is queued. The check runs only in the Night Shift job sandbox. The morning digest shows the verdict before and after the agent, and the review page shows before and after screenshots.

The `night-design-tasks` skill explains how to write a good design task.

Templates appear in `aotus night templates` and fill `aotus night add --template night-design:<id>`.
