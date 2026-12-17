# jco.ventures

Source for [jco.ventures](https://jco.ventures) — Jack Pertzel / J & Co Ventures Pty Ltd.

A static site (home page plus `/lab/`), no build step. Deployed with GitHub Pages.

The lab collection is `/lab/`, in three parts: Now (the current season and its weeks), Try it
yourself (everything a reader can build or re-run) and Finished (past seasons with every week listed).
Season 1 has an overview at `/lab/ecgfounder/` and a weekly journal at `/lab/ecgfounder/journal/`;
Season 2's page is `/lab/season-2/`. Existing dated posts retain their original URLs. `404.html` is the
page GitHub serves for a wrong address; it uses absolute paths and is in the deploy copy list.

When a Season 2 week is published, also update: its row in the weeks lists on `/lab/` and
`/lab/season-2/` (the next week's row is plain text until it exists); the home page's "Now" row (its
link and its "Latest: Week N, ..." line; the older "Latest from the lab" strip was removed on 18 December
because the Now row does its job); the "Read Week N" button in the Lab page's Season 2 card; and the
Try it yourself cards if the week ships a guide or code. The "Season 2 · Under way" labels need no
change. A new week page copies, from the last one, the "Work with me" panel placed just before
`.week-navigation` and the closing links in `.article-end` (overview, then "Get each new week by
email"; the panel's button is the page end's one email action). Post the week to Substack too, or the
email link promises something untrue. Week 1's code
is also on GitHub (`jackpertzel-ai/pertzel-ecg-bench`), linked from the Try it yourself card, the
Season 2 page and Week 1.
`NEXT.md` records what is local, published, approved and next; the current prototype branch is
not automatically published.

Each published weekly post ends with the shared `.week-navigation` controls: previous published
week, back to the weekly journal, and next published week. When publishing a new week, update the
previous entry's next link and add the new entry's previous link together. Keep first/latest states
as explanatory text, never links to drafts or missing pages. Preserve the existing post URLs and
check this reading sequence on a phone and with JavaScript disabled.

All six pages share the phone header: J&Co, a direct Lab link, and a native Menu disclosure.
`assets/mobile-navigation.css` supplies the mobile layout; `mobile-navigation.js` adds closing,
focus return and current-section feedback. Links and disclosure remain available without JavaScript.
When adding a lab or weekly entry, copy the current header, set its `data-site-path`, location label
and appropriate `aria-current` values, and keep real site routes. Keep the six main destinations
consistent; the menu's Pertzel Lab shortcuts (Season 2 · now, Try it yourself, Season 1 · finished)
change as seasons develop. Lab pages use "Get in touch" (to `/#contact`) as the header button. Every
footer starts with the same links: the email address, Instagram, LinkedIn, GitHub, Substack, the Lab
and Try it yourself. Check both phone/desktop
layouts, keyboard use and the existing journal reading sequence before publishing.
