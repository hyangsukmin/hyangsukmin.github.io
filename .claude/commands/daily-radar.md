---
description: Publish the day's Research Radar issue to the Daily Update page
---

Publish any Research Radar issues the site is missing.

Normally nobody runs this. The radar is written every morning by the
`/daily-brief` routine in the `hyangsukmin/paper-radar` repository, and that
routine pushes the issue posts here itself (its section 4). This command is the
manual catch-up for when that push failed or an issue needs republishing.

The radar's source is paper-radar's markdown (`0-papers/_briefing/`,
`0-papers/_log/`). Its typesetter turns that into one HTML page, and
`scripts/import_radar.py` splits the page into one post per issue. No Claude
artifact is involved.

0. Sync both repositories: `git pull --ff-only` here and in the paper-radar
   checkout. Locally that checkout is `~/Documents/2-Utility/paper-radar`; in a
   cloud run it is the sibling directory `../paper-radar`. If there is no
   checkout, stop and say so.

1. Build the page there (standard library only, writes an ignored file):

   python3 <paper-radar>/0-papers/_newsletter/build.py

2. Import it here:

   python3 scripts/import_radar.py <paper-radar>/0-papers/_newsletter/index.html

   The script writes one post per issue at _posts/<date>-radar.html and
   prints which dates it wrote. The page carries only the most recent issues;
   older posts are left alone. If it prints "written: none", there is nothing
   new -- stop here and say so. This command does not write issues: if
   paper-radar has no briefing for a date, the fix is to run `/daily-brief`
   there.

3. Verify the build only if Ruby gems are already installed
   (`bundle exec jekyll build`). Don't install them just for this -- the
   Deploy workflow builds on push. Where `gh` is available, check that run
   with `gh run list -L 1` after pushing.

4. Commit only _posts/*-radar.html and push to main. Pushing is what
   deploys: .github/workflows/deploy.yml builds the site and publishes it to
   the gh-pages branch.

   Commit message: "Add Research Radar issue <date>" (or list the dates when
   there is more than one).

Report which dates were published, or that there was nothing new.
