# NEXT — jco-ventures

- **Capability:** Company front door for products, services and selective collaboration
- **Slice:** The lab on the site — live since 2026-10-18 (`4a49a92`); **Week 5 post live since 2026-11-15** (`d66e3f9`, pushed on Jack's word, "Push it live now"; Pages run 43694008133 green; the page, its eight figures, the journal entry, the home line, Week 4's forward link and the sitemap answered 200 on the live domain with bytes identical to the committed files, the page being the reviewed one); **Week 4 post live since 2026-11-08** (`89419aa`, pushed on Jack's word "Push the website"; Pages run 42474481594 green; the page, the journal entry, the home line, Week 3's forward link, the eight figures and the sitemap answered 200 on the live domain with bytes identical to the reviewed file); **Week 2 post live since
  2026-10-25** (`bdd9210`, pushed with Jack's word; Pages run 40161132866 green; the page, its two
  figures and the home-page line answered 200 on the live domain). **Pages now deploys only the site
  files** (`c7b3726`, Jack's call on the allowlist loose end): `/NEXT.md` answers 404 on the live
  domain, as checked after the deploy.
- **Finish-line movement:** "Explore our work reaches real work" gains a fifth real line of work
  (Pertzel Lab); research has its own chapter so current work and paid collaborations stay
  visibly separate; the notes panel points at the lab's record here and keeps Substack for essays.
- **Seat route:** native

## Where things stand

The separated Option A front door has been live since 2026-08-10 (`74ab4e6`, then `1c10d8b`).
On 2026-10-16 the lab slice was built on `lab-page` and taken through one medium review, a
correction cycle, a medium recheck, a second correction cycle and a bounded verification
(assignment `lab-on-site` in `workflow/seat-assignments.jsonl`, kept untracked; see hazards).

- `assets/site.css` holds the page styles, moved out of `index.html` line for line (the move
  alone rendered the home page identically at 1280 px). Two shared rules were then widened on
  purpose: `.eyebrow` colour and the bare `h1` rules are scoped to the hero, so the lab pages
  stop inheriting them; the home page measures the same before and after.
- Home page: nav link "Lab"; a new field-index group "Research practice" with row 04 "Pertzel
  Lab" placed above Selective collaborations, which becomes row 05; the dated "Latest from the
  lab" line under the working note; chapter "03 · Research practice" with the lab card and a
  PTB-XL lead II strip (CC BY 4.0, Wagner et al. 2020); the notes panel now stacks two links,
  the lab record and Substack essays, so it is about 24 px taller than before.
- `lab/index.html` (season status, posts, figures A–C with attribution and a text table for
  figure C, rules) and `lab/season-1-announcement.html` (the announcement, dated 18 Oct 2026).
- `lab/assets/`: the figures and card strip in the site palette, plus `s1-og.png` (1200×630) as
  the lab pages' share image. `sitemap.xml` lists the three URLs.
- `AGENTS.md`, `README.md` and the North Star destination and finish line now cover the home
  page plus `/lab/`.

Checked in the browser before the push: no horizontal scroll at 375, 744 and 1280 px; content
present without JavaScript (the only scripts are JSON-LD and the analytics beacon); keyboard focus
rings visible; every local link and asset resolves; external routes answer. **Deployed 2026-10-18:**
Jack approved the three decisions and pushed `main`; the home page, `/lab/`, the announcement, the
share image, the stylesheet and the sitemap all answered 200 on the live domain, and the live
announcement carries the corrected figure C caption.

## Single next action

**Round 2, published on 18 December 2026 at 12:24 on Jack's word** ("Yep publish and hold on the Substack"; then,
once he had taken the session out of auto mode, "Yeah, auto mode's off. You may go."). Nothing on the site waits
now: the next lab week follows the README's list, and the Substack posts wait for Jack (Open, below). The record of
what was built follows; the publish record is after it. Asked on 10 December what else would
help people reach out, understand the work and find their way, he chose five of seven suggestions on 18 December:
"Yep, I'd go ahead and do 2, 3. And 5 right now. And then the trim, you may as well do 6 as well. And do 7 if it's
not already there." The script `workflow/engagement-round-2-2026-12-18/apply_round2.py` builds the round from
`9492987` on branch `site/engagement-round-2` (no upstream). It adds:
- (2) a "Now" row under the home headline naming the season and its latest week;
- (3) a "Work with me" box at the end of every lab week ("Through J & Co, I take on a few paid projects in
  measurement and sensing ..."), and a Work with me section and tab on the Lab page;
- (5) "Get each new week by email" (Substack) on the Lab page, the Season 2 page and every week's closing links;
- (6) on phones, the home page's repeated top strip hidden, and the field index without its one-line
  descriptions and with tighter rows (final figures below);
- (7) links to `github.com/jackpertzel-ai/pertzel-ecg-bench` from the Try it yourself card, the Season 2 page and
  Week 1's guide section.
- Also: the home page's three "Season 2 · Week 1" labels (stale since Week 2) now read "Season 2 · Under way".
- Design pass the same day, on "Take your time, do it right, make sure the design and the UX and the UI is really
  clean", then a fresh-context design review. The review found 2 MUST FIX (the Lab page's Work with me card lined up
  with nothing; new phone links under 44 px), 5 SHOULD FIX and 4 NICE TO HAVE; all were addressed except that
  Instagram and email stay as two follow channels. Final shape:
  - The closing panel copies the panel each week opens with, value for value (its text is a span, so the
    announcement page's own paragraph rule cannot reach it).
  - Each page end has one email action: "Write to the lab" gave way to the panel's button, and the end links are
    the overview and "Get each new week by email".
  - The Now row names the season and its latest week ("Latest: Week 2, ..."), and links to that week. The older
    "Latest from the lab" strip is removed, because it said the same thing lower down.
  - No block has more than two buttons. Secondary links (GitHub, what has been checked; follow along: Instagram,
    email) sit in text-link rows 44 px tall.
  - The Lab page's Work with me is a full-width Try-it-yourself card.
  - On phones: the dark top strip is hidden on every page, there is less space above the headline, and the field
    index header is tighter.

  Measured at 375 px: the Now row and the first hero button are on the first screen; the field index is 555 px
  (was 778). All new tap targets are 44 px or more. The Now row's keyboard focus ring is the site's 3 px gold.

Checked on a local server: no sideways scroll on 14 pages at 320, 375, 768, 1024 and 1280 px; content present
without JavaScript; 53 internal targets and every anchor answer; no console errors.

Published, 18 December 2026:
- 12:23: `gh repo create` made the public repository `jackpertzel-ai/pertzel-ecg-bench` and pushed `129c8b5`: 15
  files, 14 of them byte-identical to `lab/assets/pertzel-ecg-bench.zip` (checked by git blob id), plus a README.md
  that replaces the zip's README.txt. Issues are on; the website field is Week 1. Its page answers 200 without
  sign-in.
- 12:24: `git push origin site/engagement-round-2:main` took main from `9492987` to `631c2eb`; Pages run
  50200863569 passed first time.
- Checked on the live domain after: the 14 changed files (the home page, both stylesheets, `/lab/`,
  `/lab/season-2/`, the announcement, Season 1 Weeks 2-6, Season 2 Weeks 1-2, the sitemap) are byte for byte the
  commit; the Substack subscribe page answers 200. In a browser at 375 and 1280 px, the home page, `/lab/`,
  `/lab/season-2/`, the announcement, Season 1 Week 5 and Season 2 Weeks 1-2 have no sideways scroll and show the
  new pieces; at 375 x 812 the Now row (ends at 524 px) and "Explore our work" (775 px) are on the first screen; the
  old strip is gone; no response was 400 or above; the only failed request was the analytics beacon, blocked on
  purpose so the checks stay out of the visitor numbers.
- Not checked: the email route (this deploy changed no DNS or mail setting); Jack opening the pages on his phone.
- On the way: the auto-mode classifier refused the repository's first local commit; with auto mode off, the next
  two attempts matched the deny rule on `git add -A` in Jack's Claude settings. Staging the files by name worked.

Open:
- Substack, held on Jack's word ("hold on the Substack"). It still has only three 2025 essays, so until Weeks 1 and
  2 are posted, "Get each new week by email" leads to a subscribe page with no lab posts yet. The drafts, taken from
  the pages, are in `workflow/engagement-round-2-2026-12-18/substack-drafts.md` (local, untracked). Posting them
  emails his subscribers, so it is his action or his explicit word.
- Not approved: pinning or mentioning `pertzel-ecg-bench` on his GitHub profile.

**Season 2, Week 2, published on 16 December 2026 at 16:36 on Jack's word** ("Yep go and publish", his answer to the
screenshots). `git push origin site/s2-week-2:main` took main from `f0fd249` to `a01d4c9`; Pages run 49727821169
passed first time. Checked on the live domain after: the new page, its five images, the home page, `/lab/`,
`/lab/season-2/`, Week 1 and the sitemap answer 200 and are byte for byte the commit; `/NEXT.md` answers 404; in a
browser at 375 and 1280 px the home page, the Season 2 page and the Week 2 page have no sideways scroll and no broken
image, and the first two link to Week 2. Not checked: the email route (this deploy changed no DNS or mail setting);
Jack opening the pages on his phone. The paragraph below is the draft's record; only its opening words changed (they read "drafted ... not pushed: it waits for Jack's word on the screenshots").

**Drafted on 16 December 2026 on the branch `site/s2-week-2`, for Jack's word on the screenshots.** He asked, after
posting the Week 2 reel: "update the website to show what happened this week
... Show me What you're thinking about doing with adjustments to the website ... Send me screenshots." New page
`lab/season-2-week-2.html` ("The optical heart sensor that didn’t work (yet)": what he tried, how it should work, the
housing, what happened, next week, the record; four photos from his own footage, no simulated signal, nothing about
power) with five images in `lab/assets/s2-w2-*.jpg`; the Season 2 page, the lab page's Season 2 card and the home
page's latest line point at it; Week 1 links forward to it; the sitemap lists it. Checked locally (Playwright with
the headless Chrome, `python3 -m http.server`): the five pages have no sideways scroll at 375, 390 and 1280 px, no
broken image, and their content without JavaScript. The page's facts rest on the lab's records (the reel item's
`sources-cut2.json` in `PERTZEL_LAB_DATA`; the scripts that wrote the page and the links are in that item's
`_work/site-week2/`). On his word: `git push origin site/s2-week-2:main`, then the live checks.

**Option B, published on 10 December 2026 at 15:09 on Jack's word** ("Yep looks good and publish", his answer to
the screenshots, the GitHub draft and "say publish when you're happy"). `git push origin site/ux-option-b:main`
took main from `8d01756` to `0fb2c44`; Pages run 48469842058 passed first time. Checked on the live domain after:
13 pages, the four stylesheets and the sitemap answer 200 and are byte for byte the commit; a wrong address
(`/lab/season-3/`) answers 404 with `404.html`; `/NEXT.md`, `/AGENTS.md` and the `workflow/` script answer 404; in a
browser at 375 and 1280 px no sideways scroll, the footer links, the Try it yourself cards and the new menu shortcuts
present; `http://www.` answers 301 to the apex. On GitHub, on the same word: the profile README rewritten to the
approved draft (`jackpertzel-ai/jackpertzel-ai` commit `ceff974`), which now shows on the profile logged out (the
old one never did); `ecg-reproduction` pinned; its website field set to `https://jco.ventures/lab/#try-it-yourself`.
Not done: re-adding the Pages custom domain for a `www` certificate (asked, not answered); the profile bio still
reads as in August. Not yet done by a person: Jack opening the pages on his phone.

Earlier the same day (kept as the record of the build): that morning a UX audit of every
page (private page: https://claude.ai/artifact/HinG4Tj69zMgHJKZVGsYMj) found the lab filing finished Season 1 as
current, the starter pack linked only inside Weeks 5 and 6, no footer links anywhere, `www.jco.ventures` missing and
GitHub's generic 404. Jack chose option B: "Yep, go ahead with option B, and yeah, we can do if you can do the
Cloudflare change yourself, I'll give you permission. If you can do the GitHub draft, and then I can look at it, and
then we also do that too." Read as: build option B (audit fixes 1-3 and 5-13), add the `www` record in Cloudflare,
and draft the GitHub profile for his review; it is not a word to push `main`. Done so far:
- Cloudflare, about 14:45: `www` CNAME `jackpertzel-ai.github.io`, DNS only (Jack signed in; the record was added in his
  browser session). `http://www.jco.ventures/...` now answers 301 to `https://jco.ventures/...`. GitHub's certificate
  still covers only `jco.ventures`, so `https://www.` shows a certificate error until GitHub issues one for www; the
  documented remedy is removing and re-adding the custom domain in Pages settings, which is Jack's call.
- Branch `site/ux-option-b` (no upstream, so a bare push cannot publish): every change is made by
  `workflow/ux-option-b-2026-12-10/apply_option_b.py` from commit `8d01756`, each edit finding its old text exactly
  once, with tag balance unchanged on every page. The Lab page is now Now (Season 2 with its weeks), Try it yourself
  (the ECG guide and code; the Season 1 starter pack with its Zenodo copies) and Finished (Season 1 with all six
  weeks); a new Season 2 page `lab/season-2/`; Season 1's project page and journal say finished; Weeks 5 and 6
  link the starter pack from the top (audit fix 12, an "In short" box, was built and then dropped: each report
  already opens with a plain summary, and the box repeated it in denser words); footer links on every page; the phone menu's lab
  shortcuts point at Season 2, Try it yourself and Season 1; "Get in touch" is the lab pages' header button; the home
  page's field index rows are links and the latest line has a picture and a button; no text below 12 px; a
  `404.html`, which needs `404.html` added to the deploy copy list (done in `deploy.yml`, a protected file: flag it
  when asking to publish).
- Checked on a local server: no sideways scroll on 13 pages at 320, 375, 768, 1024 and 1280 px; every page's main
  text present with JavaScript off; 48 internal targets answer and every in-page anchor exists; no console errors;
  the new outside links answer (Zenodo refuses scripts but both records open in a browser; LinkedIn 999 as before).
- An independent fresh-context fact check of the visible text (8d01756 against the proposed pages) found one MUST
  FIX: the Build the ECG card left out Week 1's limit sentence (pads-on never run from a power bank; the electrical
  safety check outstanding; only Jack's board tried). It also found five SHOULD FIX: the undated "not run outside
  the lab", the Zenodo wording, present-tense lines on Season 1's pages and the Season 2 page's "this week". All
  six were fixed in `40b462d`. Its recheck of that commit: all six resolved, MUST FIX 0. Its one new note was that
  "the guide still says the Mac is unverified" is a present-tense claim about the repository. The repository's front
  page was checked at 15:01 and still says "execution on a physical Mac is not yet verified".
- `www`, fixed at about 16:05 on Jack's words. To "re-add the domain in GitHub now, tonight, or wait?" he wrote "Yep
  go for it". The Pages custom domain was re-saved (15:23), then removed and re-added within a second (15:26).
  The site kept answering throughout, but in ten minutes GitHub issued no certificate covering `www`. To the
  recommended alternative he wrote "Yep Go with the recommended". So in Cloudflare (his signed-in browser):
  - a Single Redirect rule "www.jco.ventures to jco.ventures": `http*://www.jco.ventures/*` to
    `https://jco.ventures/${2}`, 301, query string kept;
  - the `www` CNAME switched to Proxied. The apex A records stay DNS only. Cloudflare's Universal certificate
    (`jco.ventures`, `*.jco.ventures`, active to 2027-03-01) now serves `www`.

  Checked at 16:10: `https://www.jco.ventures/lab/season-2/?from=test` answers 301 to
  `https://jco.ventures/lab/season-2/?from=test` with a valid certificate; `http://www.` answers 301 to the apex
  https page; `https://jco.ventures/` answers 200. Keep in mind: `www` traffic now passes through Cloudflare and
  never reaches GitHub. Undoing it means removing the rule and setting the record back to DNS only.
- Still Jack's after publication: the profile bio.

**Season 2, Week 1 published on 6 December 2026**, on Jack's word in the session. At about 18:31 he wrote: "Yep I
want to have the pdf available on the website for people to download under the season 2 week 1 section. And also
mention that it's available on the website in the caption." Shown the guide and the page as review copies and
asked two things (the guide going public as it reads, with its pads-on part, his own photographs and three
cautions; the MIT licence on the code under his name), he wrote at about 21:55: "Yep I'm happy let's make sure we
update the site and put everything there I just need to do the reel publish and the linked in post". That is
read as his word to publish this update; it is not a word for anything else on the site. Changed in this commit:
a new page, `lab/season-2-week-1.html` ("How to build an ECG at home": what he built, the parts, the six steps,
the guide, mains hum, what he got on one run, next week, the record), with four pictures from his own footage of
6 December and a share picture (`lab/assets/s2-w1-*.jpg`); two downloads in `lab/assets/`, the guide
(`how-to-build-an-ecg-at-home.pdf`, 14 pages) and its code (`pertzel-ecg-bench.zip`: the viewer firmware and the
first sketch, the guide as text, credits, the licence); the Season 2 card on `lab/index.html` ("Week 1
published", a link to the page and one to the guide, and a line under its picture saying Week 1's board is an
ESP32-S3); the home page's "Latest from the lab" line and status words; the sitemap. The tool that writes all of
it, the fact check of the guide, the download and the page (fail, then pass on its second recheck at 19:47) and
the screenshots are in the lab's data folder: `content/2026-12-season2-week1/site-week-1-2026-12-06/` and
`ecg-how-to-guide-2026-12-06/`. Checked before the push, on a local server: no sideways scroll at 375 px on the
three changed pages; the page's pictures load and its words are in its own HTML, with no style that waits for a
script (the same two scripts as the week pages already live); the download button takes a visible keyboard
focus ring; every local link and both downloads answer; the outside links answer, except Wikimedia Commons (429)
and LinkedIn (999), which refuse automated requests and are unchanged. Not checked: that mail to
hello@jco.ventures still arrives. **The reel's own link, 10 December 2026:** Jack posted the reel and sent its link
with "yep commit and push" (his answer to being asked for the link and his word to put it on the page). The
page's "Watch on Instagram" button now opens `https://www.instagram.com/reel/Dgm3by7pjLF/` (his link without its
`?jplx=` sharing tag, which marks who shared it); the header's "Follow the build" button still opens his profile.
That address answered 200 with a video page before the push. Nothing else on the site changed.

**Live, and checked on the live domain, on 6 December 2026 (Melbourne time).** Commit `f106c6c` was pushed to
`main` at 22:00. Pages run 47641482053 failed twice inside GitHub's own deploy step ("Deployment failed, try again
later", then "Fetching artifact metadata failed" when only the failed job was run again) while GitHub's status
page showed every system operational; run again whole, it passed on its third attempt at 22:02. Checked after
that, on `jco.ventures`: the new page, the lab's front page, the home page, the sitemap, the four pictures, the
share picture and both downloads answer 200, at their plain addresses as well as past the cache; the two downloads
are byte for byte the fact-checked files (sha256 beginning `a5a578d7fcd3ffb4` for the guide and `2337323a03c3d388`
for the code); the lab's front page says "Week 1 published" and links the guide, and the home page's latest line
names the week; `/NEXT.md` answers 404; opened in a browser at 375 px the live page has no sideways scroll and its
first picture loads (a picture of it is in the lab's data folder,
`content/2026-12-season2-week1/site-week-1-2026-12-06/screens-final/`). Not yet done by a person: Jack opening
the page and a download on his own phone. This paragraph is the only change in the commit that records it.

**Season 2 announced on 29 November 2026**, on Jack's word in the session: "you may as well edit the website
and update the website as well, to sort of announce season 2". Changed in this commit: the lab's front page
(`lab/index.html`) has a Season 2 card above the Season 1 card ("Can I build a watch's heart sensors from
scratch?", in the words of the reel he filmed that day, with a public-domain photograph of an ESP32 development
board, `lab/assets/s2-card-esp32-devboard.webp`, credited); the Season 1 card says "Written up", replaces the
sentence about preparing the surgical comparison and links to the Week 6 article; the home page's lab card and
its three status lines say Season 2 is starting; the sitemap's dates for `/` and `/lab/`. Nothing is measured
yet and the card says so. Still open, for Jack: the project page (`lab/ecgfounder/`) does not link to the Week 6
article and still describes the surgical comparison as being prepared. The live check of this change is recorded
in the lab repository (`runs/gate-week-content/`).

No website implementation is queued. Week 6, the season write-up, was published on 22 November 2026
on Jack's word in the session ("Yeah, publish the page also."): `lab/season-1-week-6.html` ("One person
in their bedroom", his approved article with the one sentence about the journal submission), with
Week 5's forward link, the journal entry, the home page's latest line and the sitemap. The five files
were built by the lab's `build_week6_site_page_v2.py` and passed `check_week6_sunday_package_v2.py page`
with its outside links. Still open, for Jack: the lab's front page (`lab/index.html`) and the project
page (`lab/ecgfounder/`) do not link to the Week 6 article and still describe the surgical comparison
as being prepared.

### Published Week 5 lab post — 15 November 2026

`lab/season-1-week-5.html` ("Every result number matched on a second computer. The check still
failed."), written from the lab's bound sources for Week 5: the lab's own second computer re-checked
the season's analysis under rules frozen two days before. On a sample of the raw recordings, 896,700
model outputs differed from the first machine's by at most 0.000003 against a limit of 0.0001;
rebuilt from the saved outputs, 10 of 10 number files and 9 of 11 tables came back equal, including
the 6 main tables; two companion tables failed because of a note added after the script wrote them.
Partly reproduced, not a pass, not an independent replication; no clinical claim. Eight figures
`lab/assets/week5-site-v3-{2..9}.png` are crops of still slides 2 to 9 of the Week 5 carousel
(version 3; those stills are unchanged in its final version 5). Section 09 points to the public
starter pack, https://github.com/jackpertzel-ai/ecg-reproduction (release v1.0.0, published by Jack
on 15 November). Also changed: `lab/season-1-week-4.html` (forward link),
`lab/ecgfounder/journal/index.html` (Week 5 entry; Week 6 write-up as current work), `sitemap.xml`,
`index.html` (latest-from-the-lab line).

Checked before the push: all 338 local references on seven pages resolve to committed files; the 12
outside addresses answered 200, LinkedIn 999 to the automated request; the home page, `/lab/`, the
journal, Week 4 and Week 5 rendered at 375 and 1280 px with no horizontal scroll and no broken
image; the page served locally was the reviewed file (SHA-256
`c46992676b5d11fc21286c090b8493709c4b5490bc23bdb46717a563c93c6ad8`). An independent fresh-context
fact check traced the page to the sources: a review, two rechecks and a final confirmation (pass),
recorded in the lab repository under `runs/s1-w5-content/week5-site-page-*.md`.
Release commit `d66e3f9`; [Pages run 43694008133](https://github.com/jackpertzel-ai/jco-ventures/actions/runs/43694008133)
succeeded; all 13 published files answered 200 on the live domain with bytes identical to the
committed files, and `/NEXT.md`, `/AGENTS.md`, `/workflow/seat-assignments.jsonl` and an unpublished
figure file answered 404. In a browser on the live domain: Week 5 at 375 and 1280 px with no
horizontal scroll and all eight figures loaded; the home line and Week 4's forward link lead to it;
the journal lists it. Not checked: physical phones, screen readers, a render with JavaScript
disabled (the page's only scripts are the shared navigation script and the analytics beacon),
keyboard focus (no style sheet changed), email delivery. Publication approved by Jack in the
session: he asked "Are we ready to post the website and upload that? Looks pretty good to me to
go.", and to the question "Push the website live now?" chose "Push it live now".

### Published Week 4 lab post — 8 November 2026

`lab/season-1-week-4.html` ("The same model, tested on recordings from surgery."), written from the
lab's bound `sources.json` and research tables for Week 4 (research commit `ca96bc3`): the released
single-lead ECGFounder model on 35,342 VitalDB clips from 432 patients against a matched PTB-XL
lead II comparison; AF/flutter ranking almost perfect, sinus ranking weaker, filtering helped one
measure and worsened another; cause not established, no clinical claim. Eight figures
`lab/assets/week4-site-{2..9}.{mp4,png}` are the Week 4 carousel drawings re-rendered without slide
chrome by the lab's `render_week4_site_figures.py`. Also changed: `lab/season-1-week-3.html`
(forward link), `lab/ecgfounder/journal/index.html` (Week 4 entry; Week 5 reproduction as current
work; write-up planned), `sitemap.xml`, `index.html` (latest-from-the-lab line).

Checked before the push: desktop and 375 px renders with no horizontal scroll, all eight videos and
no broken images, tag balance, local 200; an independent fresh-context fact check traced every
number to the sources and passed, and its five low wording findings were applied (pre-freeze
pipeline test disclosed; lead I wording matched to the protocol's knowledge; "a month" of
accumulation; Week 2 described as on the record; the 18-to-39 subgroup's descriptive figure).
Release commit `89419aa`; [Pages run 42474481594](https://github.com/jackpertzel-ai/jco-ventures/actions/runs/42474481594)
succeeded; live page bytes match the committed file. Not checked: physical phones, screen readers,
external routes beyond the paper and PhysioNet links, email delivery. Publication approved by Jack in
the session: "Push the website".

### Published mobile navigation — 29 October 2026 (previous)


Jack approved the connected version-2 preview with “Publish this version”. Release commit
`c3cc3f9a01fc5ac5028bcf6060153073fd4b986f` was reviewed under `mobile-navigation-release-20261029`,
integrated after the independent check, and published through the unchanged main/Pages workflow.
[Successful deployment](https://github.com/jackpertzel-ai/jco-ventures/actions/runs/40701508229).

All six pages now have the sticky J&Co/Lab/Menu phone header with the main sections and current
research/project/journal/original-paper shortcuts. Location cues, large touch targets, keyboard
focus, Escape and selection closing are present. Native disclosure and links work without
JavaScript; automatic closing/current-section updates are enhancements. Desktop, project and
previous/next week navigation are preserved. The accepted 761–980px Week 2 grid fix is included.
README records how future projects/weeks keep the shared navigation consistent.

Observed locally: 48 renders at 320/375/768/1280 with JavaScript on/off, actual Tab/Enter use,
Escape/focus return, section jumps, short-screen scrolling, desktop resize and complete reading
journeys. Source comparison confirms original content, metadata, analytics and desktop links were
preserved. The independent review exercised the affected interface; see its report for coverage.
Observed live: 24 phone/desktop renders with JavaScript on/off, 49 internal destinations,
the connected Lab/project/journal/previous/next/home journey and exact reviewed bytes for all nine
changed public files. External routes answered 200 except LinkedIn's automated-request 999.
Email links still address hello@jco.ventures; no message was sent or delivery tested. Physical phones
and screen readers were not exercised by the automated checks.

Evidence is local and ignored under `workflow/mobile-navigation-release-2026-10-29/`; accepted
preview source remains `.superdesign/mobile-navigation/`. Work included integration, content
preservation checks, browser verification, required independent review with Windows setup recovery,
publication and live verification. No new generators, research runs, paid services, infrastructure,
analytics configuration or scientific-content changes were made. Review overhead is part of this
release effort; user benefit beyond the approved preview has not been independently measured.

### Published weekly navigation — 28 October 2026

Jack requested book-style movement at the end of each weekly entry after approving publication in
this session. The scoped follow-up is live: Week 1 links forward to Week 2, Week 2 links back to
Week 1, and both return to the weekly journal. First/latest boundaries are explanatory text with
no links to unpublished weeks. The controls form a row on desktop and stack on phones. README
records the paired-link publishing rule for future weeks.

Release commit `8eacc21852356584340ba80a4bbed5464beb028e` was independently reviewed with no supported
findings under `week-navigation-20261028`, integrated, and published through the unchanged Pages
workflow. [Successful deployment](https://github.com/jackpertzel-ai/jco-ventures/actions/runs/40690186963).
Both live post files and the shared stylesheet match the exact reviewed Git bytes. Live checks
covered 24 phone/desktop renders with JavaScript on/off, 48 internal destinations and four complete
reading journeys including previous, next and journal navigation. The independent check exercised
all four changed links, actual keyboard Tab/Enter behavior and honest boundary states. Research
content and existing project/contact/social routes were preserved. Physical-phone and screen-reader
use were not exercised; human usefulness remains unmeasured. No email was sent or delivery tested.

Evidence is local and ignored under `workflow/week-navigation-2026-10-28/` (manifest, local/live
browser checks and screenshots, independent review and deployment byte comparison). Work included
implementation, required independent review, Windows test setup recovery and live verification.
No new generation, research run, paid service, analytics, hosting or deployment configuration change
was made. This receipt closes the current navigation request; later scientific updates retain their
own evidence and publication boundary.

### Published reader journey

The approved website release is published. Jack authorised it with “Yep go let’s publish” on
28 October 2026. Release commit `03efa56c2b43e730365c17a62baf48795b44a1cd` was independently evaluated under
`lab-reader-release-20261028`, then pushed through the unchanged main/Pages workflow.
[Successful deployment](https://github.com/jackpertzel-ai/jco-ventures/actions/runs/40683724221).

Live routes: [Lab collection](https://jco.ventures/lab/),
[ECGFounder project](https://jco.ventures/lab/ecgfounder/),
[weekly journal](https://jco.ventures/lab/ecgfounder/journal/) and
[corrected Week 2](https://jco.ventures/lab/season-1-week-2.html). Existing post URLs remain.
The project introduces Jack’s research first, then background, approach and sources. Original
paper/PDF links are prominent. Real traces, optional wired electrode diagrams and corrected
figures are live. Draft/noindex markers are removed; Week 2 retains its 25 October publication
date and records its 28 October correction. Existing analytics and the Pages allowlist remain.

Observed after deployment: all 36 published files matched the reviewed Git bytes;
24 phone/desktop renders with JavaScript on/off, 48 internal destinations and four complete reader
journeys passed. Native disclosures and visible keyboard focus work without JavaScript. Working
notes and review evidence return 404 on the public domain. Paper/PDF, Magpie Net, Instagram,
GitHub and Substack returned 200; LinkedIn returned 999 to the automated request. Email links
still address hello@jco.ventures; actual delivery was not tested and no email was sent.

Private screenshots and publication evidence are in `pertzel-lab/design/published-journey/`;
local review evidence is under ignored `workflow/release-2026-10-28/`. The release required
cleanup, local browser checks, independent evaluation, a phone-table correction and targeted
recheck, deployment and live verification. No new
model generation or research analysis ran. Human comprehension has not been measured.

No additional website implementation is queued. Research follow-ups remain with the private lab:
patient-grouped uncertainty and the matched single-lead PTB-XL baseline are planned, not run;
allocate their time at Sunday planning on 1 November. Keep the unresolved headline average and
label counts explicit. Future research updates need their own evidence and publication decision.

## Decisions Jack made on 2026-10-18

- The three factual corrections to his announcement text (listed at the end of
  `~/pertzel-lab-data/content/2026-10-season1-week1/announcement-draft.md`): approved as
  published. "A hospital-grade model" and "a model people are already using" stay as written.
- The lab's possessive: "Jack's research practice within J & Co" on the masthead, "an independent
  research practice run by Jack, J & Co's founder" in the ledes. Kept.
- Pushed on the dated day, so the 18 Oct dates stand.

## Hazards that remain open

- The Pages allowlist was resolved on 25 October (`c7b3726`): the workflow copies only the site
  files. The new nested lab routes are covered by its existing recursive `lab` copy. Keep it intact.
- Figure B is derived from VitalDB waveforms loaded from vitaldb.net (CC BY-NC-SA 4.0 plus its
  data-use agreement). It appears only on the lab pages with its licence line; the home page uses
  the PTB-XL strip. PhysioNet also hosts VitalDB under CC BY 4.0; switching the lab's waveform
  source to that copy would lift the non-commercial constraint and is a Season 1 decision.
- The lab repository stays private until the Season 1 object ships, so no code link yet. No
  Bluesky handle yet; the lab pages link Instagram only.
- The lab pages carry the existing Cloudflare analytics beacon so they are counted; no analytics
  configuration changed.
- Figure C is a picture of a table; the text table under it is the accessible copy. Figures link
  to their full-size PNGs.

## Current approval boundary

18 December 2026: Jack chose suggestions 2, 3, 5, 6 and 7 (quoted under Single next action). Approved and done:
building them, creating the public `pertzel-ecg-bench` repository from the published Week 1 code, and pushing
`main` with round 2 ("Yep publish and hold on the Substack", then "Yeah, auto mode's off. You may go."). Held by
Jack: posting to Substack. Not approved: pinning or mentioning the new repository on his GitHub profile, and any
other change under his name.

10 December 2026: Jack chose option B of the UX audit ("Yep, go ahead with option B ..."; quoted in full under
Single next action) and gave permission for the Cloudflare `www` record. Approved: building option B on a branch,
the one `www` DNS record (done), and a GitHub profile draft for him to read. Option B changes copy that was
protected on 18 October (menu labels, the header button, Season 1 status lines, the hero's email line) and
`deploy.yml` (one file name); he was told before publishing. At 15:08 he wrote "Yep looks good and publish": used
for pushing `main` (`0fb2c44`), the profile README, the pin and the starter pack's website field. Still not
approved: removing and re-adding the Pages custom domain, and any other change under his name.

Extended 28 October: local prototype authoring and browser review of the agreed ECG corrections,
introductory reader journey, optional wired electrode illustration, clear result figures, source
links and roadmap. The earlier prototype used the native route. Publication is now explicitly approved and uses builder-evaluator. Private
lab-repo review artifacts are authorised by the ongoing session. Superdesign review drafts are explicitly authorised. Jack approved the connected layout and opening on 28 October; implementation of that design is complete locally. Jack’s later “Yep go let’s publish” extends this scope to publishing the approved version through the existing main/Pages deployment.


Approved 2026-10-16 and built: the `/lab/` section, the three home-page additions, the
notes-panel copy, the shared stylesheet, the figures with attribution, the dated line, sitemap and
metadata, and the contract-text corrections that follow from them. Not approved for the model:
changing the deploy workflow, any change to the Magpie, Desk Sensor, Kuuki,
services, worldview or founders copy, hosting, DNS, analytics, forms, or any health claim.

### Connected project journey — 28 October 2026

Jack prefers B navigation with the research story. His latest correction supersedes the earlier
ECG-first introduction: explain what he is researching and his role first, then background,
importance and approach, with dated work in a separate weekly journal. The Lab collection has
current and previous projects; only the current ECGFounder project exists. No invented projects.

Current review drafts: collection `d35d5fac-11ae-474e-816b-ee1af29b65ed` version 1; project
`5ea0763b-2d32-4848-a4e2-e6762c1ed688` version 5; journal
`67287403-63e0-4d31-bd9e-bafa794b9ed6` version 1. Source links, real traces and the optional wired
electrode guide remain. Proposed website paths are `/lab/`, `/lab/ecgfounder/` and
`/lab/ecgfounder/journal/`; they are now published; see the release receipt above. The season Content stream in `pertzel-lab`
owns the click-through links, screenshot record and review limits.

Superdesign sharing remains explicitly authorised for these review drafts. The latest work used
direct edits and no new generation credits. The earlier A/B artifacts are preserved privately in
`design/navigation-options/`; B’s hosted URL now shows the selected project-first version. The
full corrected Week 2 report still uses its private screenshot in the older hosted mockup after the
earlier import problem; the implemented website now links its full corrected HTML article. Jack
approved the connected layout and opening. The completed publication receipt is above. The reviewed release was pushed to main and is live.
