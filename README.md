# Design starter system

Easy to understand rules for a proper starter layout.

### Design choices

> As general advice: less is often more, except for space.

1. First make thumbnail sketches on paper to see how the intended design works when small.
2. Then copy the design in a graphic editor and make it in black and white.
3. If it looks good in tonal value, try adding colors slowly.
4. When choosing colors, understand that colors will make it thematic: it narrows your options. 
5. Less colors means broader options, i.e. the site can "hold" more.
6. Use (white) space generously
7. Try variations of grids, later on, we can use CSS grids to actually code it.

### The CSS building

> As general advice: create a `grid` first, and avoid adding margin hacks early on.

1. Create root CSS tokens, including grid spacings, fonts and colours.
2. Start with a grid.
3. Then inside each grid use flexboxes.
4. On small screens, collapse the grid to one column with a media query.
5. If something feels off, change the root variables first. Add a margin only as a last resort.
6. Use `calc()` to calculate the root grid spacing tokens from one fixed base instead of typing them.
7. Leave default margins and padding on text elements.
8. Reset body margins and padding to zero.
9. Set `box-sizing: border-box` so padding doesn't widen elements.
10. From then on, use padding to create inner space.
11. Only use further margins to fix things that can't be fixed otherwise (hacks).
12. Set font sizes as `var` tokens in the root too, using rem.
13. Keep default headings as much as the design allows.
14. Use HTML5 where possible: `section`, `article`, `nav`, `header`, `footer`.
15. Avoid inline scripts and CSS.
16. Think in rows and columns, and group things. A lot of horizontals next to verticals can fight each other.
17. Pay attention to the Gestalt rules of proximity, similarity, closure, continuation and form. [1]
18. Try not to fix a layout with margin hacks. If something feels off, change the root variables first.
19. Use labels with `for` attributes near form fields.
20. Use headings sparingly, and don't group them. They mark something important.
21. `display: flow-root` is the newer version of the old hackish clearfix: it gives a div its own block formatting context.
22. Use `clamp()` for sizes that scale with the screen within limits: `font-size: clamp(1rem, 0.9rem + 0.5vw, 1.25rem)`.
23. Let columns wrap by themselves: `grid-template-columns: repeat(auto-fit, minmax(min(300px, 100%), 1fr))`.

[1] https://en.wikipedia.org/wiki/Principles_of_grouping
