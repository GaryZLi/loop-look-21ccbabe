# Preview capability baseline — 2026-11-28

Measured against https://preview.stayloopd.com using Chrome for Testing (bundled Chromium 1234), with a newly seeded throwaway qa-appearance owner. No product or library changes.

## Current render

Create and Edit use the live Loop page. Today's top bar is Close / Preview / Create (or Save), not the older bottom action bar described in the plan's baseline. Default theme is Sage; default title face Newsreader; invitation treatment Iridescent glass. The main page keeps Details, Timeline, Good to know, date/place, optional description, RSVP, and Appearance. Empty cover invitation is Add photos / Choose up to 4 from your library. Title limit is 120 characters.

## Appearance capabilities

Theme opens a full sheet and displays all 16 options in named families: Solid (Midnight, Emerald, Garnet), Gradient (Nightfall, Plum Dusk, Candy), Vibe (Sage, Cool Zen, Coquette, Aurora), Backdrop (Starlight, Rainfall, Snowfall), Glow (Candlelight, Lagoon, Pearl). Theme updates live; Cancel restores the appearance at opening, Done keeps it. Backdrop motion remains part of the appearance.

Title font picker offers Normal / Large / X-Large and these 23 faces: Great Vibes, Playfair Display, Cormorant Garamond, Dancing Script, Montserrat, Parisienne, Allura, Lora, Pinyon Script, Alex Brush, Sacramento, Pacifico, Libre Baskerville, EB Garamond, Cinzel, Josefin Sans, Tangerine, Abril Fatface, Outfit, Newsreader, Sorts Mill Goudy, Caveat, Mono. Gary's approved plan explicitly removes the size control and trims the current font catalog while preserving legacy rendering.

Title color supports theme, swatches, custom, and recent colors (DraftAppearanceSheets / ColorPicker). Preserve those capabilities under the approved contrast guard.

The current Invitation picker has 16 treatments, rather than one: Glass (Iridescent glass, Rose glass, Amber smoke, Ocean glass), Watercolour (Lavender wash, Sage wash, Coral wash, Indigo ink), Pastel (Mint lilac, Peach butter, Sky blush, Sorbet), Letterpress (Letterpress, Ink press, Contrast press, Charcoal press). Gary explicitly replaces the picker with automatically matched envelope + editable invitation letter.

## Cover capabilities

Photos upload directly into the page's cover canvas, maximum four. For three photos, the arrangement toolbar offers Large on the left, Large on the right, Large on top, Large at the bottom. Source layout IDs are full, cols, rows, quad, featLeft, featRight, featTop, featBottom; choices depend on photo count. Keep the existing arrangement capabilities.

Select a photo to edit focal position and zoom. Drag a selected photo inside its frame; pinch to zoom; a slider and minus/plus are available. Drag the handle to another photo to swap, or tap handle then target; arrow keys move and Shift+arrow swaps. Preserve removal and photo replacement from the existing PhotoTileTools pattern. The new design should reorganize these into Cover without dropping keyboard and non-drag controls.

## Captures

create-empty-{320,390,768,1280}.png: empty New Loop.
edit-3-long-{320,390,768,1280}.png: existing Loop in edit state, three real uploaded photos, 120-character title, long description.
themes-390.png, title-font-390.png, title-color-390.png, invitation-390.png: existing picker baselines.
cover-3-390.png / cover-selected-390.png: arrangements and selected photo zoom.
created-390.png: saved Loop page. Seeded throwaway fixture URL is in fixture-url.txt. Private session credentials were moved outside the delivery folder; no credentials are part of this review pack.

## Source paths

apps/web/features/loop/components/DraftEditor.tsx
apps/web/features/loop/components/DraftAppearance.tsx
apps/web/features/loop/components/DraftAppearanceSheets.tsx
apps/web/features/loop/components/DraftThemeSheet.tsx
apps/web/features/loop/components/DraftCoverCanvas.tsx
apps/web/features/loop/components/DraftCoverTray.tsx
packages/ui/src/composites/PhotoZoomBar.tsx
packages/ui/src/composites/cover-layout.ts
packages/ui/src/composites/Envelope.tsx
packages/ui/src/composites/InvitationLetter/InvitationEnvelope.tsx

The baseline photos use Unsplash photo-1511795409834-ef04bbd61622 solely as a throwaway QA upload, not proposed catalog artwork.
