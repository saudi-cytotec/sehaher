# SehaHer SEO Cluster Map — 2026-11-30

## Scope and guardrails

This is a planning document only. It does not change production content, routing, sitemap, metadata, or indexing directives.

The site is a women's-health educational resource. Keyword coverage must support accurate medical information, medication safety, local regulatory information, and finding licensed healthcare providers. Do not create pages that advertise, sell, source, or promise availability of abortion medicines, or help bypass prescription and local legal controls.

Do not mass-produce city doorway pages. Google explicitly treats substantially similar city pages that funnel users to one destination, and scaled low-value content, as spam risks:
https://developers.google.com/search/docs/essentials/spam-policies

## 1. Existing page inventory observed in the 50-page crawl

| Existing URL | Intended cluster | Action |
|---|---|---|
| / | Main health information hub | Preserve; refine title only after query/page mapping |
| /cytotec/ | Cytotec brand / medicine identity | Keep as primary brand entity page |
| /cytotec-vs-misoprostol/ | Brand vs active ingredient | Keep; avoid duplicate definitions elsewhere |
| /misoprostol/ | Misoprostol active ingredient | Keep as primary ingredient page |
| /misoprostol-medical-information/ | Misoprostol supporting information | Review overlap with /misoprostol/; consolidate only after GSC query comparison |
| /mifepristone/ | Mifepristone active ingredient | Keep as primary ingredient page |
| /pregnancy-termination-medications/ | General medication information | Map broad informational intent here |
| /medication-abortion-information/ | Medical overview / safety | Review overlap with above; do not merge until GSC query and backlink review |
| /cytotec-safety/ | Safety cluster | Keep |
| /cytotec-side-effects/ | Side-effect cluster | Keep |
| /cytotec-uses/ | Approved medical-use information | Keep, ensure official product-label references |
| /cytotec-prescription-status/ | Prescription / regulation | Reframe by country with official authority sources |
| /medicine-authenticity-and-safety/ | Product authenticity and counterfeit prevention | Keep |
| /gulf-medication-information/ | Six-country hub | Strengthen as geographic index |
| /cytotec-saudi-arabia/ | Saudi country hub | Preserve; improve country-specific official references |
| /cytotec-uae/ | UAE country hub | Preserve; improve country-specific official references |
| /cytotec-kuwait/ | Kuwait country hub | Preserve; improve country-specific official references |
| /cytotec-qatar/ | Qatar country hub | Preserve; improve country-specific official references |
| /cytotec-bahrain/ | Bahrain country hub | Preserve; improve country-specific official references |
| /cytotec-oman/ | Oman country hub | Preserve; improve country-specific official references |
| /locations/* | City paths currently redirect to country pages | Do not publish as independent pages until each has unique, verified local value |

## 2. Keyword clusters and canonical ownership

### Cluster A — broad medication information
Primary terms: أدوية إنهاء الحمل، أدوية الإجهاض، معلومات أدوية إنهاء الحمل، الإجهاض الدوائي، medication abortion information.
Canonical owner: /pregnancy-termination-medications/ or /medication-abortion-information/ after a query-level cannibalization review.
Supporting content: medical terminology, general safety context, when to seek urgent care, official health references, country-specific legal and regulatory caveats.

### Cluster B — Cytotec brand
Primary terms: سايتوتك، سايتوتيك، Cytotec، دواء سايتوتك، معلومات سايتوتك.
Canonical owner: /cytotec/.
Supporting pages: /cytotec-vs-misoprostol/, /cytotec-uses/, /cytotec-safety/, /cytotec-side-effects/, /cytotec-200/.
Spelling variants should appear naturally in relevant copy and metadata; do not create separate near-identical pages for سايتوتك and سايتوتيك.

### Cluster C — Misoprostol active ingredient
Primary terms: ميزوبروستول، ميزوبرستول، Misoprostol، معلومات ميزوبروستول.
Canonical owner: /misoprostol/.
Supporting page: /misoprostol-medical-information/ only if its query intent is distinct; otherwise assess consolidation after GSC review.

### Cluster D — Mifepristone active ingredient
Primary terms: ميفيبريستون، ميفيبرستون، Mifepristone، معلومات ميفيبريستون.
Canonical owner: /mifepristone/.
Supporting content: identity, approved indications as per official labels, safety information, contraindication warnings, and country-specific registration status where verifiable.

### Cluster E — safety and medical questions
Topics: الآثار الجانبية، التحذيرات، موانع الاستعمال، التداخلات الدوائية، مصدر الدواء، الدواء الأصلي والمقلد، الحمل خارج الرحم، علامات الخطر، متى أطلب الرعاية الطبية.
Canonical owners: existing safety pages and relevant pregnancy emergency pages. Each question should have one best-fit URL; avoid repeating the same FAQ block across all pages.

### Cluster F — pharmacies, regulation, and care navigation
Search wording may include: صيدليات مرخصة، شروط صرف الأدوية، هل الدواء يحتاج وصفة، الجهات المسؤولة عن تسجيل الأدوية، التحقق من ترخيص الصيدلية.
Do not target transactional phrases such as صيدلية تبيع أدوية الإجهاض as a purchase funnel. Address them only with neutral, factual guidance on checking local licensing, official registration, prescription rules, and legitimate healthcare channels. Never claim stock, sale, delivery, or availability without verifiable lawful evidence.

## 3. Geographic architecture

Parent: /gulf-medication-information/

Country hubs:
- Saudi Arabia: /cytotec-saudi-arabia/
- UAE: /cytotec-uae/
- Kuwait: /cytotec-kuwait/
- Qatar: /cytotec-qatar/
- Bahrain: /cytotec-bahrain/
- Oman: /cytotec-oman/

City candidates for research — not automatic page creation:
- Saudi Arabia: Riyadh, Jeddah, Makkah, Madinah, Dammam, Al Khobar, Taif, Abha, Tabuk, Jazan, Hail, Buraidah, Najran, Yanbu.
- UAE: Dubai, Abu Dhabi, Sharjah, Ajman, Al Ain, Ras Al Khaimah, Fujairah.
- Kuwait: Kuwait City, Hawalli, Salmiya, Farwaniya, Jahra, Ahmadi.
- Qatar: Doha, Al Rayyan, Al Wakrah, Al Khor, Lusail.
- Bahrain: Manama, Muharraq, Riffa, Hamad Town, Isa Town.
- Oman: Muscat, Salalah, Sohar, Nizwa, Sur, Buraimi.

A city page is eligible only when it contains genuinely local information unavailable on the country hub: named official health authorities, verified licensed-care directory sources, local emergency/care pathways, local registration or prescription rules, and clear update dates. If these are not available, keep the city as a section on the country page rather than creating a thin page.

## 4. Internal linking rules

1. Main hub links to six country hubs and the core medicine/safety guides.
2. Each country hub links to relevant ingredient, safety, prescription-status, and official-authority references.
3. City pages, if justified, link back to their country hub and to only the most relevant educational resources.
4. Medicine pages link to one another only where the medical relationship is relevant; avoid forced cross-linking.
5. Use descriptive Arabic anchors, vary naturally, and avoid exact-match anchor repetition.
6. Breadcrumbs: Home > Gulf medication information > Country > City (only for real city pages).
7. Keep canonical URLs self-referencing unless a documented consolidation decision is made.

## 5. Search Console evidence already observed

Last 3 months (2026-08-27 through 2026-11-27), the connected property returned 141 query rows, 71 page rows, and 156 query-page rows. Examples:
- "misoprostol هل يسبب الاجهاض" was associated with /articles/art-1787438833866, which URL inspection reported as 404 at inspection time.
- "سايتوتك في السعوديه" and "سايتوتيك في السعودية" appeared for /articles/art-1787608290963, with very small impression counts.
- /mifepristone/ had 24 impressions and 1 click in the observed period.
These are site-specific observed impressions, not search-volume estimates. Do not infer demand from very small counts.

Country-level site totals in the same period were low and are not keyword-specific: Saudi Arabia 119 impressions / 28 clicks; UAE 43 / 0; Kuwait 39 / 0; Bahrain 7 / 0; Qatar 3 / 0; Oman 7 / 0.

## 6. Technical audit findings (50 crawled pages)

- Audit completed at the 50-page cap; 18 issue rows.
- 1 thin-content warning: /contact/ (120 words).
- 13 long-title notices.
- 1 overlong meta description: /pregnancy/home-test/.
- 1 short meta description: /medicine-authenticity-and-safety/.
- 1 heading-order skip: /articles/.
- Crawl stopped at page limit with 18 URLs not crawled.
- The crawl found /locations/abha/ and /locations/abu-dhabi/ redirecting to country pages; they are not city landing pages.
- This crawler audit is not a substitute for Google Search Console index inspection.

## 7. Priority order

P0 — protect existing URLs and rankings; resolve confirmed 404s with semantically accurate 301 targets; investigate the previously observed 403 responses before expanding.
P1 — query-to-URL map for existing pages; identify cannibalization between broad medication pages and overlapping ingredient pages.
P2 — improve metadata and breadcrumbs based on actual query data; verify medical references, author/reviewer disclosures, and update dates.
P3 — strengthen six country hubs with unique local regulatory and official-source information.
P4 — research and create only qualified city pages with unique local usefulness.
P5 — monitor Search Console by country, query, page, and device after approved changes.

## 8. Change-control rule

All implementation remains on the review branch. No merge, production deployment, mass URL creation, canonical change, noindex, or sitemap removal without explicit owner approval.


## Search Console evidence added 2026-11-30

Source: connected Google Search Console property for sehaher.com, Web search, last 3 months. These are observed clicks, impressions and average positions, not estimated monthly search volumes.

| Query | Clicks | Impressions | Average position | Observed landing page |
|---|---:|---:|---:|---|
| حبوب سايتوتك للبيع في الرياض | 1 | 2 | 6.5 | /articles/art-1787991110851 |
| حبوب اجهاض سايتوتك | 0 | 1 | 3 | /articles/art-1788036603109 |
| حبوب اجهاض سايتوتك | 0 | 1 | 6 | /articles/art-1788036278430 |
| سايتوتيك في السعودية | 2 | 2 | 75 | /articles/art-1787608290963 |
| ميزوبروستول | 0 | 4 | 52.3 | /misoprostol |
| ميفيبريستون اقراص | 0 | 1 | 1 | /mifepristone/ |
| سايتوتك في السعوديه | 2 | 3 | 50 | /articles/art-1787608290963 |
| سايتوتك السعودية | 0 | 1 | 6 | /sources |

### Actions based on the evidence

1. Do not create a new Riyadh sales page. The query contains purchase intent for a prescription medicine. Keep the site's content educational: medicine identity, official regulatory information, safety, and how to consult a licensed clinician. Do not offer sourcing, sale, or procurement.
2. Investigate the two pages appearing for “حبوب اجهاض سايتوتك”. They are different URLs and both have only one impression. Review their titles, content overlap, canonical and internal links before deciding whether to consolidate. Do not redirect or delete either based on this tiny sample alone.
3. Improve the existing /misoprostol/ page as the primary information page for the active ingredient. Explain the generic/brand distinction and link to the official product leaflet and relevant safety page. Avoid duplicating the same topic in another page.
4. Keep /mifepristone/ as the dedicated information page and review its title/snippet, but do not infer a stable #1 position from one impression.
5. Resolve URL ownership before editing article pages: Search Console reports landing pages under /articles/art-..., which do not match the static article paths currently visible in this repository's sitemap. Verify whether these are legacy/dynamic routes, redirects, or a separate publishing layer. Do not edit or redirect these paths until their actual source and canonical destinations are confirmed.
6. Do not generate near-identical city pages. A city page requires distinct, verifiable local health-system information and meaningful user value.

### Data limitations

The sample above is extremely small (1–4 impressions per query in most cases). Treat it as a diagnostic signal only. Reassess after a larger observation window. Search Console average position is not a guaranteed fixed rank and can vary by device, location and query context.
