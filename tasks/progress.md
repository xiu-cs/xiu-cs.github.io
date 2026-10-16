## 2026-10-16 18:05 - Fix cached-style layout regression

- Reproduced the user's screenshot with the previous stylesheet: the 2020px HTML logo width expanded the table to 2131px, inflated the portrait to 1244px, and squeezed the bio to 111px.
- Set safe logo display dimensions, capped the portrait and gallery images independently of new styles, corrected the outer width unit, and versioned the stylesheet URL. Preserved the gallery's full-frame layout with image aspect ratios.
- Browser validation passed with fresh and forced-old styles at 1440, 1040, 840, 600, and 390px. No horizontal overflow; normal bio widths; portrait stays below 220px. Verified the new stylesheet URL bypasses the cached old URL. Fresh gallery retains two/one columns and upright, uncropped photos.
- Changes remain local; not committed or published.

## 2026-10-16 18:00 - Lab gallery and affiliation logos

- Added four caption-free lab photos after publications, two affiliation logos below the portrait, and a Meet our lab anchor in the semester-project invitation.
- Gallery uses two columns on desktop and one on narrow screens; full frames preserved, with links to original photos.
- Original photos remain intact in `images/lab_photos/`; previews in `images/lab_photos/previews/` total about 1.1 MiB instead of 18.5 MiB.
- Preview encoding: `cwebp -q 84`, 1400px longest edge. `lab_photo_2025.jpeg.jpg` normalized with FFmpeg `-noautorotate -vf 'hflip,vflip,scale=1400:-1'`; Halloween with `-noautorotate -vf 'transpose=1,scale=1050:-1'`, then WebP with metadata stripped. Other photos used `cwebp -resize 1400 0`.
- Validation: Chromium desktop and phone checks passed for upright images, full frames, image loads, original links, anchor navigation, logos, and no horizontal overflow. `git diff --check` passed. Existing missing `/assets/` references and analytics syntax error are unrelated and unchanged.
- Changes remain local; not committed or published.
