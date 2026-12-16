# SehaHer — Master Keyword & Search-Intent Map
**Date:** 2026-12-16  
**Branch:** seo/gulf-womens-health-master-map-2026-12-16  
**Status:** Review deliverable only. No production merge or deployment.

## Executive decision

The site already has six country information hubs, a Gulf hub, two broad medication-information URLs, several medicine-specific pages, pharmacy-service pages, and legacy city folders. The correct next step is not to multiply URLs for every spelling, country, and city. It is to assign one owner URL to each distinct *safe informational intent*, consolidate synonyms inside that page, and keep local pages only when they contain verifiable local information that is genuinely different.

This map deliberately excludes optimization that would help users procure, buy, source, or bypass prescription controls for abortion medicines. Search phrases with transactional intent may be monitored as risk/intent signals, but they must not be turned into sales funnels, WhatsApp purchase CTAs, stock claims, or city doorway pages. The content scope is neutral medical education, medicine identity and safety, official registration/prescription information, and access to licensed care.

## 1. Current architecture observed

### Core URLs in sitemap
- `/` — site entry point / women's-health information hub.
- `/gulf-medication-information/` — Gulf-wide regulatory-information index.
- `/cytotec/` — Cytotec brand identity and general medicine information.
- `/misoprostol/` — Misoprostol active-ingredient owner.
- `/misoprostol-medical-information/` — secondary Misoprostol page; overlap review required.
- `/cytotec-vs-misoprostol/` — brand-vs-active-ingredient distinction.
- `/pregnancy-termination-medications/` — broad medication-information guide.
- `/medication-abortion-information/` — overlapping broad medical overview; query-level review required.
- `/mifepristone/` — Mifepristone information.
- `/cytotec-uses/`, `/cytotec-safety/`, `/cytotec-side-effects/`, `/cytotec-pregnancy/`, `/cytotec-200/`, `/cytotec-and-ectopic-pregnancy/` — supporting medical subtopics.
- `/cytotec-prescription-status/` — prescription/regulatory information.
- `/medicine-authenticity-and-safety/` — authenticity and medicine-safety checks.
- `/cytotec-price-availability/` — currently transactional in wording and CTA; must not become a procurement path for restricted medicines. Reframe only after regulatory review.
- `/cytotec-saudi-arabia/`, `/cytotec-uae/`, `/cytotec-kuwait/`, `/cytotec-bahrain/`, `/cytotec-qatar/`, `/cytotec-oman/` — six country hubs.
- `/pharmacy-services/` and country subpages — separate service/organization information; do not let these compete for medicine-information queries.
- `/articles/` and individual articles — supporting editorial content.
- Pregnancy education URLs — separate topic cluster; do not force-link them into every medicine page.

The sitemap inspected on this branch contains the six Cytotec country URLs and does not list the old `/locations/*` URLs as indexable entries.

### City folders and redirects
The repository contains old city folders, including Riyadh, Jeddah, Makkah, Madinah, Khobar, Qassim, Qatif, Tabuk, Manama, Muscat, Kuwait City, and Sharjah. The current `_redirects` file redirects these legacy city paths to their country hubs (Saudi cities to `/cytotec-saudi-arabia/`, Abu Dhabi to `/cytotec-uae/`). The city folders therefore are not independent landing pages in the current sitemap. Keep this architecture unless a city page earns a separate purpose through verified local health-system information and a real user need.

## 2. Master keyword ownership

| Cluster | Primary query family / synonyms | Intent to serve | Owner URL | Supporting URLs | Decision |
|---|---|---|---|---|---|
| Brand identity | سايتوتك، سايتوتيك، سيتوتك، Cytotec، دواء سايتوتك | Informational: identify the brand and explain what the name refers to | `/cytotec/` | `/cytotec-vs-misoprostol/`, `/cytotec-200/` | KEEP one owner; include spelling variants naturally. Never create a separate URL for سايتوتيك. |
| Active ingredient | ميزوبروستول، ميزوبرستول، Misoprostol، معلومات ميزوبروستول | Informational / medicine literacy | `/misoprostol/` | `/misoprostol-medical-information/` | KEEP `/misoprostol/` as primary owner. Audit secondary page for a genuinely distinct safety scope; otherwise consider a merge only after Search Console and backlink review. |
| Brand vs ingredient | الفرق بين سايتوتك وميزوبروستول، هل سايتوتك هو ميزوبروستول | Clarification / comparison | `/cytotec-vs-misoprostol/` | `/cytotec/`, `/misoprostol/` | KEEP; do not repeat a full comparison on every page. |
| Broad medication information | أدوية إجهاض الحمل، حبوب إجهاض الحمل، أدوية إنهاء الحمل، الإجهاض الدوائي، معلومات الأدوية | Medical information / safety, not procurement | `/pregnancy-termination-medications/` | `/medication-abortion-information/`, `/mifepristone/`, `/misoprostol/` | PROVISIONAL OWNER. Compare both broad URLs by query, content, backlinks, and canonical before any merge. Do not create a URL per synonym. |
| Medication overview / safety context | معلومات الإجهاض الدوائي، سلامة الإجهاض الدوائي، المخاطر العامة | Medical overview and safety context | `/medication-abortion-information/` only if its distinct scope is maintained | `/pregnancy-termination-medications/`, `/cytotec-safety/` | REVIEW overlap. If no distinct audience question exists, consolidate into the broad owner after evidence review. |
| Side effects | أضرار سايتوتك، أعراض سايتوتك، الآثار الجانبية لسايتوتك | Safety information | `/cytotec-side-effects/` | `/cytotec-safety/` | KEEP distinct only if one page is side-effects and the other is precautions/urgent warning signs; otherwise merge conceptually. |
| Safety / warning signs | مخاطر سايتوتك، تحذيرات سايتوتك، متى أطلب المساعدة | Safety / urgent-care awareness | `/cytotec-safety/` | `/cytotec-side-effects/`, `/cytotec-and-ectopic-pregnancy/` | KEEP with clear scope; do not repeat identical warning sections everywhere. |
| Uses / approved indications | استخدامات سايتوتك، دواعي استعمال Cytotec | Medicine information | `/cytotec-uses/` | `/cytotec/` | KEEP only with current official product-label references and clear distinction between approved and off-label use. |
| Product strength / label | سايتوتك 200، Cytotec 200، تركيز سايتوتك | Label literacy / product identification | `/cytotec-200/` | `/cytotec/`, `/medicine-authenticity-and-safety/` | KEEP informational; no dose, regimen, or self-use instructions. |
| Pregnancy-related safety | سايتوتك والحمل، ميزوبروستول والحمل | Medical safety | `/cytotec-pregnancy/` | `/cytotec-safety/`, `/pregnancy-termination-medications/` | KEEP if clinically reviewed and non-instructional. |
| Ectopic pregnancy | الحمل خارج الرحم، أعراض الحمل خارج الرحم، سايتوتك والحمل خارج الرحم | Emergency awareness | `/cytotec-and-ectopic-pregnancy/` | `/pregnancy/ectopic-pregnancy-warning-signs/` | Distinguish medicine-specific misconception correction from general ectopic-pregnancy symptoms; cross-link once where useful. |
| Authenticity | سايتوتك الأصلي، التحقق من الدواء، تسجيل الدواء، النشرة المعتمدة | Consumer safety / verification | `/medicine-authenticity-and-safety/` | Country hub, `/cytotec/` | KEEP; use official registry/leaflet links, not unsupported authenticity guarantees. |
| Prescription and regulation | هل سايتوتك يحتاج وصفة، شروط صرف الدواء، تسجيل سايتوتك | Regulatory information | `/cytotec-prescription-status/` plus the relevant country hub | `/gulf-medication-information/` | KEEP general verification method; country-specific conclusions must live on the relevant country page and cite current official sources. |
| Country-specific Cytotec information | سايتوتك في السعودية/الإمارات/الكويت/البحرين/قطر/عُمان; سايتوتيك في [الدولة] | Local medical/regulatory information | The matching `/cytotec-[country]/` page | `/gulf-medication-information/`, relevant medicine/safety pages | KEEP six country owners. Use synonyms in each page naturally. Each needs local authority sources, country-specific rules, and distinct content. |
| Country-specific broad medication wording | أدوية إجهاض الحمل في [الدولة]، حبوب إجهاض الحمل في [الدولة] | Ambiguous; may be informational or transactional | No separate owner yet; direct to the appropriate country hub only for neutral regulatory/medical context | Broad guide + matching country hub | DO NOT CREATE six extra pages now. Add a carefully sourced section to the country hub only if it answers a distinct local question. Do not target buying/availability intent. |
| City + medicine wording | سايتوتك في الرياض/جدة/مكة/المدينة/دبي/الشارقة/مسقط وغيرها | Often local/procurement intent; local medical information only if evidence exists | Country hub | City section inside country hub if genuinely useful | DO NOT CREATE doorway pages. Existing city paths redirect to country owners. |
| Price / sale / sourcing | سعر، شراء، للبيع، متوفر، توصيل، وين ألقى، صيدلية تبيع، بدون وصفة، واتساب للطلب | Transactional/procurement | No SEO sales owner for restricted medicines | Neutral official regulatory and safety resources only | EXCLUDE from commercial SEO, CTAs, stock claims, and local procurement pages. Reassess page `/cytotec-price-availability/` for compliance and reframe as neutral verification guidance only after legal review. |

## 3. Country owner matrix

| Country | Existing owner | City URLs | Local content required before adding any city page |
|---|---|---|---|
| Saudi Arabia | `/cytotec-saudi-arabia/` | Legacy Riyadh, Jeddah, Makkah, Madinah, Dammam, Khobar, Qassim, Qatif, Tabuk, Abha, Ahsa paths redirect to country page | SFDA/MOH source material, exact local care pathways where relevant, verified facility directory, update date |
| UAE | `/cytotec-uae/` | Abu Dhabi and Sharjah legacy paths redirect to country page | EDE plus applicable emirate health authority information; distinguish product registration from facility licensing |
| Kuwait | `/cytotec-kuwait/` | Kuwait City legacy path redirects to country page | Current MOH/official drug-registry information and licensed-care pathways |
| Bahrain | `/cytotec-bahrain/` | Manama legacy path redirects to country page | NHRA/MOH official information and current local pathways |
| Qatar | `/cytotec-qatar/` | No independent city page justified from current evidence | MoPH official information and verified care pathways |
| Oman | `/cytotec-oman/` | Muscat legacy path redirects to country page | MOH official information and verified local pathways |

**Rule:** Do not use a city name as a token replacement in duplicated copy. A city page must contain information that is not already answered by its country page and must cite official local sources. Otherwise keep the city name out of a separate indexable URL.

## 4. Pages with possible cannibalization or scope confusion

| Pair / group | Why it overlaps | Required evidence | Current action |
|---|---|---|---|
| `/pregnancy-termination-medications/` vs `/medication-abortion-information/` | Both can own broad medication-abortion informational queries | GSC query-page rows, page titles/H1/body comparison, backlinks, canonical and internal links | HOLD; no redirect until evidence is checked |
| `/misoprostol/` vs `/misoprostol-medical-information/` | Same active ingredient and similar broad informational intent | Same evidence as above | Keep first as primary; differentiate secondary as safety-only or consolidate after review |
| `/cytotec/` vs each country Cytotec page | Shared brand definition can be repeated across country pages | Content comparison and query segmentation by country | Global page owns general identity; country pages use a short definition and focus on local regulation/sources |
| `/cytotec-safety/` vs `/cytotec-side-effects/` | Repeated warnings may blur scope | Heading and section-level comparison | Separate safety precautions/urgent action from side-effect catalog; remove repeated blocks |
| `/cytotec-price-availability/` vs country hubs and pharmacy-services pages | Commercial wording and CTAs appear across multiple page types | Compliance review, verified business/service facts, query intent | Do not optimize procurement; neutralize or remove sales-oriented intent after owner/legal approval |
| `/pharmacy-services/[country]/` vs `/cytotec-[country]/` | Could both compete for country + pharmacy/medicine terms | Titles, H1s, page purpose, verified entity/service data | Pharmacy services page owns actual pharmacy/service information; Cytotec country page owns neutral medicine/regulatory education |

No merge, redirect, canonical change, noindex, or sitemap deletion is authorized by this planning file. These decisions require GSC and link evidence plus owner review.

## 5. Internal linking graph

- Homepage → Gulf hub, six country hubs, brand/ingredient pages, broad medication information, safety and trust resources.
- Gulf hub → six country hubs only; it should be a navigation page, not a duplicate of each country article.
- Each country hub → `/cytotec/`, `/misoprostol/`, `/cytotec-prescription-status/`, `/medicine-authenticity-and-safety/`, and only the safety pages relevant to its content.
- `/cytotec/` ↔ `/misoprostol/` through `/cytotec-vs-misoprostol/`; avoid repeating the full comparison.
- Broad medication guide → relevant medicine pages and safety resources; it must not reproduce all their content.
- Each supporting article → one best-fit owner page plus its primary source(s). FAQ answers should be concise and link to the complete owner page rather than duplicate it.
- Pharmacy service pages → contact/service details only when factual and verified; do not use them as purchase funnels for restricted medicines.
- All links should be ordinary crawlable HTML anchors. Every indexable page should have at least one relevant internal link.

## 6. Content uniqueness specification

For every page retained:
1. Define one user question in one sentence before editing.
2. Write a unique title, H1, introduction, and page outline.
3. Add local facts only when the relevant official authority or licensed-care source is linked and current.
4. Do not repeat identical FAQ blocks, generic warning paragraphs, or the same city/country paragraph across pages.
5. Keep a short shared safety notice if needed, but do not count it as the page's unique value.
6. Cite primary sources close to the claim; record the source owner and last-checked date.
7. Show author/reviewer credentials only when true and documented. Never claim medical review that did not occur.
8. Do not write to a target word count. Expand only where the user question needs explanation and evidence.

## 7. Technical and governance checks

- Sitemap should contain only canonical, indexable URLs that return HTTP 200; city redirect URLs should remain absent.
- Check canonical, robots/noindex, status, redirects, internal links, and sitemap membership together before any URL change.
- Preserve current image assets, logo, contact number, WhatsApp destinations, DNS, and existing URL slugs unless separately authorized.
- Do not assume a GitHub commit equals a Cloudflare production deployment.
- The current sitemap includes country and topical pages; the legacy city folders are not listed as indexable entries.
- The current `_redirects` file confirms the legacy city redirects. Preserve them unless a separately tested and approved replacement exists.
- Verify the current sitemap URL count from the actual XML before reporting it; historical planning files contain different counts and should not be treated as current state.
- Search Console is required before final cannibalization decisions. The older cluster-map query sample is small and dated; it is not enough to decide merges or infer search volume.

## 8. Execution order and acceptance criteria

### Phase A — map and ownership (this file)
- [x] Inspect current sitemap and legacy city redirects.
- [x] Assign a provisional owner to each main intent cluster.
- [x] Flag duplicate/overlapping page pairs.
- [x] Define country and city page rules.

### Phase B — evidence review (next implementation pass)
- [ ] Export current GSC queries and page rows for the last 3 months and 28 days.
- [ ] Compare the two broad medication pages and two Misoprostol pages by query, clicks, impressions, CTR, position, backlinks, and content similarity.
- [ ] Verify all six country pages against current official local sources.
- [ ] Crawl every sitemap URL for status, canonical, title, meta description, H1, word/content uniqueness, internal links, and indexability.
- [ ] Compare each `pharmacy-services` page against its country medicine page for duplicate claims and commercial CTAs.

### Phase C — approved content/technical edits
- [ ] Rewrite only pages with a documented content gap and a unique intent.
- [ ] Remove repeated boilerplate where it weakens page-specific value.
- [ ] Correct internal links and breadcrumbs without changing URLs.
- [ ] Make any canonical/redirect/noindex/sitemap change only after evidence and explicit approval.

### Phase D — QA and release gate
- [ ] Validate HTML and mobile layout.
- [ ] Confirm no broken internal links or redirect loops.
- [ ] Confirm sitemap/canonical/indexability consistency.
- [ ] Review all medical and regulatory claims with a qualified reviewer.
- [ ] Deploy only after explicit owner approval; then submit sitemap and monitor GSC.

## 9. Source principles
- Google Search Central: helpful, reliable, people-first content and additional care for health-related YMYL topics.
- Google Search Central: crawlable links and descriptive anchor text.
- Google Search Central: canonicalization is a hint; Google may select a different canonical when pages are substantially similar.

This document is a site-architecture and content-quality plan, not medical, legal, or regulatory advice. It does not establish that any medicine is registered, available, or lawfully dispensable in any country.


## 10. Live crawl snapshot — 2026-12-16

Source: OpenSEO project crawl for `https://sehaher.com/`, audit `1c2c4dcf-8f5f-485f-9b2e-83b59ac3dc87`, completed 2026-12-16. This is a crawler snapshot, not Google Search Console data.

- 50 pages crawled; the crawler reported 29 additional URLs not crawled because the 50-page cap was reached.
- The only issue row reported was `crawl-page-limit`. This means no other issue was detected within the 50-page sample; it does not certify the remaining 29 URLs.
- All returned pages in this sample had HTTP 200, one H1, a title, a meta description, and were marked indexable by the crawler.
- The crawl showed no missing image alt text in the sampled pages.
- Response times in the sample were generally fast (roughly 33–182 ms).

### Sampled content gaps by word count

| URL | Words | Observation | Priority |
|---|---:|---|---|
| `/misoprostol-medical-information/` | 191 | Very short and overlaps the primary `/misoprostol/` page (2,112 words) | P1: decide whether to remove distinct content, rewrite as a genuinely separate subtopic, or consolidate after evidence |
| `/medicine-authenticity-and-safety/` | 198 | Thin for a trust/safety topic | P1: add source-led verification steps and local registry links |
| `/cytotec-vs-misoprostol/` | 223 | Short clarification page | P2: keep concise if it answers only the brand-vs-ingredient question; avoid padding |
| `/gulf-medication-information/` | 254 | Thin geographic navigation hub | P1: make it a useful index with six country summaries and official authority links |
| `/cytotec-safety/` | 272 | Thin safety page; potential overlap with side-effects page | P1: define safety/precautions/urgent care scope |
| `/cytotec-prescription-status/` | 363 | Short general regulatory page | P1: distinguish general verification steps from country-specific legal conclusions |
| `/cytotec-200/` | 364 | Short product-label literacy page | P2: expand only with verified label/registration facts; no self-use instructions |
| `/cytotec-uses/` | 406 | Short medical-use page | P1: require official product-label references and qualified medical review |
| `/cytotec-side-effects/` | 405 | Short safety page | P1: source-led side-effect and urgent-care distinctions; avoid duplicating `/cytotec-safety/` |

Word count is a diagnostic, not a ranking target. The appropriate fix may be a concise page with a precise purpose rather than adding generic text.

### Observed country page sample

| Country URL | Words | Crawled status |
|---|---:|---|
| `/cytotec-saudi-arabia/` | 1,543 | 200 / indexable |
| `/cytotec-uae/` | 1,378 | 200 / indexable |
| `/cytotec-kuwait/` | 1,662 | 200 / indexable |
| `/cytotec-bahrain/` | 1,290 | 200 / indexable |
| `/cytotec-qatar/` | 1,618 | 200 / indexable |
| `/cytotec-oman/` | 1,601 | 200 / indexable |

The country pages have separate URLs and titles, but their repeated page patterns mean that word count alone cannot prove uniqueness. The next pass must compare country-specific official sources, local regulatory statements, unique headings, and paragraph-level similarity. Do not create new city pages from these counts.

### Search Console connection limitation

The OpenSEO project context currently reports:
- Google Search Console: **not connected**
- Google Analytics: **not connected**
- No saved reports in this OpenSEO project.

Therefore, query-to-page cannibalization cannot yet be confirmed from current first-party performance data. The earlier Search Console samples in historical planning documents are dated and small; they are not a substitute for a current query-page export. Connect the correct SehaHer Search Console property in the OpenSEO project before making merge, redirect, canonical, or noindex decisions.

### Updated implementation gate

- [x] Create master intent/keyword ownership map on review branch.
- [x] Inspect current sitemap and redirects.
- [x] Read the latest available 50-page crawl and record its cap.
- [ ] Crawl/review the remaining 29 discovered URLs.
- [ ] Connect GSC and retrieve query + page data for 3 months and 28 days.
- [ ] Compare repeated content across all six country hubs.
- [ ] Only then prepare a page-by-page edit plan and request approval for any consequential URL/indexing changes.


### Paragraph-level uniqueness comparison — six country pages

A local text comparison was run against the six country HTML files on this branch. The comparison removed HTML tags and compared five-word phrase shingles; it is a diagnostic similarity signal, not a Google duplicate-content score.

| Pair | Text similarity (5-word shingle Jaccard) | Interpretation |
|---|---:|---|
| Kuwait vs Qatar | **68.1%** | High overlap; manual rewrite of shared body sections is the first country-page content priority |
| Bahrain vs Oman | 38.3% | Noticeable template/boilerplate overlap; inspect shared sections |
| Bahrain vs Qatar | 37.7% | Noticeable template/boilerplate overlap; inspect shared sections |
| Kuwait vs Bahrain | 36.7% | Noticeable template/boilerplate overlap; inspect shared sections |
| Qatar vs Oman | 36.4% | Noticeable template/boilerplate overlap; inspect shared sections |
| Kuwait vs Oman | 34.9% | Noticeable template/boilerplate overlap; inspect shared sections |
| UAE against other country pages | 12.3–14.3% | Lower overlap in this comparison |
| Saudi Arabia against other country pages | 10.5–11.9% | Lower overlap in this comparison |

The Kuwait and Qatar pair also contains multiple exactly repeated long paragraphs, not merely shared navigation. Examples include the same generic copy on result-page reliability, medicine verification, urgent-care guidance, pharmacy/contact limitations, and FAQ answers. Some shared safety language is appropriate, but repeated long explanatory blocks weaken country-specific value.

**Action:** rewrite the Kuwait and Qatar pages as separate local resources. Retain a brief shared safety notice if needed, but replace repeated body sections with unique, verified local material: the responsible authority, exact official registry or circular, what that source does and does not establish, the local complaint/verification pathway, and the date checked. Do not add city pages or procurement CTAs. Review Bahrain/Oman next. This is an editorial priority, not a decision to merge country URLs.


## 11. Content implementation completed on review branch — 2026-12-16

Three existing pages were rewritten in the review branch only:

1. `/cytotec-price-availability/`
   - Repositioned from price/stock and WhatsApp inquiry intent to neutral product-registration and regulatory-verification information.
   - Removed the page-specific WhatsApp purchase/availability CTA and all claims that an inquiry could provide price or stock.
   - Preserved the existing URL, canonical, site logo, shared stylesheet, and page identity assets.
   - No sitewide phone number, WhatsApp configuration, DNS, robots, or sitemap files were changed.

2. `/cytotec-kuwait/`
   - Rewritten around Kuwait's Ministry of Health and the published pharmaceutical product-registration requirements.
   - Explains the difference between the general registration framework and proof of registration for a specific product.
   - Links to the official Ministry of Health and its published registration documents.
   - Does not claim that Cytotec or a similar product is currently registered, available, or dispensable in Kuwait.

3. `/cytotec-qatar/`
   - Rewritten around Qatar's Ministry of Public Health, Department of Pharmacy and Drug Control, and Department of Healthcare Professions.
   - Adds the official DHP/2025/04 circular (24 April 2025) as a source about licensing and regulated pharmacy practice.
   - Separates practitioner licensing from product registration; the circular is not presented as proof of registration for a specific medicine.

### Before/after similarity check

The same local five-word-shingle comparison was repeated after the Kuwait and Qatar rewrites:

- Kuwait vs Qatar: **68.1% → 5.7%**
- Kuwait vs UAE: 12.9% → 0.5%
- Kuwait vs Bahrain: 36.7% → 0.5%
- Kuwait vs Oman: 34.9% → 0.5%
- Qatar vs UAE: 12.3% → 0.3%
- Qatar vs Bahrain: 37.7% → 0.3%
- Qatar vs Oman: 36.4% → 0.3%

The comparison is a local diagnostic, not a Google duplicate-content score. The sharp reduction confirms that the repeated Kuwait/Qatar body copy was removed. Bahrain/Oman remain the next pair to review (38.3%).

The rewritten Kuwait and Qatar pages are shorter (625 and 609 extracted words respectively). This is intentional: they now focus on country-specific regulatory information rather than repeated generic paragraphs. Add further copy only when supported by additional official local material.

### Release status

- All three edits are committed to `review/nahdi-neutral-content-2026-12-16`.
- No production merge, deployment, URL change, canonical change, robots change, sitemap change, image change, or sitewide WhatsApp/DNS change was made.
- The legacy `/cytotec-price-availability/` slug remains unchanged pending a later indexing decision based on first-party performance data.
- Google Search Console remains unconnected. Do not infer query rankings, clicks, CTR, or actual cannibalization from the crawler or text-similarity check.


## 12. Further country-page and intent cleanup — 2026-12-16

Two more country pages were rewritten using current official regulatory references:

- `/cytotec-bahrain/`: now explains the NHRA distinction between product classification and separate product registration, links to Bahrain's official classification and new-medicine-registration services, and explicitly avoids claiming that a named Cytotec/Misoprostol product is registered.
- `/cytotec-oman/`: now focuses on Oman's Drug Safety Center, its published responsibilities for product registration, pharmacy/pharmacist licensing, drug control and post-marketing surveillance, and its product-registration/classification services. It distinguishes regulator functions from proof of registration for any specific product.

The old repeated commercial/availability paragraphs, page-level price/stock inquiry sections, medicine-specific WhatsApp inquiry buttons, and Oman inventory widget script were removed from these two medicine-information pages. The existing hero images and site logo assets were retained. The site's general WhatsApp configuration and contact number were not changed.

### Current country-page text similarity snapshot

| Pair | Similarity |
|---|---:|
| Bahrain vs Oman | 14.1% |
| Saudi Arabia vs UAE | 11.9% |
| Bahrain vs Qatar | 8.5% |
| Kuwait vs Oman | 8.2% |
| Qatar vs Oman | 8.1% |
| Kuwait vs Bahrain | 8.0% |
| Kuwait vs Qatar | 5.7% |

The same five-word-shingle Jaccard diagnostic was used. This is a local content comparison, not a Google metric. The Bahrain/Oman pair fell from 38.3% to 14.1% after both pages were rewritten.

### Secondary Misoprostol URL given a distinct purpose

- `/misoprostol/` remains the main owner for general active-ingredient information.
- `/misoprostol-medical-information/` has been rewritten as a focused guide to reading the official product leaflet and checking product identity, strength/form, warnings, interactions, source and update date.
- The secondary URL remains unchanged, with its existing canonical retained. No redirect or noindex decision was made.

### Official references checked during this pass

- Kuwait Ministry of Health: published pharmaceutical product registration requirements and local-agent process.
- Qatar Ministry of Public Health: DHP/2025/04 circular (24 April 2025) on regulated pharmacy practice and licensing.
- Bahrain NHRA / Bahrain National Portal: product classification service, new medicine registration service, and medicine import licensing.
- Oman Ministry of Health Drug Safety Center: official center responsibilities, pharmaceutical product registration and product classification services.

These references support descriptions of the regulatory bodies and processes only. They do not establish current registration, availability, prescription status, or suitability of Cytotec/Misoprostol products in any of the four countries.

## 13. Updated work status

- [x] Master intent map created.
- [x] Live 50-page crawl findings recorded.
- [x] Kuwait and Qatar country pages rewritten to remove duplicated blocks.
- [x] Bahrain and Oman country pages rewritten with country-specific regulator information.
- [x] Price/availability landing page changed to neutral registration-verification education; page-specific availability/WhatsApp CTA removed.
- [x] Secondary Misoprostol page assigned a distinct leaflet-verification purpose.
- [x] Post-edit country text similarity rechecked.
- [ ] Review Saudi Arabia and UAE pages for the same commercial boilerplate and verify their official sources.
- [ ] Review all remaining URLs and internal links beyond the 50-page crawl cap.
- [ ] Connect Search Console when account access is restored; query-level cannibalization remains unverified.
- [ ] Run a build/link/HTML QA against the deployed preview or local build environment.
- [ ] Obtain owner approval before production merge/deploy or indexing/URL changes.


### Asset and template QA note

- Preserved the existing logo and the Bahrain hero image.
- Kuwait and Qatar pages retain the existing Gulf information social-card image.
- The Oman page referenced an image filename that is not present in the repository. Replaced that broken reference with the existing `/assets/معلومات-الأدوية-في-دول-الخليج.webp` asset.
- Verified the referenced binary assets exist in the branch using GitHub's base64 content endpoint.
- Confirmed each of the six country pages has one H1 and a canonical link.
- `robots.txt`, `_redirects`, `sitemap.xml`, sitewide WhatsApp configuration, logo files, DNS, and production deployment were not changed.
- The current full-domain OpenSEO audit was rerun after the first content pass but remains capped at 50 pages on the connected Free plan; it completed with `crawl-page-limit`. It does not test the unpublished branch edits because the branch is not deployed.



## Arabic-first implementation rules (confirmed 2026-12-16)

The site is an Arabic-language publication. Arabic is the primary language for all page content, metadata, navigation, headings, accessibility labels, and editorial explanations. English is retained only where it is a useful medicine/brand spelling, scientific term, acronym, or official source title.

- Preserve `<html lang="ar" dir="rtl">` on Arabic pages.
- Write natural Arabic titles and meta descriptions; do not create English-language variants merely to target transliterations.
- Consolidate spelling variants such as «سايتوتك»، «سايتوتيك»، and Cytotec in the appropriate Arabic owner page rather than generating duplicate URLs.
- Use Arabic internal-link anchors that describe the destination clearly.
- Keep English scientific names in parentheses where they improve identification (e.g. Misoprostol), not as a substitute for Arabic explanations.
- Check RTL layout, breadcrumb order, navigation, image alt text, and mobile reading flow when rendering is available.
- Do not translate official agency names or legal terms loosely; preserve the official Arabic name and add the English name only when useful.

## Additional review-branch edits — 2026-12-16

- `cytotec-saudi-arabia/index.html`: removed the page-specific commercial inquiry section, price/availability WhatsApp CTA, and WhatsApp-linked promotional image. Replaced the closing sales prompt with a neutral Arabic information-boundary notice. The general site-wide contact configuration was not changed.
- `cytotec-uae/index.html`: same page-level cleanup; preserved Arabic page identity and local content.
- `cytotec-vs-misoprostol/index.html`: removed its page-specific price/availability WhatsApp CTA and contact banner.
- `pregnancy-termination-medications/index.html`: removed the page-specific commercial CTA and replaced it with a neutral Arabic notice.
- `medicine-authenticity-and-safety/index.html`: removed an empty WhatsApp-linked contact banner that did not add useful information.
- No URL, canonical, robots, sitemap, DNS, global WhatsApp configuration, production branch, or deployment changes were made.

## Remaining validation notes

- Saudi and UAE pages still need a source-by-source check of every local regulatory statement and a full visual/RTL render check. A previously embedded Saudi product-register statement should be revalidated against the current SFDA record before production publication.
- Pages with informational overlap still require editorial comparison: `/cytotec-uses/`, `/cytotec-safety/`, `/cytotec-side-effects/`, `/cytotec-prescription-status/`, `/cytotec-vs-misoprostol/`, `/pregnancy-termination-medications/`, and `/medication-abortion-information/`.
- Arabic-language implementation must be checked on pharmacy-service pages as a separate service-intent cluster. Avoid implying stock, dispensing, delivery, partnerships, or product access unless independently documented and legally appropriate.
- Google Search Console remains unavailable to this workflow; no query, click, CTR, impression, or ranking claims are made.


## User-preserved commercial elements and subsequent review — 2026-12-16

The user explicitly confirmed that WhatsApp numbers/links, images, prices, and all buttons must remain untouched. Accordingly, any page-level edits made during the immediately preceding review that removed or replaced these elements were reverted from the exact pre-edit branch versions:
- `cytotec-saudi-arabia/index.html`
- `cytotec-uae/index.html`
- `cytotec-vs-misoprostol/index.html`
- `pregnancy-termination-medications/index.html`
- `medicine-authenticity-and-safety/index.html`
- `services/index.html`

No site-wide WhatsApp script, phone number, images, price content, buttons, or product/service UI was intentionally modified in the restored versions. The pharmacy-services overview and country pages were inspected: they are Arabic RTL, have Arabic metadata and canonical URLs, and contain explicit wording that branch/license claims must be verified; no changes were required there.

## Arabic city-page review

The 18 city/location pages checked all use `lang="ar" dir="rtl"`, Arabic title/description/H1, and existing canonical URLs. Their titles and descriptions are Arabic-first. This review did not alter the city pages, their images, WhatsApp links, prices, or buttons. City-page uniqueness and indexation decisions remain subject to evidence; do not mass-generate more city pages or alter canonicals/noindex based on assumptions.

## Additional editorial cleanup

- `medication-abortion-information/index.html`: removed a short introductory set of repeated H2 sections that duplicated the more detailed sections later in the same article. Preserved the local-country links, detailed Arabic explanations, warning content, WHO source link, canonical URL, and all existing assets and site UI.
- No URL, canonical, robots, sitemap, DNS, production branch, or deployment changes were made.


## Country search-intent implementation review — 2026-12-16

The six existing country pages are the sole country-level owners for neutral medical and regulatory information. Their title and meta description now use a consistent country-specific informational framing around the broad query family **أدوية إجهاض الحمل في [الدولة]**. The pages remain about medicine identity, safety, local regulatory authorities, registration checks, and official information—not purchasing or obtaining medicines.

| Country | Sole country owner | Country-level informational phrase | Supporting scope |
|---|---|---|---|
| السعودية | `/cytotec-saudi-arabia/` | أدوية إجهاض الحمل في السعودية؛ معلومات سايتوتك وميزوبروستول | Saudi regulatory/official verification, product information and safety |
| الإمارات | `/cytotec-uae/` | أدوية إجهاض الحمل في الإمارات؛ معلومات سايتوتك وميزوبروستول | UAE health authorities, product information and safety |
| الكويت | `/cytotec-kuwait/` | أدوية إجهاض الحمل في الكويت؛ التسجيل والمصادر الرسمية | Kuwait MOH registration and official verification |
| البحرين | `/cytotec-bahrain/` | أدوية إجهاض الحمل في البحرين؛ التسجيل والمصادر الرسمية | NHRA and local regulatory verification |
| قطر | `/cytotec-qatar/` | أدوية إجهاض الحمل في قطر؛ الجهات الصحية والمعلومات الرسمية | MoPH, pharmacy regulation and official verification |
| عُمان | `/cytotec-oman/` | أدوية إجهاض الحمل في عُمان؛ مركز سلامة الدواء والمصادر الرسمية | Drug Safety Center and official verification |

### Exact phrase handling and boundaries

- The phrase family `أدوية إجهاض الحمل في [الدولة]` is treated only as a request for neutral medical/regulatory information on the existing country owner.
- The wording `حبوب إجهاض الحمل في [الدولة]` may be acknowledged only in an explanatory medical-information context; do not build a page, title, CTA, or funnel that helps purchase, source, locate stock, arrange delivery, or bypass prescription controls.
- Variants such as `سايتوتك`, `سايتوتيك`, and `Cytotec` remain synonyms on the same country owner. Do not create separate spelling-variant URLs.
- City modifiers (Riyadh, Jeddah, Makkah, Madinah, Dubai, Abu Dhabi, Sharjah, Kuwait City, Manama, Doha, Muscat, and others) remain served by the matching country page unless a distinct, verified local healthcare-information need is demonstrated. No doorway pages.
- No price, stock, sales, WhatsApp, delivery, or without-prescription keyword targeting was added. Existing commercial UI and contact elements were not edited in this metadata pass.
- No URL, canonical, robots, sitemap, image, button, WhatsApp number/link, or price content was changed. No production deployment.



## 14. Historical performance comparison — recovery baseline (2026-12-16)

### Search Console benchmark
Source: connected Google Search Console property `sc-domain:sehaher.com`; Web search type; finalized data. The available high-visibility window begins on 2026-08-19.

| Period | Clicks | Impressions | Interpretation |
|---|---:|---:|---|
| 2026-08-19 to 2026-08-31 | 26 | 718 | Best clearly observed visibility window in the available series |
| September 2026 | 6 | 238 | Sharp decline from the August window |
| October 2026 | 9 | 20 | Very low impressions despite a few clicks |
| November 2026 | 3 | 41 | Partial recovery from October, still far below August |
| 2026-12-01 to 2026-12-13 | 1 | 31 | Low visibility continues; period is incomplete |

August daily data show the site had 718 impressions and 26 clicks from August 19–31. The average position moved from 4.3 on August 19 to 28.3 on August 31; September 1 had 38 impressions, 3 clicks, and an average position of 51.2. These are property-level daily averages, not a single keyword's fixed rank.

### What the peak-period query/page rows reveal
- The August query/page export contains 136 rows. Several high-level query families were distributed across many old dynamic URLs such as `/articles/art-1787608290963`, `/articles/art-1787991110851`, and other `/articles/art-...` paths.
- The query family `حبوب الاجهاض الرياض` appeared across numerous different `/articles/art-...` URLs and even the homepage. This is a strong cannibalization / URL-ownership warning, not a reason to recreate those pages.
- `سايتوتك في السعوديه` and `سايتوتيك في السعودية` appeared on the same legacy dynamic URL `/articles/art-1787608290963`; spelling variants should remain one keyword family and one safe informational owner.
- The old dynamic URLs are not listed in the current sitemap. Some legacy URL inspections were previously reported as 404, but each URL must be checked individually before a redirect is selected.
- Queries with explicit buying or sourcing language are not targets for purchase funnels, stock claims, WhatsApp ordering, or city doorway pages. Preserve their presence only as diagnostic evidence of what people search for; answer with neutral safety and official-regulatory information.

### Code comparison available
The accessible comparison snapshot at commit `46a4c7e` (November 2026 reference, not the August peak itself) versus current `main` shows 132 commits ahead and a broad change set. Notable differences include:
- The homepage changed substantially: 111 additions and 104 deletions. The older version used a Gulf medicine-information title and a broader H1 mentioning Cytotec, spelling variants, and abortion-pill information; the current homepage title/H1 narrowed to Cytotec/Misoprostol information.
- Current main added pregnancy symptom, delayed-period, ectopic-pregnancy, medication-safety and pharmacy-information content.
- The current `_redirects` file added 88 lines relative to that November reference, and the current sitemap now lists 61 URLs rather than the 39 in that reference. Legacy city URLs are redirected and absent from the current sitemap.
- This comparison does not establish that any one code change caused the August-to-September Search Console decline. The November commit is a later code snapshot, and the available evidence does not yet identify the exact August production commit or deployment.

### Recovery implementation priorities
1. Preserve all current canonical URLs, assets, logos, existing contact details and WhatsApp destinations.
2. Re-establish the approved site identity **صحة المرأة الخليجية** on the homepage title, description, structured data, visible H1 and footer, while retaining SehaHer.com.
3. Assign one owner URL to each search intent; do not create spelling-variant or city-duplicate pages.
4. Investigate old `/articles/art-...` landing URLs from the August Search Console export. Map each to its actual old content and current relevant destination before implementing any 301.
5. Fix the homepage ectopic-pregnancy link so it points to the general ectopic-pregnancy warning-signs owner, not the medicine-specific misconception page.
6. Add a dedicated educational article for the search intent about herbs and pregnancy risks; do not publish recipes, doses, or instructions for inducing miscarriage.
7. Compare GSC query-page rows and page indexing after deployment. The August baseline is the recovery target, not a guarantee of future results.

### Evidence limitations
- Search Console query rows are actual impressions and clicks, not monthly search-volume estimates.
- The high-visibility period starts on August 19 in the available daily series; no inference is made about August 1–18.
- A crawler or code diff cannot prove the cause of ranking loss. Exact production deployment dates, server logs, historical URL status, index coverage, and query/page changes are still needed.
- No merge or production deployment is performed by this branch update.

### Landing-page evidence and legacy URL status checked on 2026-12-16

The August 19–31 page breakdown is especially useful for recovery planning:

| August landing URL | Clicks | Impressions | Current Search Console inspection | Interpretation / next action |
|---|---:|---:|---|---|
| /articles/art-1787608290963 | 12 | 40 | Page with redirect → /cytotec-saudi-arabia/ | Preserve the existing relevant country redirect; no new action |
| /articles/art-1787406335293 | 8 | 53 | Page with redirect → /saudi-arabia/abortion-medications | Destination is outside current sitemap; inspect destination before any change |
| /articles/art-1787162759904 | 5 | 21 | Not found (404) | Old query sample is mainly Saudi product wording; recover only after old content is identified |
| /articles/art-1787267412626 | 3 | 14 | Page with redirect → /cytotec-saudi-arabia/ | Existing relevant country redirect |
| /articles/art-1787167237782 | 2 | 39 | Not found (404) | Mixed UAE/Saudi product wording; inspect old source before redirect |
| /articles/art-1787639358807 | 2 | 21 | Crawled — currently not indexed | Do not create a duplicate replacement without reading old content |
| /articles/art-1787299480443 | 1 | 54 | Not found (404) | Queries included administration/method wording; do not redirect to instructional content; review old content and map only to neutral safety information if justified |
| /articles/art-1787339259946 | 1 | 61 | Not found (404) | City/product search wording; no city doorway replacement |
| /articles/art-1787438833866 | 0 | 79 | Not found (404) | Query included a Misoprostol safety question; likely candidate for neutral ingredient information, pending old-content verification |
| /articles/art-1787439126574 | 0 | 30 | Not found (404) | City query family; no new city page |

The two highest-click legacy pages account for 20 of the 26 clicks in the August 19–31 window (12 + 8). Several additional 404 URLs received impressions. This is a more concrete recovery lead than adding many new city pages.

**Redirect gate:** Do not add blanket redirects for /articles/art-*. First recover each page's original content/title and verify whether its intent maps to one current canonical URL. Only then add a one-to-one 301 where the destination is genuinely equivalent or a clearly relevant safe successor. Do not redirect transactional or self-use queries into purchase CTAs or dosing instructions.

### Current query ownership warning

During 2026-10-01 through 2026-12-13, Search Console associated broad queries such as ادويه الاجهاض, حبوب اجهاض, حبوب اسقاط, and حبوب الاجهاض with /mifepristone/. The page's title/H1 are currently ingredient-specific, but its broader sections and internal links may be contributing to query ambiguity. Keep /mifepristone/ focused on the active ingredient and its medicine literacy; keep the broad informational owner at /pregnancy-termination-medications/. Do not alter canonical or redirect until page/query and content review is complete.

### New editorial owner added in this branch

- /articles/herbs-and-pregnancy-risks/ owns the educational query family about herbs said to cause miscarriage and the risks of herbal products in pregnancy.
- It links to delayed-period, home-pregnancy-test, and ectopic-pregnancy warning pages.
- The article is evidence-based and deliberately excludes recipes, doses, preparation steps, and instructions for inducing miscarriage.
- /articles/gestational-sac-and-fetal-sex/ remains the owner for questions about fetal sex and ultrasound; symptom-based sex prediction is explicitly not presented as medically reliable.
- The new herbs article is added to /articles/ and sitemap.xml.

### Implemented on the recovery branch

- Homepage title, meta description, Open Graph site identity, structured-data names, visible H1, hero text, and footer now use the approved brand **صحة المرأة الخليجية** while retaining sehaher.com.
- The homepage's ectopic-pregnancy card now links to the general ectopic-pregnancy warning-signs page rather than the Cytotec-specific misconception page.
- The new herbal-risk article is added to the article library and sitemap.
- No existing URL was deleted or renamed. No canonical, robots rule, WhatsApp destination, phone number, DNS, or Cloudflare production setting was changed. Three existing legacy redirect destinations were refined based on their observed August query/page intent: the Saudi regulatory query now points to the Saudi country hub, the mixed UAE/Saudi query now points to the Gulf hub, and the Riyadh/Saudi query now points to the Saudi country hub. No new legacy URL patterns were added. The existing photographic/logo file was preserved; only the text-based social preview asset `assets/brand-social-card.svg` was updated to display the approved brand.
- Changes are committed only to branch seo/gulf-womens-health-master-map-2026-12-16; they are not merged or deployed to production.


## Keyword ownership addendum — pregnancy, period and herbal-risk searches

| Search-intent family | Synonyms / variants to retain | Single owner URL | Supporting URLs | Ownership rule |
|---|---|---|---|---|
| أعراض الحمل المبكرة | أعراض الحمل، أعراض الحمل المبكرة، علامات الحمل، أعراض الحمل قبل الدورة | /pregnancy/early-symptoms/ | /articles/early-pregnancy-symptoms-first-time/ | The detailed early-symptom page owns this query family; the /pregnancy/ page is a navigation hub only |
| أعراض الحمل لأول مرة | أعراض الحمل لأول مرة، أول علامات الحمل | /articles/early-pregnancy-symptoms-first-time/ | /pregnancy/early-symptoms/ | Keep the first-time framing distinct; avoid copying the full early-symptom article |
| تأخر الدورة وانقطاعها | تأخر الدورة، انقطاع الدورة، غياب الدورة، أسباب تأخر الدورة الشهرية | /articles/delayed-period-causes/ | /pregnancy/negative-test-period-late/, /pregnancy/concerned-about-pregnancy/stress-and-period/ | The causes page owns the broad query; the other pages own the negative-test and stress-specific questions |
| الحمل ببنت أو ولد | أعراض الحمل ببنت، أعراض الحمل بولد، معرفة نوع الجنين، كيس الحمل وجنس الجنين | /articles/gestational-sac-and-fetal-sex/ | /pregnancy/ | Address myths and explain limits of symptom-based predictions; do not present symptoms as a reliable way to identify fetal sex |
| الحمل خارج الرحم | أعراض الحمل خارج الرحم، علامات الحمل خارج الرحم، ألم جهة واحدة مع احتمال الحمل | /pregnancy/ectopic-pregnancy-warning-signs/ | /articles/ectopic-pregnancy-signs/, /cytotec-and-ectopic-pregnancy/ | General ectopic symptoms belong to the pregnancy warning page; the Cytotec-specific page only corrects the misconception that abortion medicines treat ectopic pregnancy |
| الأعشاب والإجهاض | أعشاب تسبب الإجهاض، هل الأعشاب تجهض الحمل، الأعشاب والحمل | /articles/herbs-and-pregnancy-risks/ | /pregnancy/ | Educational risk explanation only; no recipes, doses, preparation instructions, or self-induction guidance |

### Pregnancy hub separation implemented

The URL /pregnancy/ previously used the same broad early-pregnancy-symptom title and H1 as its dedicated child page. It is now a navigation hub titled “دليل الحمل والاختبارات” with links to each specific intent. The child page /pregnancy/early-symptoms/ remains the detailed owner for early-pregnancy symptoms. This preserves the existing /pregnancy/ URL and its canonical while reducing direct title/H1 overlap.

### Legacy redirect reconciliation

The current repository's _redirects file already contains explicit 301 rules for several old /articles/art-* URLs. The Search Console inspection timestamps for some 404 results (for example, 2026-10-16) predate the latest repository redirect state. Therefore those 404 verdicts must not be reported as proof that the current production redirect is broken. The current `_redirects` file already contains explicit rules for several sampled URLs: `art-1787162759904` and `art-1787639358807` to `/cytotec-saudi-arabia/`; `art-1787167237782` and `art-1787339259946` to `/cytotec-safety/`; `art-1787438833866` to `/misoprostol-medical-information/`; and `art-1787406335293` to `/cytotec-prescription-status/`. The GSC inspection for the latter was last crawled 2026-10-07 and reported an older canonical destination, so verify the live redirect and canonical after deployment. There are no current rules in the inspected file for `art-1787299480443` and `art-1787439126574`. After deployment, re-inspect each exact URL and verify the live response and Google-selected canonical. Review destination relevance before changing any existing rule.



### Reconciliation note — legacy redirects

Search Console's URL Inspection is a snapshot from the last Google crawl, not a live HTTP test. The repository's current `_redirects` file contains later 301 mappings for several URLs that Google had reported as 404 in October/November. Do not make another redirect based only on those stale 404 labels. First verify the deployed Cloudflare response, then request/await Google recrawl. The remaining unmatched legacy URLs need original-content recovery before a redirect decision.


### Landing-page comparison: peak window vs recent window

| Window | Leading landing page | Clicks | Impressions | Observation |
|---|---|---:|---:|---|
| 2026-08-19 to 2026-08-31 | /articles/art-1787608290963 | 12 | 40 | Legacy dynamic article URL, now redirected to Saudi country hub |
| 2026-08-19 to 2026-08-31 | /articles/art-1787406335293 | 8 | 53 | Legacy dynamic article URL, now redirected by repository rule |
| 2026-08-19 to 2026-08-31 | /articles/art-1787162759904 | 5 | 21 | Legacy dynamic article URL, now has a repository 301 rule to Saudi hub |
| 2026-10-01 to 2026-12-13 | / | 10 | 23 | Homepage became the leading landing page by clicks in this recent window |
| 2026-10-01 to 2026-12-13 | /mifepristone/ | 3 | 64 | Ingredient page receives broad medicine-related queries; protect its ingredient-specific scope |
| 2026-10-01 to 2026-12-13 | /saudi-arabia | 1 | 9 | Legacy/non-sitemap path still receives a small number of impressions |

The recent window's top pages do not show the same old dynamic article URLs among the leading landing pages. This is consistent with a change in the set of ranking URLs, but does not by itself prove that redirects caused the change or that every old URL has been recrawled.

### Recovery interpretation

The peak period's clicks were concentrated on a small number of legacy article URLs, while recent clicks are concentrated on the homepage and the Mifepristone page. The most important recovery tasks are therefore:
1. Verify that every existing legacy 301 is live in Cloudflare Production and points to a semantically appropriate owner.
2. Reinspect the legacy URLs in Search Console after Google has recrawled the deployed redirect rules.
3. Keep the Saudi country page as the local informational owner; do not recreate city-level purchase pages.
4. Keep the Mifepristone page about Mifepristone and prevent it from becoming the broad owner for every abortion-medication query.
5. Track the homepage, pregnancy hub, early-symptom page, ectopic warning page, and new herbs article separately in GSC after release.


### Redirect target refinements made in this branch

Three existing legacy redirect destinations were adjusted after comparing the August query/page rows with the actual current owner-page scope:

| Legacy path | Prior destination | Branch destination | Why |
|---|---|---|---|
| /articles/art-1787406335293 | /cytotec-prescription-status/ | /cytotec-saudi-arabia/ | Its August queries included “شروط الإجهاض في السعودية” and “هل الإجهاض مسموح في السعودية”; the country hub is the better owner for local Saudi regulatory context than a generic prescription-status explainer |
| /articles/art-1787167237782 | /cytotec-safety/ | /gulf-medication-information/ | Its August query rows referenced both UAE and Saudi Arabia, so a Gulf information index is a better geographic match |
| /articles/art-1787339259946 | /cytotec-safety/ | /cytotec-saudi-arabia/ | Its query rows were Riyadh/Saudi-specific, so the Saudi country hub is the relevant neutral information destination |

These are changes to existing explicit redirects only. No wildcard or blanket redirect was introduced. Verify the final HTTP 301 and Google-selected canonical after Cloudflare Production deployment; the last Search Console inspections for some legacy URLs predate the current branch changes.


## Pillar page update — 2026-12-16

The primary broad informational owner for the query family **أدوية إجهاض الحمل / حبوب إجهاض الحمل / أدوية إنهاء الحمل** is now the expanded page:

- Canonical owner: `/pregnancy-termination-medications/`
- Page role: comprehensive Arabic medical-information and FAQ pillar, covering medicine-name literacy, unplanned-pregnancy questions, side-effect awareness, ectopic-pregnancy emergency signs, herbal misinformation, privacy, and country-level regulatory verification.
- Supporting pages: `/cytotec/`, `/misoprostol/`, `/mifepristone/`, `/cytotec-vs-misoprostol/`, the pregnancy-testing and ectopic-warning pages, and the herbal-risk article.
- The article-library card now links to the pillar using the query-facing title **أدوية إجهاض الحمل: الدليل الشامل**.
- The page does not target medicine purchasing, stock, delivery, or instructions for self-use. It contains no dosage schedule or administration steps.
- Keep `/medication-abortion-information/` under overlap review. Do not redirect or canonicalize it until Search Console query-page data, backlinks, and actual content differences are compared. Do not split the broad query family into competing URLs.
