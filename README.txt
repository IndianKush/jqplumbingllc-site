JQ Plumbing LLC website (jqplumbingllc.com)

This repo is public. Never commit passwords, keys, client files or screenshots.

HOSTING
GitHub Pages, served from the gh-pages branch (made from the dist folder).
dist/CNAME holds the domain. The repo must stay public, or Pages stops serving the site.
Estimate form: AJAX post to FormSubmit (formsubmit.co), no page reload. The target
address is FORM_ENDPOINT at the top of dist/js/site.js.

DOMAIN (GoDaddy DNS). Do NOT change nameservers or any email records.
A  @   185.199.108.153
CNAME www  <github user>.github.io
Leave MX, autodiscover, TXT, SRV and every other record alone.

TRACKING
Everything runs through Google Tag Manager (container GTM-5SBR2GC4), installed on every
page by build.py. Do NOT add gtag.js, GA4 or Google Ads code to the site, or conversions
will be counted twice. Add and change tags inside the GTM container instead.
The site only pushes events to the dataLayer: call_click (every tel: link, with
link_location) and generate_lead (only after a successful form send).

EDITING
Copy, phone, license, areas, services and reviews live in build.py, services.py and data.py.
Edit, then run: python3 build.py

DEPLOY
Commit to main, then publish the dist folder to the gh-pages branch:
git subtree split --prefix dist -b gh-pages && git push -f origin gh-pages
