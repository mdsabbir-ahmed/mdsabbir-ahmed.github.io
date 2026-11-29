Website update package | November 29, 2026
Repository remote (from uploaded .git/config):
  https://github.com/mdsabbir-ahmed/mdsabbir-ahmed.github.io.git

Files updated:
  _pages/about.md       Homepage ASC Chair role and updated news
  _pages/community.md   ASC role and chronology, Winter School leadership
  _pages/cv.md          Corrected academic dates and all 5 grant entries
  _pages/news.md        ASC Chair and recommended British Council partnership
  _pages/service.md     Removed selected ICCAI entry; updated COMPASS/journal reviewing
  _pages/teaching.md    Aligned thesis-group count to latest uploaded CV (30+)
  _projects/women-in-stem-partnership.md  New, planned external partnership
  assets/pdf/Md_Sabbir_Ahmed_Academic_CV.pdf  Exact latest uploaded CV PDF

Publication policy: The bibliography remains limited to published/accepted papers.
Under-review and rejected papers were not newly exposed on the public site.

CAUTIONS: The latest uploaded PDF (copied without modification) still states:
  Lecturer Jan 2023-Jan 2026 (overlaps Senior Lecturer starting Jan 2026), and
  Conversations Across Time under In Preparation with the stale venue label ACM CHI 2027.
Please fix these in Overleaf and then replace the same site PDF path again.

Install/update: Use only the files in changed-files ZIP, preserving directories.
For a local clone, unzip the changed files into the repo root, then:
  git add _pages _projects/women-in-stem-partnership.md assets/pdf/Md_Sabbir_Ahmed_Academic_CV.pdf
  git commit -m "Update academic roles, research funding, service, and CV"
  git push origin main

Alternatively, in your existing local clone:
  git apply Website_Updates_20261129.patch
  git add -A
  git commit -m "Update academic roles, research funding, service, and CV"
  git push origin main

Local validation: all 25 Markdown frontmatter blocks parse as YAML, Liquid
opening/closing delimiter counts match, and the copied CV PDF is 4 pages.
The full Jekyll build was not possible in this environment, as Bundler and
Jekyll are not installed. Monitor GitHub Actions after push.
