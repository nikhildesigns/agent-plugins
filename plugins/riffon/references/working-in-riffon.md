# Working in Riffon

Shared guidance for every Riffon skill. Riffon's MCP tools may carry a
client-specific prefix, such as `mcp__plugin_riffon_riffon__list_designs`.

## The rules come from the app

Call `get_authoring_rules` once per session, before your first create or edit.
It is versioned with the installed Riffon and owns the exact shapes: layers,
supported tags and styles, edit types, image sources, limits and Section
behaviour. These skills cover when and how to go about a job; when they and the
rules disagree, the rules win.

## Older Riffon versions

Tools arrive with Riffon releases. If a tool a skill names is not in your tool
list, skip that step rather than imitating it: for example, without
`begin_agent_activity` just do the work, and without `capture_app_elements` ask
the user to capture the section in Riffon. Mention once that updating Riffon
adds the missing step.

## Words to use with the user

| Say | For |
| --- | --- |
| frame | an editable HTML/CSS design with its name above it |
| capture | a frame taken from an element or page of the user's app |
| Riff | a variation made with `riff_on_design`, linked to what it riffs on |
| app frame | a live page of the user's app on the canvas (never editable by you) |
| text, rectangle | canvas objects placed on their own |
| group, Section | an invisible grouping; a named box with its own fill |

"Design" is only the tools' word: never say it to the user. Each design's and
group's `callItA` field gives the right word.

## Where your work goes

- You work in the saved Riffon project that your session's folder belongs to,
  or, when it belongs to none, the project in front. When another project is
  in front, or the user is on the Home page, your changes go to your project in
  the background and it gets a tab; tell the user the tab is there.
- While a design activity (`thinking` or `designing`) is going, you stay in its
  project, whatever tab the user opens and even on the Home page. A project you
  chose with `use_project` stays yours until you disconnect.
- When the user asks you to work somewhere else, call `use_project` first: the
  project they have open (even an empty one), another saved project by name,
  or a folder you made for explorations. `use_project` with no input says where
  you work and lists the user's projects. `list_designs` notes when the user
  has a different project open than yours; ask before switching if it's unclear
  which they mean.
- Riffon never switches projects by itself, never edits app source and never
  runs git. You change the app in your own workspace.
- Each canvas page shows one checkout (the main folder or a worktree).
  `list_designs` and `get_selection` give each page's folder and branch, and
  each capture's or Riff's origin (`cameFrom`). Edit code in that checkout.
- New designs go on the page the user is viewing unless you pass `pageId`.
  Use `create_canvas_page` for work of your own, such as an exploration, so the
  user's page is not disturbed.

## Show your work

The user sees your avatar on the tab bar and the page you work on. Thinking is
the first thing they see, so never skip it.

1. **Think first, on its own.** Call `begin_agent_activity` with kind
   `thinking` as soon as you start working out a design, before reading
   further or writing anything. Send it as its own call and wait for its
   result: never in the same batch as a change, or the change can land first
   and the user never sees you thinking.
   - Pass `pageId` and, in `designIds`, what you are working from or will
     change (the source of your Riffs, the frame you will edit). Riffon outlines
     those with "thinking"; with no `designIds` only your avatar shows it.
   - Don't start with `designing`. Your first change turns `thinking` into
     `designing` by itself.
   - Use `changing_code` instead before editing the app's files.
2. **Keep it alive.** Any Riffon call renews it, and it lasts about five
   minutes after the last one, so it holds while you write a large call.
   - Call `renew_agent_activity` only across a quiet stretch longer than the
     `renewWithinSeconds` it returns, such as a long think or code edit with no
     Riffon calls.
   - If a call that would take longer than that is coming (many large Riffs),
     split it into smaller calls.
   - If a renew answers that the activity has ended, call
     `begin_agent_activity` again before your next change.
   - Older Riffon versions end an activity about two minutes after its last
     renewal, and only `renew_agent_activity` renews it: there, renew before
     every large call.
3. **Finish.** `finish_agent_activity` when that run of work ends, on success
   or failure. `reload_app_page` ends a `changing_code` activity by itself.

For work that starts on a new canvas page, call `create_canvas_page` first,
then begin your activity with the `pageId` it returns.

## Opening app pages

`open_app_page` shows pages from a folder, and the folder decides the project:
Riffon finds the one for that repo, or makes one for it. Without `folder` it
uses the folder of the project you work in, else your session's folder. To
explore an app live while you design in a project without it (an empty one,
say), pass the app's folder: the pages go to the app's own project, not the one
you design in.

Riffon never switches projects. In the project in front the pages show at once;
any other project, or one Riffon just made (`made: true`), gets them in the
background with a tab. A worktree no page shows yet gets a page of its own,
named after its branch. The `server` result tells you what to do next:

| Result | Meaning | You |
| --- | --- | --- |
| `ready` | the page is showing | ask the user to look at it |
| `asking` | the user must agree to start the app's servers | tell them to approve in Riffon |
| `starting` | the page loads once the server answers | wait; nothing to do |
| `stopped` | nothing is starting it | start the dev server in that folder yourself |
| `waiting` | added to a project in the background | tell the user to open its tab; do not call again |

Riffon 0.11.0 and earlier ask instead for a folder in no saved project or a
worktree no page shows: the result is `asked` and a waiting tab appears (tell the
user to open it, and don't call again), and if they choose Not now it arrives
as `userAnswers` in your next Riffon result (ask in chat whether to open it
later).

A screen the app shows without changing its address is a view:
`list_app_pages` lists the views Riffon has seen, and `open_app_page` takes one
as `{ route, view }`.

## What works in the background

You can read and change designs, and add frames and pages, in a project that
is open in the background. Reading and capturing a live app page
(`read_app_page`, `capture_app_elements`) works only in the project in front:
if it refuses, ask the user to open that project's tab and select the app
frame, then try again.

`get_selection` reads the project in front. If it comes back empty while you
expected a selection, the user may have another project open: say which project
your session belongs to and ask them to switch to it.

## When a call says no project is open

A call made while a project opens waits for it, or says it is still opening:
then try again in a moment. If a call says it has nowhere to work, it says
what Riffon shows (such as the Home page, with or without a project kept
behind it) and lists the saved projects: call `use_project` with the one the
user means, by name, and work there in the background, or ask them which one.
On Riffon 0.11.0 and earlier, check once with `list_designs` first: if it reads
a canvas, the project was still opening, so retry the change once.
When your session's folder belongs to a saved project, your work goes there,
not to whichever project happens to be open.

## When Riffon is not reachable

If the tools are missing or every call fails to connect:

- Riffon must be installed at `/Applications/Riffon.app` and running.
- **Allow agents** must be on in Riffon's Settings.
- Remove any older manual registration (`claude mcp remove riffon -s user`, or
  `codex mcp remove riffon`) so the tools are not listed twice.

Report the problem; do not fall back to editing files that look like Riffon's
own storage.
