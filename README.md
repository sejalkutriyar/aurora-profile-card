# Sejal Kumari | Developer profile

Open index.html in a browser. No installation, server, or API key is needed. The illustration, icons, styles and scripts are included in the file. Live movie search and external links require an internet connection.

## Design and implementation

- A single theme attribute controls the CSS color palette and the inline SVG aurora banner. Its particles follow the pointer, and reduced motion disables the drift and pointer effects. The toggle announces the next action. If local storage is unavailable, switching still works for the current page.
- The featured project opens in a native HTML dialog. It keeps keyboard focus inside while open and supports Escape. The project links to the Movie Discovery App source.
- Flexible widths, wrapping skill badges and reduced-motion styles support different screens and preferences.

## Checks

Chrome viewport widths tested with Playwright were 320, 390, 768 and 1440 CSS pixels. Checks covered horizontal overflow, dark mode after reload, switching back to light mode, opening with Enter, dismissing with Escape and closing by button.

To reproduce, resize the browser, toggle the theme, refresh, then use Tab and Enter to open Explore my project. Press Escape to return to the card.

## Live movie search

Open Explore my project and search for a film. Cinemeta receives the title and returns matches. Up to three results show posters, years and available IMDb ratings. The page caches up to 30 searches in memory, retries transient failures once and cancels pending requests on close or a new search. The linked original Movie Discovery project uses TMDB separately.

The first visit follows the system theme when storage is available. Short landscape screens from 650px wide use a side-by-side layout. Additional Chrome checks covered touch emulation across 13 sizes from 280 to 1920 CSS pixels, focus restoration after Escape, and horizontal overflow at 200% root font size on a 320px viewport.

