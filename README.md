# Design starter system

Easy to understand guidelines for a proper starter layout.

Live example: https://activelore.github.io/Design-starter-system/ss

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

1. Create root CSS tokens, including grid spacings, fonts and colors.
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
24. Use computed colors, with tint/shade/tone values as percentages with `color-mix()`, `hsl()` and `oklch()` from a base color to achieve a thematic color scheme with ease. In this way, you can set a main color, and derive all tints, shades and values from a single color. No more guessing.
25. Properly reset all text margins on paragraphs with: `text-box: trim-both cap alphabetic; margin: 0;`

See the CSS stylesheet for a good example of all these guidelines.

[1] https://en.wikipedia.org/wiki/Principles_of_grouping

### Helpful keywords

Over the years I have come up with these guidelines for aiding the creative process:

```
Theme: create overview by aligning elements, create similarity.
Logo: Logos, Art Authority -> see emotion.
Emotion: What emotion/thought do you want to convey through art/photography?
Context: design/meaning changes when context changes
Contrast: dark against light or light against dark. (see tint/tone)
Uniformity: Create similarity.
Patterns: natural patterns create intricacies
Proportion: Proportionize, guides
Similarity: similar patterns/palettes add to one another
Tint/Shade: creates an emotion, atmosphere or taste
Color: Can be used to create (high/low) contrast
Swatch: Use golden mean: In between 5 to 8, or 8 to 2, where inside 2 one can produce a 5.
Tone: The strength of the emotion
Background: Unity, similarity
Pattern/Shape: a baseline, carrier for emotion: square vs round.
Comparison: never compare different items, respect context
Arrangement: a play between all the above items
Perspective: smaller things require more contrast to create clarity
Quality: Looks good in any situation, place or proportion
Scale: can you scale the art down and up, without losing the quality? (see quality/color)
Icon: Condensed information that sums up the whole.
Iconography: familiarity. -> discography.
Header: Logos + Background/Contrast + Expression + Typography = Summation.
Timeslot: a creative project takes at least 3 months (from start to finish)
Composition: arrange items on paper, before committing a concept.
Photography: Light placement, see tint/shade
Concept: create a concept, before doing the final art
Curating: Place similar items of a project next to each other, to curate them. (lightbox)
Post-processing: adjust by checking each item of the above list
Finalizing: further commit the concept, detailization, embellishing, typography
```
