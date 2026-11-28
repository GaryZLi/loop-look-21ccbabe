# Appearance design verification

Ready for picture approval, not product implementation.

- Chrome for Testing, the same bundled Chromium executable used by the repository screenshot workflow. Static-artifact capture avoids building or changing Storybook/product files.
- 80 cases at 320, 390, 768 and 1280 CSS pixels: 320 viewport pictures. The 48-case layout/media/title/Look matrix contributes 192 pictures. Full catalog pictures supplement every panel case so all 12 Looks, 16 palettes/backgrounds, 10 fonts and 24 artworks can be inspected.
- render-results.json: zero horizontal document overflow, zero browser errors, no missing captures. Local font/image decoding completed before each capture.
- final-checks.json: prototype opens directly from the local folder; Looks apply; resetting Title preserves a Colors override; exact long title length is 120; actual scene renderer mounts; non-members have neither editing nor RSVP controls.
- review.md: 11 focused interaction checks additionally cover photo upload/removal, arrangement application, persistent focal/zoom and date/place edits.
- inspection.md: visual recheck of phone/desktop sheet, Looks, fonts, long headers and invitation. Final parent checks also cover Nightfall no-cover contrast, per-cell crop clipping, real backdrop scenes and the contact sheet.

The baseline captures come from a new throwaway preview account. No product code or library file changed. The repository status stayed unchanged (two unrelated pre-existing untracked files). No product PR, merge or deployment belongs to this picture-only unit.

Production limits: no server writes, cancellation/persistence/authentication guarantees, complete keyboard/focus lifecycle or migration execution are claimed. Full composited-photo custom-color evaluation remains specified port work. Review supporting copy, font choices and artwork curation with the pictures before building.
