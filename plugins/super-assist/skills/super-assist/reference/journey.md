# journey [goal]

Drafts journeys from the page catalog: each a goal and 1 to 10 steps, every step a page the catalog has and optionally one action or field that page lends, or one tool it lends, which the step runs. They are created as `manual` drafts; a member sets the trigger and publishes them.

## 1. Connect and read

Follow [connect.md](connect.md). In one `execute`, `GET /api/v1/projects/{id}/pages` and `GET /api/v1/projects/{id}/journeys`, and return both. When the catalog is empty, or the scan has pages it lacks, run [sync.md](sync.md) first.

## 2. Draft

With a goal, draft one journey toward it. Without one, propose up to three goals an end user of this app would come for, unlike the existing journeys, each with three or four steps, and let the user pick.

A journey reads as a storyboard:

- the first step introduces the page it starts on, with no element;
- each later step points at one action or field, or runs one tool, on the page the previous step left the end user on or one it links to;
- a step's `path` and `element` come from the catalog: the page's `path`, and an element's `kind` and `name` from that page's `elements`;
- a `title` of up to 120 characters says what to do, a `body` of up to 1,000 says why, in the app's own words.

Show each draft's goal and its steps (path, element, title, and a run step's presets, asks and button) before creating it.

### Run steps

A step runs a tool when the page's work has no single element to point at, such as a list's filters: `"element": { "kind": "tool", "name": "filter_screens", "presets": { "page": 1 }, "asks": [{ "name": "status", "label": "Which status?" }], "button": "Show my screens" }`. The card shows the button, below an input for each ask; the tool runs only when the end user presses it, even with every argument preset, and the step passes when the tool answers without an error.

- Take the tool from the page's `elements` of `kind: "tool"`. Its `parameters` is JSON Schema. A tool whose `parameters` is `null` has never been reported: its page must be shown once in the running app, on a panel that reports tools, before a step can run it. Leave it out of the draft and say so.
- Each parameter is a preset, an ask, or left out, never two. Every parameter in `required` is preset or asked.
- A preset fixes the value in `presets`, by parameter name, of the type its schema says. Preset what follows from the goal: "Find your offline screens" presets `status: "offline"`.
- An ask puts a parameter to the end user: one of a list for an `enum`, whose options are the schema's values, yes or no for a boolean, a number, or text. Only those can be asked; an object or array is preset or left out. Ask what the end user chooses, up to 10, each with a `label` of up to 120 characters in their words: "Which status?", not `status`.
- `button`, up to 120 characters, says what pressing does: "Show offline screens". Without it the button reads the step's title.

## 3. Create

For each journey the user picked, `POST /api/v1/projects/{id}/journeys` with a `name` in lowercase letters, numbers and single hyphens, unique in the project, the `goal`, `trigger: "manual"` and the `steps`; all of them in one `execute`. A name already taken answers `409` `journey_name_taken`: pick another. A run step that doesn't fit its tool's parameters answers `400` `journey_step_unfit` with the reason: fix the step, or leave the tool out. Each answers `201` with the journey, its `state` `draft`: end users see nothing of it yet.

## Done

Done when every journey the user picked answered `201`. The hand-off names each draft, and says a member sets its trigger (`page` starts it once per end user on its first step's page) and publishes it on the project's **Journeys** page.
