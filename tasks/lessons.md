# Lessons

- Homepage emphasis: prioritize current research and student-project opportunities; keep past collaborations secondary.
- Normalize camera orientation into image pixels for WebP previews; EXIF-aware image viewers can hide orientation problems that appear in browsers.
- For this table-based homepage, give new images safe fallback dimensions and inline width bounds, and update the stylesheet URL version when its rules change. Test with a previously cached stylesheet as well as a fresh browser context: an unconstrained logo can expand the portrait column and squeeze the entire bio.
