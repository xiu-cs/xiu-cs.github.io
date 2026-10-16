# Tasks

## Fix preview layout with cached styles — 2026-10-16

- [x] Reproduce the reported oversized portrait and squeezed bio using the previous cached stylesheet.
- [x] Bound logo, portrait, and gallery image sizes independently of new styles; version the stylesheet URL.
- [x] Verify current and stale styles at 1440, 1040, 840, 600, and 390px: no horizontal overflow, normal bio/portrait sizes, and current gallery layout preserved. Versioned stylesheet bypasses cached old URL.

## Add lab photos and affiliation logos — 2026-10-16

- [x] Add lab and EPFL logos below the portrait and a Meet our lab link in the semester-project invitation.
- [x] Add all four lab photos after publications, without visible descriptions or captions; link previews to originals.
- [x] Create compressed WebP previews, normalize rotated photos, and keep original photos intact.
- [x] Check image loading, original-image links, anchor navigation, and desktop/mobile rendering in Chromium; four upright photos, two logos, full frames, no captions or horizontal overflow.

## Update bio and semester-project invitation — 2026-10-16

- [x] Update the bio to third-year PhD student.
- [x] Add a highlighted EPFL semester-project invitation between the bio and publications, with the three research topics and email contact.
- [x] Apply approved wording: AI agents for animal behavior research, proactive/motivated students, computer-vision background as a plus, and invitations to students from other universities; verify live preview text and links.
- [x] Move past collaborations below publications with less prominent styling.
- [x] Give past collaborations a compact section heading and simplify the introduction.
- [x] Verify content, section order, contact link, scoped styles and text contrast, and live HTML/CSS; independent diff review passed. Browser rendering not checked.

## Add PRIMA publication — 2026-10-16

- [x] Verify the paper title, author order, and official links.
- [x] Add PRIMA at the top of Selected Publications with WACV 2027 acceptance, a teaser, and citation.
- [x] Check the new entry, links, image, and diff (HTML parsing, verified source URLs, PNG integrity and visual inspection, and `git diff --check`; browser rendering not checked).
