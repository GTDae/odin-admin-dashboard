# odin-admin-dashboard

The Admin Dashboard project from [The Odin Project](https://www.theodinproject.com/lessons/node-path-intermediate-html-and-css-admin-dashboard), the last project of Intermediate HTML and CSS. A dashboard page laid out with CSS Grid.

![The admin dashboard with a sidebar, a header and project cards](docs/screenshot.jpg)

**Live:** https://gtdae.github.io/odin-admin-dashboard/

The course's design is a light blue dashboard of made-up projects. Mine keeps that layout and shows **my own Odin Project work**: the six cards are six of my projects from the later courses, each with the course it belongs to and working links to the repo and the live site. The Trending panel lists four of the NodeJS projects. The content was refreshed on 8 December 2026, when the cards first showed only the Foundations projects.

## Grid, all the way down

The brief says to lean on Grid for most of the layout. Everything here is Grid. There is no flexbox on the page.

| Where | Grid |
|-------|------|
| `body` | `17rem 1fr` columns, `auto 1fr` rows. The sidebar spans both rows |
| Sidebar | Brand row, then navigation. Each link is `2.5rem 1fr`: an icon column and a label |
| Header | `1fr auto` columns, two rows: search and user, greeting and buttons |
| Buttons | `repeat(3, 1fr)`, so all three are the width of the widest |
| Main | `1fr 18rem`. Projects span both rows, the two panels stack in the second column |
| Cards | `repeat(auto-fit, minmax(17rem, 1fr))`. The card count per row follows the window |
| One card | `auto 1fr auto` rows. The `1fr` row pins every footer to the bottom |
| Avatars | `place-items: center` to centre the initials |

## Other choices

- **Icons** are [Material Design Icons](https://pictogrammers.com/library/mdi/) (Apache 2.0), inline as SVG with `fill: currentColor`, so one CSS colour change recolours them.
- **Icon-only links and buttons** have an `aria-label`, and the icons themselves are hidden from screen readers.
- **No images.** Avatars are initials in a circle.
- **Colours** are GTHD's Ink Black, Panel and Signal Green.
- **Narrow windows.** The brief does not ask for a responsive page. It still should not run off the side of a small window, so three media queries were added later: under 64rem the header tightens, under 56rem the sidebar becomes a block above the page, and under 40rem the two panels move below the projects.
- The buttons, navigation links and search box do nothing. It is a layout project.

## Checked

8 structure checks in jsdom, and measurements in headless Chrome: grid track sizes, the footers of each card row sitting on the same line, and no sideways scroll at 1440px and 1000px wide.

After the narrow window fix, the page was loaded in real Chrome at seventeen widths from 1440px down to 360px. None of them scrolls sideways. Before the fix the header overflowed at about 950px.
