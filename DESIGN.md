# Design

A quiet, printed resume feel on screen. Light, neutral, one blue accent.

## Type

- Headings use Source Serif 4 at weight 600. Body text uses Source Sans 3, with weights 400, 600 and 700. Both are self hosted in fonts/.
- Scale on desktop is h1 48px, h2 30px, h3 20px and body 17px. On phones it's h1 36px, h2 25px, h3 18px and body 16px.
- Body text is capped at about 68ch. Headings use text-wrap balance and paragraphs use text-wrap pretty.

## Color

| Token | Value | Use |
|---|---|---|
| --bg | #ffffff | page |
| --bg-soft | #f5f6f8 | tags, phone menu pills |
| --text | #1f2328 | headings, strong text |
| --text-soft | #4b5563 | body copy |
| --text-muted | #5f6672 | dates, captions (5.9:1 on white) |
| --line | #e5e7eb | dividers |
| --accent | #1d4ed8 | links, buttons, active menu item, focus ring |
| --accent-soft | #e8efff | selection, active pill |

## Layout

- Single column, 880px max width.
- Sections are separated by thin rules. Entries inside a section are separated by top dividers, not boxed cards.
- The sticky menu is solid white. On phones it becomes a row of pills you can scroll sideways.

## States and motion

- Every link, button and summary has a visible focus ring with a 2px accent outline.
- Buttons get a darker shade on hover and press down 1px when active.
- Smooth scrolling and the menu scroll turn off when prefers-reduced-motion is set.
