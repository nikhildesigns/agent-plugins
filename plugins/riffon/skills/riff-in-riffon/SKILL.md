---
name: riff-in-riffon
description: Make Riffs (static variations) in Riffon of a selected frame, a capture, or a section of a live app page. Use for "make three Riffs on this hero", "try variations of the pricing card", "riff on the habit setup section", or other requests for layout, type, colour, copy, spacing, imagery or state variations on the Riffon canvas. Clickable or animated concepts built in the app use explore-live-concepts instead.
---

# Riff in Riffon

Read [working in Riffon](../../references/working-in-riffon.md) for words,
activity and app pages, and [static or live](../../references/static-or-live.md)
when the request could mean either. Follow
[building layouts](../../references/building-layouts.md) for anything you add
inside a Riff and [presenting options](../../references/presenting-options.md)
for names, order, Sections and notes. Call `get_authoring_rules` once per
session before your first change.

## Example workflows

| Use case | Example request | Workflow |
| --- | --- | --- |
| Riff on a selection | "Make three Riffs on this hero." | `get_selection` → `get_design` → one `riff_on_design` call with three Riffs and their notes. |
| Riff on a live section | "Riff on the habit setup section." | `read_app_page` → `capture_app_elements` → riff on the capture. |
| Riff on a whole app page | "Riff on this page." (an app frame selected) | `read_app_page` → `capture_app_elements` with the page's top element → riff on the capture. |
| States | "Show the empty, loading and error states." | One Riff per state, in one call. |

## 1. Find the source

- Start with `get_selection`. Use the picked frame or capture when it fits.
- An app frame is a live page, not something you can riff on: capture it
  first. Never draw a new frame to stand in for it. With the app frame selected
  and nothing picked inside, the user means the whole page: capture its top
  element, or ask which part when the request names one.
- If the user names a design, find it with `list_designs` by name.
- If the user names part of a live app page:
  1. Read the selected app frame with `read_app_page`.
  2. Find the element: what the user selected on the page
     (`selectedLayerIds`) first, when it fits; otherwise by its name and
     component.
  3. Capture it with `capture_app_elements` and use the new capture as the
     source. Say which element you chose; ask only when two fit equally.
  4. If the frame is not loaded, say so. Do not ask the user to capture it.
- If nothing fits, ask what to riff on rather than guessing.

## 2. Plan the variations

- Call `begin_agent_activity` with kind `thinking`, the source's `pageId` and
  its id in `designIds`, as its own call before anything else (see showing
  your work). Renew it before writing the `riff_on_design` call; if three or
  more large Riffs would take minutes to write, make them in two calls.
- Read the source with `get_design`: its layers, ids and boxes. Reads are
  compact by default; on a large capture, pass `find` with the words of the
  part you need instead of reading it all, and `detail: "full"` only when you
  need every style.
- Give each Riff one clear idea, named for that idea; with three or more,
  letter them ("A · Split, photo right"). Vary what the request asks about and
  keep the rest the same, so the Riffs compare cleanly. Order them from closest
  to the source to boldest.
- Default to three Riffs when no number is given; the tool allows up to 12.
- Match the app: take colours, fonts and spacing from the source or the
  project's styles, not new ones, unless the request is to explore them.

### Edit the capture or rebuild?

Edit a copy of the source when its layers are a usable structure. Captures
already leave out hidden and hover-only layers, and keep videos and lazy images
as pictures.

- **Scaled:** when `capture_app_elements` says part of the capture is scaled on
  the page (its styles and `get_design` boxes disagree in size), capture it
  again with `realSize: true`. That takes the scaling out, so the capture is at
  its own size and edits behave.
- **Rebuild** with `layers` or `html` when a capture is mostly absolutely
  positioned; editing that is slower and breaks. Rebuild from what you see in
  `render_design`, reusing its image ids, colours and copy.

## 3. Make them in one call

Call `riff_on_design` once with every Riff. For each one, prefer `edits` (the
same edits as `update_design`, on a copy of the source, by the source's layer
ids) so the user's structure and names survive. Use `layers` or `html` only for
a deliberate new layout. A Riff with none of these is a plain copy, and Riffon
warns you about it: change it or delete it.

- **Repeated items** (cards, rows, list items): use a `duplicate` edit to copy
  one with each copy's own words and styles, instead of writing the same layers
  again. A frame that fit its content grows to hold the copies.
- **Notes** go in the same call, as presenting options says: `note` for the
  overview (for three or more Riffs, a recommendation or a question) and a
  one-line `riffs[i].note` only where a Riff's difference isn't visible.

The whole call is one undo step and lands in a new Section,
"Riffs of <source>", beside the source. Pass `sectionName` when a clearer name
helps.

## 4. Check and hand back

- `render_design` each Riff and fix overflow, clipped text or misalignment with
  `update_design` (using the revision from `get_design`).
- Read the call's `warnings` and fix what they name.
- `finish_agent_activity`.
- Tell the user where the Section is and, in Riffon's words, what each Riff
  tries, one line each by its letter, with your recommendation if you have one.
  Offer the next step: revise one, make the chosen one live
  (`explore-live-concepts`), or update the app to match it
  (`update-app-from-riffon`).

## Do not

- Do not edit the source when asked for Riffs, and do not call an in-place edit
  a Riff. Editing a design is `update_design`.
- Do not use `replace` on a Riff the user has already edited without asking.
