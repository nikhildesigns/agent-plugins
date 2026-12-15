---
name: explore-live-concepts
description: Build live, clickable concepts of a screen as routes in a git worktree and show them side by side on the Riffon canvas. Use for "make it clickable", "try two animated versions in the app", "prototype the onboarding flow", or ideas that need motion, transitions, scroll, dragging, reactive fields, changing data, WebGL or video. Static look-and-feel variations use riff-in-riffon instead.
---

# Explore live concepts

Read [working in Riffon](../../references/working-in-riffon.md), especially
opening app pages, [static or live](../../references/static-or-live.md), and
[presenting options](../../references/presenting-options.md) for naming,
ordering and notes on the canvas.
Call `get_authoring_rules` once per session.

## Example workflows

| Use case | Example request | Workflow |
| --- | --- | --- |
| Clickable variants | "Try two clickable versions of the checkout." | One worktree, `/concepts/checkout-a` and `-b`, one `open_app_page` call. |
| Motion | "Show three ways the card could animate in." | Three routes reusing the real card, each with its own motion. |
| Shared-code change | "Try the app in two themes." | One worktree per concept, each on its own canvas page; say so first. |

## 1. Make a worktree

- Find the branch the user is on in the folder Riffon shows
  (`list_designs` gives each page's folder and branch).
- Create a new git worktree from that branch, never from `main` unless that is
  the user's branch, on a branch such as `concepts/checkout`. Put it beside the
  repo, not inside it. Work on the current branch only when the user says so.
- Riffon reads git and never makes worktrees: you do.
- Install dependencies in the worktree if the app needs them.

## 2. Build each concept as a route

- By default one worktree holds every concept of a round, each as its own route:
  `/concepts/<name>-a`, `/concepts/<name>-b`, and so on, in the order you want
  them compared (closest to today's screen first). One install and one
  server serve them all, and the real screens stay as they were.
- Build each concept as a copy of the real screen from the app's shared
  components, so it looks like the app. Use realistic data.
- Only when concepts must change shared code differently (theme, navigation, a
  component used everywhere) make one worktree per concept. Say first that each
  will be on its own canvas page.
- Use `begin_agent_activity` with kind `changing_code` while editing, and renew
  it as you work.

## 3. Show them in Riffon

- Call `open_app_page` once with the worktree folder, every concept route, and
  a `sectionName` named after the exploration ("Checkout concepts"). Add the
  real screen's route too when comparing helps.
- Riffon shows them side by side on the canvas page for that worktree, a new
  page named after its branch, so the user's own page is untouched.
- Follow the `server` result (see the shared reference). If it is `stopped`,
  start the dev server in the worktree yourself.
- Call `reload_app_page` once your code is done.
- When a concept's point is an interaction, add a one-line note under its app
  frame saying what to try ("Drag a card to reorder"), as presenting options
  describes.

## 4. Hand back and port the pick

- Tell the user what each concept tries, where the worktree and branch are,
  and which canvas page shows them.
- When they pick one, port it into the real screen on their own branch (not a
  `/concepts` route), run the app's checks, and offer to remove the worktree and
  its branch. Ask before deleting either.
