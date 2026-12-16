# Building layouts in a frame

Rules for the layers inside a frame or Riff. The user keeps editing your work
in Riffon's Layers and Properties, so build it the way a careful designer would
in a design tool: named, auto-laid-out and easy to change. Exact tags, styles
and limits come from `get_authoring_rules`.

## Use the app's system first

Before choosing any value, look for the app's own: a theme or tokens file, CSS
variables, a Tailwind config, a component library, or an existing capture
(`get_design` shows its styles). Use those colours, fonts, sizes, radii,
shadows and spacing. Riffon can't read `var()`, so write each token's resolved
value. Fall back to the defaults below only when the app has none, and keep to
whatever you choose across every frame in a round.

## Structure

- One root element per frame, sized to the frame.
- Use semantic tags where they fit: `header`, `nav`, `main`, `section`,
  `article`, `aside`, `footer`; `h1`–`h4` for headings in order; `p` for body;
  `ul`/`li` for lists; `table` for real tabular data. Riffon has no `button`,
  `input` or `a`: draw controls as `div` or `span` and name them.
- **Name every layer the user might select**, in the form the Layers panel
  reads well: "Header", "Nav / Item", "Card / Pro", "Button / Primary",
  "Field / Email". Text-only layers can stay unnamed; their text names them.
- Keep the tree shallow. Add a wrapper only when it does a layout job (a row,
  a stack, padding, a fill). No empty spacer elements.

## Auto layout with flex

Flex is Riffon's auto layout: Properties edits its direction, alignment, gap
and padding, so flex layouts stay editable.

- Every container of two or more children is a flex row or column.
- Space siblings with `gap`, not margins. Put space inside a container with
  `padding`, not margins on its children.
- Align with `alignItems` and `justifyContent`. Push an item to the far end
  with `justifyContent: "space-between"` on its row, not a fixed offset.
- Children fill (`flexGrow: 1`, or `alignSelf: "stretch"`) or hug their
  content; avoid fixed pixel widths inside a frame except for icons, avatars,
  thumbnails and fixed sidebars.
- Give `minWidth: 0` to a flex child holding long text, so it wraps instead of
  overflowing.
- Use grid only for true two-dimensional layouts with equal cells (galleries,
  calendars, card grids, dashboards of equal tiles). Properties edits flex, not
  grid, so a row of three cards is a flex row with `flexBasis` and `flexGrow`
  where that works.
- Use `position: absolute` only for overlays: badges, floating buttons,
  captions over images, close icons. Their parent gets `position: relative`.

## Sizing

- Set the frame's `width` and leave out `height`: the frame is made as tall as
  its content, from `html` or `layers`. Give a height only for a fixed screen
  size (a mobile viewport); if the content is taller, the result warns with
  both heights, so resize or let it fit.
- To resize a frame, use the `resize` edit alone: a root sized in pixels takes
  the new size too.
- Older Riffon versions make a `layers` frame without a height 300 px tall,
  and resize the root only where it equalled the old size. There, give layer
  frames a height and compare it with the root's box in `get_design`.
- Widths when the app gives none: 1440 desktop, 1280 laptop, 768 tablet,
  390 mobile. Use the app's own breakpoints when known. Each width is its own
  frame, named for it.
- Never give text containers a fixed height; it clips text when the user edits
  the copy.
- Keep body text to a readable measure: `maxWidth` around 640 px for paragraphs.

## Spacing

- Use one spacing scale. Without the app's, use 4, 8, 12, 16, 24, 32, 48, 64,
  96. No values off the scale.
- Related things sit closer than unrelated things: the gap inside a group is
  smaller than the gap between groups. A label sits closer to its field than to
  the previous field.
- Give each level one padding: every card the same, every section the same.
- Page margins: 16–24 on mobile, 32–48 on tablet, 48–96 on desktop.

## Typography

- The app's typefaces. Riffon loads no web fonts, so list the app's font first
  and a system fallback after it (`"Inter, -apple-system, system-ui,
  sans-serif"`); it renders only if installed on the Mac.
- Four to six sizes per frame. Without the app's scale: 12, 14, 16, 20, 24, 32,
  48. Body 16 on the web (never under 14); 12 only for captions and labels.
- Line height about 1.2 for headings and 1.5 for body.
- Two or three weights. Build hierarchy with size and weight before colour.
- Slightly negative `letterSpacing` (about -0.01 em to -0.02 em) on headings of
  32 px and above; positive only for small uppercase labels.
- Real copy in the app's voice, never lorem ipsum. Use realistic names and
  numbers, and show a long value where length matters.

## Colour and surfaces

- One accent colour for the primary action and active states; neutrals for
  everything else. Status colours only for status.
- Text contrast at least 4.5:1 for body and 3:1 for large text and controls.
- Radii from one small set, the same at each level. A nested corner's radius is
  the outer radius minus the padding between them.
- At most two shadow depths. Prefer a border or a change of surface colour to a
  shadow for separating content.

## Images and icons

- Photos and pictures: a box with `imageFill` (mode `fill`) and an
  `aspectRatio`, so they crop instead of stretch.
- Icons and other vectors (arrows, cursors, logos): layer trees have no `svg`
  layer, so send them as `html` with an inline `<svg>` (in a frame, or an
  `insert` edit); Riffon turns it into vector layers. Don't fake shapes with
  CSS borders. Keep one size per context (16, 20 or 24), coloured like the text
  beside them.
- Logos and avatars: fixed size, never stretched.

## Editing text

A `text` edit takes a text layer or an element that holds only text. When an
element also holds other layers, find its text layer's id in `get_design` (it
is the element's child) and edit that.

## Repeated items

For a list of cards, rows or items that share one structure, build one, then
copy it with a `duplicate` edit: each copy takes its own words (`text`, from
the old words to the new), styles and inner changes, and the result gives the
copies' layer ids. It keeps the copies identical in structure and the call
small. The frame grows to hold them when it fit its content before.

## States and variants

- Each state is its own frame or Riff (empty, loading, filled, error, disabled),
  not hidden layers in one frame.
- Interactive controls show their default state. Show hover, focus or pressed
  only when the round is about them, each as a separate frame.

## Check before handing back

- `render_design` and look at it.
- In `get_design`, compare each element's box with its parent's: a child
  extending past its parent is overflow, and edges that should line up share an
  `x` or `y`.
- Text: nothing clipped, nothing on one line that should wrap, no orphaned
  single words in headings where avoidable.
- Every value is on the scale, and every frame in the round uses the same ones.
