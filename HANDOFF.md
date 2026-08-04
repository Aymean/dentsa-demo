# Handoff — Dent Medical Center (مجمع عيادات دنت الطبي)

Niche: dentist (real business is a multi-specialty medical complex — dental,
dermatology/cosmetics, laser, skin, and OB-GYN — but dentistry is a core,
prominent department, so it qualifies under the niche and was made the lead
focus of the demo, with the other real departments represented honestly in a
secondary section).

Primary language: Arabic
Old site: https://dent-sa.com/ — NOT dead. Live, fully functional HTTPS
Salla-powered e-commerce/booking storefront with real priced services, a
working WhatsApp CTA, and real doctor listings. The CSV's "no HTTPS; slow
load" badness reasons are stale — HTTPS works fine and the site is fast. Also
found a second real official site, https://dent.sa/ (WordPress, richer
marketing/content site with a full 30-doctor directory, blog, and About
page) — used as the primary content/photo source since it has far more real
material (professional doctor headshots, department pages, real service
copy) than the storefront. Both are genuinely live and linked from the
business's own Instagram bio.
New demo (local): demos-dentsa/index.html
GitHub repo: https://github.com/Aymean/dentsa-demo
Intended live URL: https://dentsa.zaylogear.com/
Real WhatsApp / phone (toll-free hotline, used site-wide for consistency):
+966920016000 (9200 16000) — confirmed on dent.sa's own header/contact page,
dent-sa.com's storefront, the CSV, and the business's own Instagram bio.
Two other real numbers also appear in their Instagram bio (0553916000,
8001216000) but were not used, to keep one consistent CTA number across the
site.
Real email: info@dent.sa (confirmed directly in dent.sa's own site header;
no email was in the CSV)
Socials: Instagram [@dent.sa](https://www.instagram.com/dent.sa/) (~52.4K
followers, confirmed live) · TikTok
[@dent_sa](https://www.tiktok.com/@dent_sa) · X
[@dent_sa](https://x.com/dent_sa) · Snapchat
[dentclinic](https://www.snapchat.com/add/dentclinic) · YouTube
[@Dent_sa](https://www.youtube.com/@Dent_sa)

Key real facts used:
- Google rating 4.3★ — CSV said 4.3/4,100 reviews; direct Maps consent-wall
  access was blocked, but the rating was independently re-confirmed live via
  the actual Google Maps embed card rendered on the demo's own Location
  section during QA, which showed **4.3★ / 4,154 reviews** at the real
  pinned address — so the CSV figure checks out. Displayed as "4,150+" (a
  safe, conservative rounding of the freshly-observed 4,154).
- "+20 years of experience", "+50 specialist doctors", "+12,000 happy
  patients" — all the business's own stated stats from their dent-sa.com
  storefront's "Why Dent" section. (A third-party directory separately says
  the company was registered in 2012 — I deliberately did not also state a
  founding year on the demo, since "+20 years experience" most likely refers
  to combined/founding-team expertise rather than company age, and stating
  both risked an apparent contradiction. Only the business's own literal
  claim is used.)
- MOH-licensed + commercial registration number 1010290022 — both pulled
  directly from dent-sa.com's own trust-badge strip and schema.org markup.
- Real address: Al Mughirah Ibn Shubah Street, King Fahd district, Riyadh
  12274 — confirmed identically across dent-sa.com, dent.sa, and the CSV's
  maps_directions link.
- Real hours: Sat–Thu 8:00 AM–10:00 PM, Friday 3:00 PM–9:00 PM — from the
  storefront's own hours widget (matches an Instagram highlight labeled
  "مواعيد العمل").
- 8 real named dentists used, each with a real professional headshot
  (sourced from dent.sa's own doctors/about pages) and their real stated
  title: Dr. Rana Haddad (General Dentist, 15+ yrs), Dr. Riyadh Al-Wazzan
  (General Dentist), Dr. Mohammed Nawar Jaza (General Dentist), Dr.
  Abdulmajeed Al-Rumi (Saudi Board-certified Pediatric Dentistry), Dr. Dima
  Al-Dulaimi (Pediatric Dentistry Specialist), Dr. Rafah Al-Mosuli (Oral &
  Maxillofacial Surgery Specialist), Dr. Sami Al-Najjar (Maxillofacial
  Surgery Consultant), Dr. Abdulrahman Al-Bassam (Advanced Dentistry
  Consultant). ~20 more real named doctors exist on their site but were left
  out to keep the section scannable; several only had a generic
  silhouette placeholder photo on the business's own site and were skipped
  entirely (no cheap-clipart substitutes used).
- 2 real doctors from the business's other departments used in the "Also At
  Dent Medical Center" section: Dr. Shaimaa Diab (dermatology, cosmetics &
  laser physician) and Raba Issa (skin specialist, 15+ yrs) — both with real
  photos and real titles, to honestly represent the multi-specialty business
  without diluting the dental focus.
- Real dental service list and 2 real prices (1,849 SAR laser cleaning +
  whitening, 749 SAR at-home tray whitening) pulled directly from the live
  storefront's priced catalog; the other 5 services (orthodontics, root
  canal, oral surgery, pediatric dentistry, gum treatment) match the real
  category names from dent.sa's own dental-services page.

New sections added vs old site:
- A single unified dental-first landing page — neither of the business's two
  real sites has one coherent page telling the dental story; dent-sa.com is
  a dense multi-department e-commerce catalog and dent.sa is a general
  multi-page WordPress site with no dedicated dental landing/booking flow.
- A grouped "Meet Our Dentists" section by specialty with real photos — the
  business's own doctors page is one long ungrouped list of 30+ names, most
  with generic placeholder icons instead of the real photos that do exist
  elsewhere on their own site.
- A 4-step WhatsApp-integrated booking flow scoped to dental services — both
  real sites only offer a generic e-commerce "add to cart" flow (dent-sa.com)
  or a plain contact form (dent.sa), not a guided booking flow.
- A real Google rating/reviews trust section surfacing the 4.3★ rating — not
  shown anywhere on either of the business's own sites.
- A trust bar surfacing MOH licensing + commercial registration — present
  only as small text on the storefront, never used as a scannable trust
  signal.
- Persistent mobile bottom CTA bar (Call / Book / WhatsApp) — neither real
  site has a mobile-specific conversion bar.

Notes for next steps:
- This is the first demo built since the CLAUDE.md standing-rules update
  requiring self-hosted IBM Plex Sans / IBM Plex Sans Arabic (replacing
  Tajawal) — fonts were downloaded fresh from Google Fonts' CSS endpoint and
  self-hosted as woff2 files in demos-dentsa/fonts/, since no prior demo had
  these files locally to copy.
- During QA, found and fixed a real CSS bug (not present in prior demos):
  a `height:100%` on direct CSS Grid children with an `auto`-height row is a
  known circular-sizing case that resolves to 0 — this silently zeroed out
  both images in the "Also At Dent Medical Center" section (and, because a
  0-sized element never satisfies the browser's native lazy-load
  intersection check, the images never even fetched). Fixed by switching
  that component from CSS Grid to flexbox with a fixed image width +
  `aspect-ratio` instead of a percentage height — a more broadly safe
  pattern worth reusing for any future side-by-side image/text card.
