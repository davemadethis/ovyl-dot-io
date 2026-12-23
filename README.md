# Ovyl website (static mirror)

Self-contained static copy of the Ovyl marketing site as published on Webflow
on 19 Feb 2025 (the same build captured in `spn2.wacz` on 4 Mar 2025).

- 38 pages: home, about, services, contact, careers (+3 listings), blog (+13 posts),
  11 project case studies, 3 category pages, privacy policy, insights.
- All CSS, JS, fonts and images are local under `assets/`. Links between pages are relative,
  so the site works from any folder or static host.
- Analytics and marketing tags (GTM, GA, Optimize, Hotjar, LinkedIn Insight, RB2B,
  Factors, HubSpot) were removed.
- Still external by design: the Vimeo background video on the home page, YouTube/Vimeo
  embeds in posts, one Rippling careers embed, and outbound links.
- The contact and career forms post to Webflow and will not submit from a static copy.

Preview locally:

    python3 -m http.server 8787

then open http://localhost:8787/
