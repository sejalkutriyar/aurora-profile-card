# Sejal Kumari | Developer profile

Open index.html in a browser. No installation, server, or API key is needed. The illustration, icons, styles and scripts are included in the file. External links require an internet connection.

## Design and implementation

- A single theme attribute controls the CSS color palette and the inline SVG aurora banner. Its particles follow the pointer, and reduced motion disables the drift and pointer effects. The toggle announces the next action. If local storage is unavailable, switching still works for the current page.
- The featured project opens in a native HTML dialog. It keeps keyboard focus inside while open and supports Escape. The project links to the Movie Discovery App source.
- Flexible widths, wrapping skill badges and reduced-motion styles support different screens and preferences.

## Checks

Chrome viewport widths tested with Playwright were 320, 390, 768 and 1440 CSS pixels. Checks covered horizontal overflow, dark mode after reload, switching back to light mode, opening with Enter, dismissing with Escape and closing by button.

To reproduce, resize the browser, toggle the theme, refresh, then use Tab and Enter to open Explore my project. Press Escape to return to the card.

## Interactive demo

Open Explore my project and search twice. A simulated timeout is followed by a successful retry, then the second search reuses the saved movie. The demo resets on close and makes no live API calls.

The first visit follows the system theme when storage is available. Short landscape screens from 650px wide use a side-by-side layout. Additional Chrome checks covered touch emulation across 13 sizes from 280 to 1920 CSS pixels, focus restoration after Escape, and horizontal overflow at 200% root font size on a 320px viewport.

