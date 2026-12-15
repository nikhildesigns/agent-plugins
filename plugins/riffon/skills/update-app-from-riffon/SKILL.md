---
name: update-app-from-riffon
description: Change the user's app code to match a design chosen in Riffon, or to keep the temporary edits the user previewed on a live app page. Use for "update the app to match this Riff", "apply what I changed in Riffon", "make the real header look like this frame", or "keep these style changes". Riffon never writes app files; this skill finds the source and edits it.
---

# Update the app from Riffon

Read [working in Riffon](../../references/working-in-riffon.md) first.

## Example workflows

| Use case | Example request | Workflow |
| --- | --- | --- |
| Match a Riff | "Update the app to match the Riff I picked." | `get_design` + `render_design` → find the screen via `cameFrom` → edit → `reload_app_page`. |
| Keep previews | "Apply the changes I made on the page." | `get_selection`'s `appPage` changes → source hints → edit → `reload_app_page`. |

Text notes beside a design are commentary, not part of it: read them for
intent and never build them into the app.

## 1. Read what to apply

Call `get_selection`.

- **A frame or Riff is selected:** read it with `get_design` and look at it with
  `render_design`. Its `cameFrom` says which app page, element and checkout it
  came from; that is where the change belongs.
- **Elements on a live app page are picked:** `appPage` lists them (picked
  `main` or `also`, and earlier picks still previewing with picked `false`).
  Each change gives a property's value without the preview (`from`) and with it
  (`to`). Text changes give the element's own words and the user's new words.
- If both are present or neither is, ask which to apply.

## 2. Find the code

- Work in the checkout the page shows (folder and branch from
  `get_selection`), not necessarily the session's folder.
- On a React app, an element may carry `source`:
  - `exact`: the element's JSX is written at that file, line and column.
  - `likely`: `madeBy` (often a library component) made it, and this is where
    it is used, so the change may belong in that usage's props or styles.
  - `name-only`: no place is known; search by component name.
  - `instanceOf`: the component this element is the outer element of.
  Start from the file given, then confirm by the element's classes and text,
  since the code may have changed.
- Without `source` (static sites, Universal mode), find the element by its id,
  classes, `data-testid`, text, role and breadcrumb.

## 3. Make the change

- `begin_agent_activity` with kind `changing_code`; renew it as you work.
- Translate the design into the app's own system (the reverse of
  [building layouts](../../references/building-layouts.md)): its tokens, variables,
  utility classes and components. Never paste computed pixel values where the
  app uses a scale or token, and never inline styles the app keeps in CSS.
- Change only what the design or previews changed. Mention anything you could
  not match exactly (for example a colour with no token).

## 4. Reload and ask

- Call `reload_app_page` once when your edits are done. For a Vite app it
  removes the temporary previews without reloading, so the user sees the app's
  own result. If it reports a Vite error, fix it and call again. Pass
  `reload: true` only when a Vite page did not update by itself.
- Ask the user to judge the result in the app frame, and to ask again to revise.
- Elements listed with `missing: true` were not found after the update; check
  whether your change replaced them.
