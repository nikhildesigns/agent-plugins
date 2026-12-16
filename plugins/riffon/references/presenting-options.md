# Presenting options on the canvas

How to lay out, name and annotate what you make so the user can compare it at a
glance and answer in one word. These rules sit on top of Riffon's own placement:
`riff_on_design` puts Riffs in rows of up to four, 80 px apart, inside a Section
with 80 px of padding, and a Section grows to keep that padding around anything
you add to it.

## When to make a Section

| Situation | Do |
| --- | --- |
| A set of Riffs | `riff_on_design` already makes one Section per call. Don't wrap it again. |
| Another round of Riffs on the same source | A new call, so a new Section beside the last one, named for what this round tries ("Hero: denser layouts"). Rounds stay separate and comparable. |
| Live concepts | Pass `sectionName` to `open_app_page`; it makes the Section. |
| Two or more related frames made from scratch (a flow, the screens of a feature, one screen at several widths) | Make them, then `create_section` with all of them, named for the set ("Onboarding flow"). |
| A reference or mood board | One Section for the board. |
| One frame on its own | No Section. Its name label is enough. |
| The user's own items | Never move them into your Section, and never wrap the source of your Riffs. Leave it where it is; the Section sits beside it. |

- Sections never nest. Use a group inside a Section for items that must move
  together (a frame and its note; `riff_on_design` groups a Riff with its note
  for you).
- Name a Section for what it explores, not for who made it: "Pricing card:
  emphasis", not "Claude's options" or "Riffs 2".
- Keep everything inside its Section's box. Before taking an item out, move it
  outside the box first.

## Naming frames and Riffs

The name label above each frame is the primary label. Make it carry the idea.

- Name the idea, in two to five words: "Split, photo right", "Bigger price,
  quieter features". Not "Option 1", "Variant B" or "Hero copy 3".
- With three or more options, start each name with a letter: "A · Split, photo
  right", "B · Centered, larger type". The user can then answer "go with B".
- Name states and widths plainly: "Empty", "Loading", "Error"; "Desktop 1440",
  "Mobile 390".
- Don't repeat the source's name in every Riff; the Section already says it.

## Ordering

- Left to right, from closest to the current design to the boldest.
- Group by the question being explored when one round mixes two ("layout" in the
  first row, "type" in the second); say so in the overview note.
- States in the order the user meets them: empty → loading → filled → error.
- Widths from widest to narrowest.
- If you recommend one, say so in the overview note and in chat. Don't reorder
  to put it first.

## Annotations

Annotations are text objects that comment on your work. They are canvas notes,
not part of the design, so the user must never mistake one for design content.

For Riffs, give notes in the `riff_on_design` call itself: `note` for the
Section's overview and `riffs[i].note` for a note under one Riff, each
`{ heading?, text }`. Riffon places, sizes and colours them, groups each Riff
with its note, and grows the Section. Make notes yourself with `create_design`
(`type: "text"`) only for work `riff_on_design` doesn't make: frames made from
scratch, a set you wrapped with `create_section`, or an app frame. If
`riff_on_design` rejects `note` (an older Riffon), make them yourself as below.

### When to add one

| Add | When | Not when |
| --- | --- | --- |
| **Nothing** (the default) | The names say enough and the differences are visible. | |
| **A note under a frame** | The difference is not visible: behaviour, motion, data it assumes, a trade-off, what it drops from the source, a dependency ("needs a new token"). | Restating the name, or describing what anyone can see. |
| **An overview note for the Section** | Three or more options, a recommendation, a question for the user, or a constraint you worked within ("kept the app's components; only layout changes"). | A single frame, or when the chat reply already says it and the user is looking at the chat. |
| **A note on an app frame** | A live concept whose interaction must be tried: "Drag a card to reorder." | |

If the user asks for no notes, or deletes yours, stop adding them.

### How to write one

- **A note under a Riff or frame:** one line of text, no heading. Lead with the
  point: "Trades scanability for density." Not "This option explores…". Add a
  `heading` only when the Riff needs a title of its own beyond its name, which
  is rare.
- **An overview:** a short `heading` naming the round ("Hero: three layouts")
  and `text` of one to three sentences: what the round explores, what you
  recommend and why, and what you'd like the user to decide.
- Name the part you mean ("the sticky footer"); agents can't draw arrows, so
  never write "see here" or "↑".
- Plain words, no bullets inside a note, no emoji.

### Where and how it looks

`riff_on_design` does all of this for its own notes. When you place notes
yourself, match it:

- **Under a frame:** 16 px below its bottom edge, left-aligned with it, as wide
  as the frame (give `width` so it wraps). Put it in the frame's Section
  (`groupId`), then group the note with its frame (`create_group`) so they move
  together.
- **Overview:** inside the Section, left-aligned with the first row and 64 px
  above it, which leaves room for the frames' name labels. At most 640 px wide
  (or the row's width, if narrower), so it reads as a paragraph, not a banner.
  The Section grows to keep its padding.
- **Never over a frame or app frame.** A note on top of a design blocks clicks
  and can be dropped into the frame as a layer.
- **Room:** rows are 80 px apart. If a note would come within 24 px of the row
  below, move the frames below down (`update_design` with `move`) before
  adding it.
- **Look:** the default text font (no font-family), line height 1.45, regular
  weight, in a muted colour that reads on the Section's fill (dark grey on a
  light fill, light grey on a dark one); headings in the strong text colour.
  Overview: heading 22 px semibold, text 16 px, 4 px apart. Note under a frame:
  text 15 px (heading, if any, 16 px medium, 2 px above it). Never the design's
  accent colour, its typeface or a size that competes with its text.

## Comparing with the source

- Riffs sit beside their source; don't copy the source into the Section.
- For live concepts, add the real screen's route to `open_app_page` when the
  user will want to compare against today's version, and name it "Current".
- Keep the options the same size as each other and as the source, so the eye
  compares content, not scale.

## Hand back in chat

After presenting, reply with: where it is (page and Section name), one line per
option using its letter and name, your recommendation if any, and the question
the user should answer.
