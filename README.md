# Sahulat: Home Services Web UI (HTML + CSS only)

Same Sahulat screens as the JavaScript version, rebuilt with **no JavaScript at all**. Just open `index.html`, no server needed.

## Pages

| File | Screen |
|---|---|
| `index.html` | Landing: header, hero with search box, 4 category cards, footer |
| `providers.html` | Provider listing, filters and profile |
| `booking.html` | Booking form with validation |
| `booking-success.html` | Success state |
| `bookings.html` | My Bookings with status chips |

## How each feature works without JavaScript

- **Category filter:** tab links like `#cat-health` plus the CSS `:target` and `:has()` selectors.
- **Area filter:** hidden radio buttons styled as chips, with `:has(:checked)`. Both filters combine (AND), and an empty-state message appears when no provider matches.
- **Provider profile:** a native `<details>` element (keyboard accessible).
- **Form validation:** HTML5 `required`, `pattern`, `minlength`, `min`/`max`, and the CSS `:user-invalid` selector for red fields and clear messages.
- **Responsive:** same CSS as the full version, checked at 375px, 768px and 1280px with no horizontal scroll.

## Limitations (honest notes)

- **My Bookings shows sample data.** Saving a booking needs JavaScript (localStorage) or a server, which this version does not have. The page says so.
- Submitting the form only goes to the success page. Nothing is stored.
- The hero search box does not filter results (text search needs JavaScript). Use the category cards and filters instead.
- The booking date limits (6 Dec 2026 to 4 Feb 2027) are fixed in the HTML.
- The area list in the form is the same for every provider.
- No Urdu/English toggle (it needs JavaScript to remember the choice).
- Filters use `:has()` and `:user-invalid`, so use a recent Chrome, Edge, Safari or Firefox.
- All provider data is synthetic.

## Design system

Sahulat Green `#1E7A3E`, Fresh Green `#2E9B4F`, Sahulat Blue `#1D5FA8`, Ink `#0F2A4A`, Mint `#F3F8F4`, White, body text `#2B3644`. Inter font, radius 8 to 12px, spacing in steps of 8px. Colours are proposed, not official Saylani brand values.

## AI tools used

Claude (Anthropic) generated the code and data. Declare your own use of AI tools and make sure you can explain every line before submitting.
