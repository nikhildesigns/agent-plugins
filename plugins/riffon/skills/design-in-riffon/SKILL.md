---
name: design-in-riffon
description: Create or edit frames, text, rectangles, images, groups and Sections on the Riffon canvas. Use for "mock up a settings screen in Riffon", "lay out these images as a moodboard", "add a frame with the new empty state", "tidy these into a Section", or editing an existing frame in place. Variations of an existing frame use riff-in-riffon; clickable concepts use explore-live-concepts.
---

# Design in Riffon

Read [working in Riffon](../../references/working-in-riffon.md) first. Build
every frame by [building layouts](../../references/building-layouts.md), and
name, group and annotate sets by
[presenting options](../../references/presenting-options.md). Call
`get_authoring_rules` once per session: it owns the layer shape, supported tags
and styles, image sources and limits.

## Example workflows

| Use case | Example request | Workflow |
| --- | --- | --- |
| New screen | "Mock up a settings screen." | Read the app's styles → `create_design` with a frame → `render_design`. |
| Edit in place | "Make this card's title bigger." | `get_design` → one targeted `update_design`. |
| Board | "Put these screenshots in a Section." | `create_design` rectangles with `imageFill` → `create_section`. |
| Own page | "Explore some navigation ideas somewhere else." | `create_canvas_page`, then design there with `pageId`. |

## Make it look like the app

Before a new frame, find the app's system as building layouts describes and use
its values. Make a frame for vague requests ("a heading") unless the user asked
for text on the canvas.

## Create

- `begin_agent_activity` with kind `thinking` as its own call, then create.
  For a new page, `create_canvas_page` first and begin with its `pageId`.
- `create_design` with `layers` or `html` (inline styles or a `<style>` block;
  inline `<svg>` icons become vector layers, which is the only way to add
  vectors). A frame and `replace` need exactly one top-level element. Leave out
  `height` so the frame fits its content; see building layouts.
- Use `imageFill` on a box for photos; reuse ids from `list_images` instead of
  sending an image again. Images must be links to the image itself, data URLs
  or files inside the project's folder.
- Place new work with `x` and `y`, or let it go beside the selection. Use
  `groupId` to add it to a group or Section.

## Edit

- Read with `get_design` first and keep its revision.
- Prefer targeted edits (`style`, `text`, `imageFill`, `insert`, `duplicate`,
  `remove`, `renameLayer`, `move`, `resize`) so the user's layers and ids
  survive. Use `replace` only for a full redesign the user asked for.
- On a large design, read only the part you need with `get_design`'s `find`.
- Send related changes in one `update_design` call: one undo step.
- If it reports the design changed, the user edited it: read again and reapply.
- Use the boxes from `get_design` to catch overflow and misalignment.

## Organize

- `create_group` for items that move together; `create_section` for a named,
  filled box, when presenting options says a set needs one. `update_group`
  adds, removes, resizes or ungroups.
- Move an item outside a Section's box before taking it out of the Section, or
  the user's next drag puts it back.

## Finish

`render_design` to check the saved result, `finish_agent_activity`, then tell
the user what you made and where, in Riffon's words.
