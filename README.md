# Saurabh Jaju — 3D Carousel Portfolio (variant)

One self-contained static page. No build step, no external assets, no dependencies.

## Open it

Open `index.html` in any browser, or serve the folder with any static host
(Cloudflare Pages, GitHub Pages, Netlify) as-is.

## Concept

Projects sit on a real 3D carousel (`transform-style: preserve-3d`,
`rotateY(...) translateZ(...)` per card, radius computed from card width).
Rotate it by clicking a card, the ‹ › arrows, the numbered dots, swiping /
dragging, or the ← → keyboard keys. It always turns the short way round.
An optional auto-spin button is off by default and never auto-starts.
The front (selected) card is marked with a ✓ badge + thick border + label,
and its full details appear in the panel below, whose primary button is
always in the same position. Progress shows as "n of 6" plus a progress bar.

Cards: Beacon (live), VaultFind (live), 330 LeetCode Accepted,
CodeWithJazz (building in public), MCP Gateway work (proof of concept),
Java & Spring 10+ years. Status labels are honest — "Live" only where a
public link exists today; cards without one explain why there is no button.

## Standing rules built in

- **i18n:** English default, Hindi and Arabic (full RTL) in a visible picker.
  Locale is never auto-detected/switched. Choice persists in `localStorage`
  (`portfolio3d-lang`). Every user-facing string, including project text,
  form errors and empty states, is translated.
- **Theme:** Dark / System / Day (light), persisted (`portfolio3d-theme`),
  default System.
- **10 UX rules:** consistent primary-button position; labels above fields;
  errors explain the fix; scroll position preserved on language change and
  the back-to-carousel return; progress (n of 6 + bar); selected state is
  badge + border + label, not colour alone; destructive reset kept in its
  own separated footer zone; search empty state guides the next step;
  disabled submit explains why; line lengths capped at 68ch.
- **Accessibility/responsive:** 48px+ touch targets, visible focus,
  `aria-live` selection announcements, listbox/option roles, skip link,
  `prefers-reduced-motion` removes transitions and smooth scrolling,
  fluid card size down to phone width.

## Notes

- The "Say hello" form sends nothing anywhere; it builds a copy-ready
  message locally.
- Owner: Saurabh Jaju, Senior Software Engineer at Emirates, Dubai —
  Java / Spring / AI Agents / MCP, CodeWithJazz.
- Live links: Beacon https://beacon-ctm.pages.dev/ ·
  VaultFind https://vaultfind.pages.dev/
