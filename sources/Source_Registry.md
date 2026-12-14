# Source Registry

Central registry of all source materials for the case study, with quality tier classification.

> **Note**: This file is auto-maintained by `/add-sources`. You do not need to edit it manually.
>
> If you previously used `Source_Links.md`, that file is kept for reference. This registry replaces it.

---

## Source Summary

| Tier | Count | Description |
|------|-------|-------------|
| T1 — Primary | 35 | Full-text source in `sources/` folder |
| T2 — Partial | 2 | Partial text, search-derived, or paywalled |
| T3 — Referenced | 0 | Cited but not in repo; unverified |
| **Total** | **37** | |

### Tier Definitions

- **Tier 1 (T1)**: Full-text primary source physically present in the `sources/` folder. Can be read and quoted directly. Examples: full transcript, downloaded PDF, complete article text.
- **Tier 2 (T2)**: Partial text available — extracted quotes, search snippets, or paywalled content where only key passages were captured. Source exists but cannot be fully verified.
- **Tier 3 (T3)**: Referenced only — cited in the case but the full source is not in the repository. May be from AI general knowledge, web search results, or sources that could not be downloaded. Requires verification before publication.

### Independence Classification

Tier measures **access** (do we have the full text?). Independence measures **interest** (who made this, and what do they gain?). A full-text transcript of a vendor-sponsored podcast is T1 *and* compromised — both facts must be recorded.

- **INDEPENDENT** — No commercial, employment, or personal interest in how the subject is portrayed. Example: a staff reporter at a general-interest outlet.
- **INTERESTED** — Producer has a stake: a consultancy summarizing its own report, a vendor whose product appears, a law firm selling related counsel, a podcast episode with a sponsor in the same industry, an interviewer with a long professional relationship to the subject.
- **COMPANY** — Produced or controlled by the case subject: press releases, filings, blog posts, official bios, company-supplied roadmaps.
- **UNKNOWN** — Could not establish. Treat as INTERESTED until resolved.

Record the *specific* interest, not just the label: "INTERESTED — episode sponsored by Outshift by Cisco (AI vendor)" or "INTERESTED — McKinsey partner summarizing McKinsey's own report; 18-year colleague of the protagonist."

Note: a company-produced source can be excellent evidence *of what the company says*. The classification is not a quality judgment — it is a caution about which claims the source can settle on its own.

### Processing Status

Record how the text reached its current form. This governs whether it can support verbatim quotation:

- **VERBATIM** — Official transcript, published article text, or filing. Quotable directly.
- **EDITED** — The source states it was edited (e.g., "edited for clarity and length"). **Cannot support verbatim quotation** — use indirect speech, or quote with an explicit note that the source is an edited transcript.
- **ASR** — Machine speech-to-text with no human correction and no audio available for adjudication. Expect corrupted names and terms. Quote only with the bracket convention, and never claim verbatim accuracy.
- **EXTRACTED** — Text pulled from a PDF (layout artifacts possible, content faithful). Quotable with care.

A source that is EDITED or ASR may still be T1 for access purposes, but the case must not assert that its quotations are verbatim.

---

## Primary Interviews & Transcripts

| # | Source | Tier | Date | Speakers | Independence | Local File | Key Content |
|---|--------|------|------|----------|--------------|------------|-------------|
| 1 | Pioneers of AI (Masters of Scale) podcast, "John Deere's AI vision for future farms" | T1 | 2026-05-06 | Jahmy Hindman (SVP & CTO); host Rana el Kaliouby | INTERESTED (mild) — media podcast; host has known Hindman since CES; no sponsor read visible in text, audio not checked. **ASR**: page says transcript is auto-generated and not fully corrected | `transcripts/hindman-pioneers-of-ai-2026-05-06-capture-2026-12-13.md` | Protagonist's own account of See & Spray (36 cameras, 9 GPUs, "triple win"), autonomy, data/Operations Center, gen AI use by farmers, right to repair (Operations Center Pro Service), future farm vision. Confirms title "SVP & CTO since 2020" (page bio, May 2026) |
| 34 | Farm Journal (YouTube), "The Future of Ag Tech: One-On-One With John Deere CTO Jahmy Hindman" — full CES 2023 interview, 20:17 | T1 | 2023-01-13 | Jahmy Hindman (CTO); interviewer Tyne Morgan | INTERESTED (mild) — ag trade-media interview recorded at Deere's CES presence; COMPANY voice. **ASR**: YouTube auto-captions only (no punctuation; errors such as "Jamie heinemann", "sea and spray") | `transcripts/farm-journal-hindman-ces-2023-01-13-capture-2026-12-13.md` | Third source in the protagonist's voice. See & Spray is "step one"/"a down payment"; goal of a fully autonomous corn/soy production system by 2030 "if a grower chooses"; data flywheel from fielded machines; biggest adoption hurdle is user experience ("walk up easy"); rollout with a handful of customers to learn ROI farm by farm; mixed-fleet compatibility being worked on; electric tractors only ~100 hp and under. Check audio before quoting |

---

## Financial Sources

| # | Source | Tier | Date | Type | Independence | Local File | Key Data |
|---|--------|------|------|------|--------------|------------|----------|
| 12 | "Getting Started with See & Spray™ Technology" (product page; link from Emma) | T1 | accessed 2026-12-13 | Product web page | COMPANY | `reports/deere-see-spray-getting-started-capture-2026-12-13.md` | Pricing: Unlimited license $28,000; Application Savings Guarantee $5/acre not sprayed; Variable Rate license $10,000; >50% herbicide reduction claim from internal strip trials (AR, NE, TX); See & Scout data feature from 2027. VERBATIM |
| 2 | Deere FY2026 Q4 / full-year earnings release | T1 | 2026-11-25 | Press release | COMPANY | `financial/deere-fy26-q4-earnings-release.pdf` (full release with financial tables, saved by Emma from deere.com; text at `.txt`, EXTRACTED) and `financial/deere-fy26-q4-earnings-release-capture-2026-12-13.md` (Claude's web capture, VERBATIM) | FY26 net income $4.860B (FY25 $5.027B); net sales & revenues $47.704B (+4%); FY27 net income outlook $4.50–5.25B; CEO John May: "digital engagement and technology utilization continue to expand"; risk factors on precision tech, AI, data-use laws, right to repair |
| 3 | Deere Form 10-K, fiscal year ended November 2, 2025 | T1 | FY2025 (filed Dec 2025) | SEC filing | COMPANY | `financial/deere-10k-fy2025.txt` (text provided by Emma, printed from https://www.sec.gov/Archives/edgar/data/315189/000110465925122321/de-20251102x10k.htm; EXTRACTED) | Business description incl. precision technology and connected machines; See & Spray named; R&D expense $2,311M (FY2025), $2,290M (FY2024), $2,177M (FY2023); risk factors on precision-tech adoption, SaaS subscriptions, right-to-repair regulation. FY2026 10-K not yet in hand |
| 4 | Deere Q4 2026 earnings call transcript (The Motley Fool, 42 pp.) | T1 | 2026-11-25 | Earnings call | COMPANY (speakers) via INTERESTED third party — transcript produced for The Motley Fool, which states "there may be errors, omissions, or inaccuracies." Its "Takeaways"/"Summary" sections are Motley Fool's own text, not Deere's — do not cite them as Deere statements | `transcripts/deere-q4-2026-earnings-call-transcript-motley-fool.pdf` (saved by Emma; text at `.txt`, EXTRACTED; ad/nav clutter in the text). Checked against Deere's official transcript: `transcripts/deere-q4-2026-earnings-call-transcript-official.pdf` (OCR text in `.txt`). | Speakers: John May (CEO), Brent Norwood (CFO), Chris Seibert (IR), Dan Pulley. Seibert: engaged acres >530M, highly engaged >200M, monthly digital users >500K (+~25%), connected machines >1.2M; See & Spray ~12M acres globally in 2026 (incl. Australia, Brazil) with >50% avg herbicide savings; U.S./Canada See & Spray acres up ~30% on the 2025 basis; ~1/3 of sprayer Early Order Program orders include See & Spray; factory See & Spray now orderable in Brazil. PPA full-year sales down ~9%. Processing: third-party transcript, not official — quote with care |
| 5 | Deere Business Impact Report 2025 (32 pp.) | T1 | Jan 2026 | Impact report | COMPANY | `reports/deere-business-impact-report-2025.pdf` (provided by Emma; text at `.txt`, EXTRACTED) | Nearly 500M engaged acres, 147M highly engaged, 409K monthly digital users; 2030 targets 600M / 300M / 1M; See & Spray up to 50% chemical savings, 5M+ acres in 2025; See & Spray Select variable rate ~77% avg input reduction (fallow, tank-sensor data); Saskatchewan example $130K potential savings (illustrative). All company claims |
| 13 | Deere 4Q 2026 earnings call slides (20 pp.) | T1 | 2026-11-25 | Investor presentation | COMPANY | `financial/deere-4q26-earnings-call-slides.pdf` (provided by Emma; text at `.txt`, EXTRACTED — charts lose their layout) | FY26 vs FY25 totals; Production & Precision Ag segment results; FY27 outlook: U.S./Canada large ag up 5–15%, PPA net sales up 5–15% with 12.5–14.5% operating margin (FY26 11.3%) |

---

## News Coverage

| # | Source | Tier | Date | Publication | Author | Independence | Key Content |
|---|--------|------|------|-------------|--------|--------------|-------------|
| 6 | "John Deere Customers Use See & Spray Technology Across Five Million Acres in 2025" (Deere release reprinted) | T1 | 2025-11-06 | CropLife | Deere & Co. | COMPANY — Deere's own release; original deere.com URL now redirects | 5M+ acres in 2025; ~50% avg non-residual herbicide reduction; ~31M gallons mix saved; Application Savings Guarantee ($1 fallow / $5 in-crop per acre); company-sponsored yield trials (+2 bu/A soybeans). VERBATIM. `news/deere-see-spray-5-million-acres-2025-capture-2026-12-13.md` |
| 7 | "John Deere See & Spray Hits 10 Million Acres, 74% Savings" (Australia) | T1 | 2026-09-04 | Rural News Group (NZ) | Rural News Group | INTERESTED — reads as Deere-supplied copy (ends with deere.co.nz) | Australia, See & Spray Select (fallow, green-on-brown): 10M acres, 74% avg herbicide savings; Gen 2 green-on-green on MY27 sprayers. VERBATIM. `news/see-spray-australia-10-million-acres-capture-2026-12-13.md` |
| 8 | FTC press release: "FTC, States Secure Settlement with Deere & Company, Advancing Farmers' Right to Repair" | T1 | 2026-07-08 | U.S. FTC | FTC Office of Public Affairs | INTERESTED — government plaintiff describing its own settlement | 10-year order: Deere must give farmers/independent shops dealer-equivalent repair tools incl. software; FTC + 5 states; lawsuit filed Jan 2025. VERBATIM. `news/ftc-deere-right-to-repair-settlement-2026-07-08-capture-2026-12-13.md` |
| 9 | "FTC Settlement Secures Right to Repair for Farmers" (roundup) | T1 | 2026-07-13 | Farm Policy News, Univ. of Illinois | Audrey Jackson | INDEPENDENT — university news service; quotes NYT, AP, AgWeb (second-hand) | AP: second settlement of 2026 after $99M class action (April); $1M to states; Deere VP Denver Caldwell's response; National Farmers Union reaction. VERBATIM. `news/farmpolicynews-ftc-settlement-roundup-2026-07-13-capture-2026-12-13.md` |
| 35 | John Deere news release, "See & Spray 59 Percent Herbicide Savings" | T1 | 2024-09-18 | deere.com (press release) | Deere & Company | COMPANY | >1M acres in 2024; ~8M gallons of herbicide mix saved (Deere's calculation at 15 gal/ac); 59% average savings across corn, soy, cotton; farmer quotes (Bill Came, Salina KS: herbicide costs down two-thirds; Chad Buendorf, New Richland MN). **Cites the Iowa State study (#36) correctly** (76%, $15.7/ac). `news/deere-see-spray-59-percent-herbicide-savings-2024-09-18.pdf` (+ `.txt`; saved by Emma, printed from https://www.deere.com/en-us/john-deere-news/see-spray-59-percent-herbicide-savings) |

---

## Industry & Analyst Reports

| # | Source | Tier | Date | Publisher | Independence | Local File | Key Data |
|---|--------|------|------|-----------|--------------|------------|----------|
| 10 | Global Farmer Insights 2026 (web summary) | T2 | 2026-09-08 | McKinsey & Company | INTERESTED — consultancy summarizing its own survey; sells ag advisory services | `reports/mckinsey-global-farmer-insights-2026-capture-2026-12-13.md` | 5,500 farmers surveyed Apr–Jul 2026: farmers cutting spend, demand clear near-term ROI; 17% use gen AI (4% pay); agronomists trusted by 56%; only 6% trust gen AI tools. Exhibits and 40-page PDF not captured |
| 11 | USDA ERS, *Precision Agriculture in the Digital Era: Recent Adoption on U.S. Farms* (EIB-248), McFadden, Njuki & Griffin (52 pp.) | T1 | Feb 2023 | USDA Economic Research Service | INDEPENDENT — federal statistical agency; peer-reviewed | `reports/usda-ers-eib-248-precision-agriculture.pdf` (saved by Emma; text at `.txt`, EXTRACTED) | ARMS survey data (crop years 2013–2019, history to 1996): auto-steer/guidance on 5.3% of corn acres in 2001 → 58% in 2016; GPS used on 40% of U.S. farm and ranchland in 2019; at least half of large row-crop farms use yield maps, soil maps, VRT or guidance vs. under 25% of the smallest farms (except cotton). Independent counterweight to Deere's figures, but data predate See & Spray (2021) |
| 14 | University of Arkansas: "Precision agriculture research measures effectiveness of See & Spray technology" (3-year soybean field trial, 2022–2024) | T1 | 2025-03-10 | U. of Arkansas System Division of Agriculture (Ark. Agricultural Experiment Station) | **INTERESTED** — university research, but the peer-reviewed papers (#15, #16) state funding came from Blue River Technology (Deere) and the United Soybean Board, on a Blue River test machine. Corrected 2026-12-13 from INDEPENDENT | `reports/uark-see-spray-three-year-trial-2025-03-10-capture-2026-12-13.md` | 43–59% less herbicide than broadcast; **but** low sensitivity setting raised Palmer amaranth by 280%/yr (resistance risk, up to $60M/yr cost to Arkansas growers if misused); high sensitivity "best in most scenarios"; $30.49/acre season savings, breakeven 819 acres ($25K upgrade) or 2,460 acres ($75K). Researcher: Jason Norsworthy. VERBATIM |
| 15 | Avent TH, Norsworthy JK, Butts TR, Drescher Gerson L, Nalley LL, Vazquez AR (2026), "Weed population impacts using targeted herbicide applications with a precision sprayer in soybean over a three-year period," *Weed Technology* 40(e9):1–10, doi:10.1017/wet.2025.10056 | T1 | 2026 (accepted Oct 15, 2025) | Weed Science Society of America / Cambridge UP (peer-reviewed) | INTERESTED — funding statement: "Blue River Technology (Deere & Company) and the United Soybean Board"; authors declare no competing interests | `reports/avent-2026-weed-technology-see-spray-three-year.pdf` (+ `.txt`, EXTRACTED; supplied by Emma) | Peer-reviewed version of #14. Seedbank flat over 3 yrs at highest sensitivity and broadcast; at lowest sensitivity weed density rose 867 → 2,870 → 11,300 plants/ha. Area sprayed cut 20–90%; savings US$43.22–129.19/ha vs $227.22/ha broadcast post cost. Authors: lowest sensitivity caused "unacceptable increases" to the seedbank |
| 16 | Avent TH, Norsworthy JK, Patzoldt WL, Schwartz-Lazaro LM, Houston MM, Butts TR, Vazquez AR (2024), "Comparing herbicide application methods with See & Spray™ technology in soybean," *Weed Technology* 38(e74):1–10, doi:10.1017/wet.2024.70 | T1 | 2024 | Weed Science Society of America / Cambridge UP (peer-reviewed) | INTERESTED (strongly) — funded by Blue River Technology and Deere & Company, which also supplied the test machine; three co-authors (WLP, MMH, LMS-L) are Blue River employees | `reports/avent-2024-weed-technology-see-spray-application-methods.pdf` (+ `.txt`, EXTRACTED; supplied by Emma) | 2-yr trials in Arkansas and Mississippi: targeted sprays saved 28.4–62.4% of postemergence herbicide with ≤1% loss in efficacy (≥93% control); slightly less crop injury, no yield increase |
| 17 | DeLay ND, Thompson NM, Mintert JR (2021), "Precision agriculture technology adoption and technical efficiency," *Journal of Agricultural Economics*, doi:10.1111/1477-9552.12440 | T1 | 2021 | Purdue University / Wiley, Agricultural Economics Society (peer-reviewed, open access) | **INDEPENDENT** — funded by Purdue Center for Commercial Agriculture and USDA NIFA; not Deere-specific | `reports/delay-2021-jae-precision-ag-adoption-technical-efficiency.pdf` (+ `.txt`, EXTRACTED; supplied by Emma) | 2016 USDA ARMS data: farms with advanced precision-ag bundles are significantly more technically efficient than non-adopters; gains are cumulative across complementary tools; implications for farm consolidation |
| 18 | Ramaswamy K, Youngdahl WE (2023), "The strategic transformation of John Deere: Precision Agriculture, AI, and the Internet of Things," case A08-23-0017 (11 pp.) | T1 | 2023 | Thunderbird School of Global Management (Arizona State University) | **INDEPENDENT** — academic teaching case. ⚠ It is a published case on nearly the same topic: use for background and facts only, cite it if used, and do not borrow its structure, framing or wording | `reports/thunderbird-2023-strategic-transformation-john-deere-case.pdf` (+ `.txt`, EXTRACTED; supplied by Emma via library) | Leap Ambitions (2022), CES 2023 keynote, competition in precision ag, data privacy/ownership concerns, critic quote ("Facebook of farming") |
| 19 | Fox Business (FBN) interview with Jahmy Hindman at CES, Liz Claman | T1 | 2022-01-06 | Political Transcript Wire (VIQ Solutions / CQ Roll Call), via ProQuest | INTERESTED (mild) — media segment at a Deere product launch | `transcripts/fox-business-hindman-interview-2022-01-06.pdf` (+ `.txt`; supplied by Emma) | Second source in the protagonist's own voice: 8R autonomous tractor launch; six stereo cameras, GPUs, 360° perception. Professional transcript (VERBATIM wire service, not ASR) |
| 20 | Zacks Equity Research, "Deere Q4 Earnings Miss Estimates on Large Agriculture Weakness" | T1 | 2026-11-25 | Newstex Finance & Accounting Blogs (via ProQuest) | INDEPENDENT (analyst) — borderline: no stake in Deere's portrayal, but the content restates Deere's figures | `financial/zacks-deere-q4-fy26-earnings-2026-11-25.pdf` (+ `.txt`; supplied by Emma) | Q4 EPS $3.89 vs consensus $4.07 (miss); PPA segment weakness; Q4 R&D down 3.7% to $656M. Independent framing of results, not independent data |
| 23 | Bob Tita & Micah Maidenberg, "John Deere, Meet Elon Musk: SpaceX Satellites to Link Farm Giant's Equipment" (Exclusive) | T1 | 2024-01-15 | The Wall Street Journal | Bob Tita, Micah Maidenberg | **INDEPENDENT** — WSJ staff reporters | Hindman quoted on the Starlink deal ("ubiquitous connectivity"; tested satellites ~8 months); Deere sells ~60% of U.S./Canada high-horsepower tractors; **goal: 10% of annual revenue from software fees by end of decade**; ~30% of U.S. farmed acres lack sufficient connectivity (per Deere). `news/wsj-2024-01-15-deere-starlink-satellites.pdf` (+ `.txt`) |
| 24 | Bob Tita, "Meet Deere's JD, an AI Assistant Aimed at Helping Farmers—and Its Sales" | T1 | 2026-09-09 | The Wall Street Journal | Bob Tita | **INDEPENDENT** — WSJ staff reporter | **Deere "last year left the time to reach 10% [software revenue] open-ended"**; JD free, requires Operations Center; data-sharing pledge vs. repair distrust ($99M settlement); 1.2M connected machines, goal 1.5M; **farmer voices**: Kokemiller (6,500 acres) saves ~$75K/yr on herbicide after software fee; Berg (1,800 acres) bought a Deere sprayer but put off smart tech until his farm business improves, uses Ag Leader for data; Garrett: seed rate 34K→29K/acre, ~40% less fertilizer. Deere execs quoted: Than Hartsock, Kevin Seidl. `news/wsj-2026-09-09-deere-jd-ai-assistant.pdf` (+ `.txt`) |
| 25 | Nicholas G. Miller, "Deere Boosts Outlook, Sees Construction, Small Agriculture Demand Recovering" (file title: "Deere Profit Falls, Company Raises Guidance…") | T1 | 2026-02-19 | The Wall Street Journal | Nicholas G. Miller | **INDEPENDENT** | Q1 FY26 net income $656M ($2.42/sh) vs $869M; revenue +13% to $9.61B; FY26 guidance raised to $4.5–5B; tariffs weighing on margins. `news/wsj-2026-02-19-deere-q1-boosts-outlook.pdf` (+ `.txt`) |
| 26 | Kelly Cloonan, "Deere Quarterly Profit Falls as Large Agricultural Equipment Sales Decline" | T1 | 2026-11-25 | The Wall Street Journal | Kelly Cloonan | **INDEPENDENT** | Q4 FY26: $1.05B, $3.89/sh vs FactSet consensus $4.03 (note: Zacks #20 cites a $4.07 consensus — different consensus providers); net sales $10.51B vs $10.38B est. `news/wsj-2026-11-25-deere-q4-profit-falls.pdf` (+ `.txt`) |
| 27 | Bob Tita, "Deere Shares Tick Up as Company Predicts Farm-Equipment Rebound" (live coverage card) | T1 | 2026-11-25 | The Wall Street Journal (Markets live coverage) | Bob Tita | **INDEPENDENT** | Large ag sales forecast +5–15% in 2027, led by U.S./Canada; CFO Brent Norwood quote on order books; FY27 profit forecast missed analyst expectations; input costs squeezing farmer margins. `news/wsj-2026-11-25-deere-shares-predicts-rebound-live.pdf` (+ `.txt`) |
| 28 | Garrett Hawkins (President, Missouri Farm Bureau), letter: "Rural Americans Deserve a Seat at the Table" | T1 | 2026-11-19 | The Wall Street Journal (Opinion — Letters) | Garrett Hawkins | INTERESTED — farm advocacy group | **Low relevance**: about data centers, not Deere or precision ag. Only usable as context on rural attitudes to big tech. Not counted in the independence ratio. `news/wsj-2026-11-19-letter-rural-americans-farm-bureau.pdf` (+ `.txt`) |
| 30 | Kevin Draper, "John Deere, a U.S. Icon, Is Undermined by Tariffs and Struggling Farmers" | T1 | 2025-09-04 | The New York Times | Kevin Draper | **INDEPENDENT** — NYT staff reporter | Tariffs to cost Deere ~$600M; quarterly net income down 29%; new-tractor list prices up ≥60% in 8 years (citing U. of Illinois Extension); farmers shifting to used equipment (dealer Josh Enlow quote); Deere says 25% of components are foreign. Context for the farm-downturn pressure on tech spending. `news/nyt-2025-09-04-deere-tariffs-struggling-farmers.pdf` (+ `.txt`) |
| 31 | Catrin Einhorn, "Satellites and Drones Are Unlocking Benefits 'Hidden in Plain Sight' in Michigan" (50 States, 50 Fixes) | T1 | 2025-09-22 | The New York Times (Climate) | Catrin Einhorn | **INDEPENDENT** | Precision conservation: Michigan State's Bruno Basso; drones apply fertilizer only where data show benefit; take chronically low-yield zones out of production rather than adding fertilizer. Not Deere-specific; independent view of precision ag's environmental case. `news/nyt-2025-09-22-michigan-precision-conservation.pdf` (+ `.txt`) |
| 32 | Peter S. Goodman & Hari Kumar, "The World Has a Fertilizer Crisis. These Farmers Have a Solution." | T1 | 2026-12-02 (updated Dec 7) | The New York Times | Peter S. Goodman, Hari Kumar | **INDEPENDENT** | India (Andhra Pradesh) natural-farming program cutting reliance on chemical fertilizer amid an Iran-war fertilizer shortage. **Low relevance to Deere**; useful only as a contrasting low-tech path to reducing chemical use. `news/nyt-2026-12-02-fertilizer-crisis-india-natural-farming.pdf` (+ `.txt`) |
| 33 | Eli Tan, "Could A.I. Help Struggling American Farmers?" | T1 | 2026-12-08 | The New York Times | Eli Tan | **INDEPENDENT** | Debt-fueled farm crisis; farmers trying AI agents; **Deere acquired Orchard AI (maker of the Canary agent) in Nov 2026**; Canary ~$100/acre/yr; AI tools used mostly on large farms that can spread cost (Bushel data); ex-Deere founder Tyler Niday building a competing tractor at half the price. Competition and adoption context. `news/nyt-2026-12-08-could-ai-help-struggling-farmers.pdf` (+ `.txt`) |
| 21 | News Bites, "Revolutionary Crop Protection: John Deere's See and Spray Technology Sets New Standards" | T1 | 2025-11-09 | News Bites - Automotive (Melbourne), via ProQuest | COMPANY in substance — rewrite of Deere's Nov 2025 release (#6). ⚠ **Contains an error**: calls the seven-state yield trials "independent studies," but Deere's own release (#6) says they were "sponsored by John Deere." Do not cite for the yield claim | `news/newsbites-see-spray-5m-acres-2025-11-09.pdf` (+ `.txt`; supplied by Emma) | Same facts as #6 |
| 22 | Gustafson M, "A Look into John Deere FarmSight," *Agri Marketing*, July/Aug 2014, p. 40 (cover story) | T2 | 2014 | Agri Marketing (via ProQuest) | COMPANY — author is from Deere's Landing Communications | `news/agri-marketing-2014-farmsight-deere-authored.pdf` (scanned image, no extractable text; quote only after reading the page image) | History: FarmSight strategy launched 2011; JDLink, MyJohnDeere, dealer data services; Intelligent Solutions Group |
| 29 | "AWS IoT-Driven Precision Agriculture" (WSJ "Paid Program: Powering Business") | T1 | undated | WSJ Custom Content (partners.wsj.com) — sponsored by AWS | INTERESTED — paid advertising by a cloud vendor; not WSJ journalism | `reports/wsj-paid-program-aws-iot-precision-agriculture.pdf` (+ `.txt`) | **Low relevance**: generic precision-ag/IoT marketing; does not mention Deere. Do not cite as WSJ reporting. Not counted in the independence ratio |
| 36 | Houser, Darr & Huffman, "Precision Spraying Technology," Integrated Crop Management News | T1 | 2024-08-22 | Iowa State University Extension and Outreach | **INDEPENDENT** — university extension; no funding or sponsor statement in the article (how the machine was obtained is not stated) | `reports/iowa-state-icm-precision-spraying-technology-2024-08-22.pdf` (+ `.txt`; saved by Emma from https://crops.extension.iastate.edu/cropnews/2024/08/precision-spraying-technology) | **First non-Deere-funded See & Spray outcome data.** Field-scale demo of See & Spray Ultimate on 5 conventional-till soybean fields (415 ac, Boone & Story counties, 2024): savings 90.6/87.6/87.2/71.2/43.9% by field, average 76%; ~$6,500 ($15.7/ac) and 4,700 gal tank mix saved. Savings driven by initial weed pressure. Names rivals One Smart Spray (BASF–Bosch) and Greeneye. Caveat: one season, one crop, a demonstration rather than a replicated trial |
| 37 | Pinto & Larson, "Smart Spray Annual ROI Calculator: A Tool for Montana Producers" | T1 | 2025-06 | Montana State University, Northern Agricultural Research Center (Extension) | INDEPENDENT — university extension; vendor-neutral | `reports/montana-state-smart-spray-roi-calculator-2025-06.pdf` (+ `.txt`) | Vendor-neutral explainer of smart (targeted) spraying plus an ROI calculator: inputs are acreage, chemical costs, application rates and weed coverage; outputs are annual savings (chemical, labor, subscription costs), ROI on system cost, payback years. Notes many smart sprayers need slower speeds. Page: https://agresearch.montana.edu/narc/Programs_and_projects/narc-precisionag/smart-spray.html. **A tool, not measured results**: use for the ROI framing, not for savings figures |

---

## Other Sources

| # | Source | Tier | Date | Type | Independence | URL/File | Key Content |
|---|--------|------|------|------|--------------|----------|-------------|

---

## Source Credibility Notes

| Source Type | Typical Credibility | Typical Tier | Notes |
|-------------|-------------------|--------------|-------|
| SEC Filings | Highest | T1 | Legally required accuracy |
| Direct Interviews | High | T1 | First-hand accounts, verify transcript accuracy |
| Earnings Calls | High | T1-T2 | Official statements; T1 if full transcript available |
| Major Publications | Medium-High | T1-T2 | T1 if full text downloaded; T2 if paywalled |
| Company Blog/PR | Medium | T1-T2 | Self-reported; useful for quotes and dates |
| Industry Reports | Medium-High | T1-T2 | T1 if full report; T2 if excerpts only |
| Social Media | Low | T3 | Verify independently before citing |
| AI-generated claims | Unverified | T3 | Must be sourced before publication |
| Sponsored podcasts/webinars | Medium | T1-T2 | Check for a sponsor read; classify INTERESTED and name the sponsor |
| Consultancy interviews/reports | Medium-High | T1-T2 | INTERESTED when the firm summarizes its own research or sells related services |
| Vendor technical content | Medium | T2-T3 | INTERESTED by construction; useful for product facts, not for market claims |

---

## Capture Verification (2026-12-13)

Every T1/T2 capture was checked against the live page after saving: each saved text line (over 20 characters) was hashed and matched against the page's own text in the browser. All lines matched except lines deliberately edited and labeled in the file header (excerpt markers, condensed link lists). Only difference found: non-breaking spaces on the FTC page (whitespace, not wording). The Pioneers of AI transcript matched the page character-for-character (SHA-256 of the full 33,485-character transcript).

Files Emma supplied on 2026-12-13 (#2 PDF, #3, #4, #5, #11, #13) were saved as provided; PDF text extracted with `pdftotext -layout`. Spot-checked: the slides' FY26 totals match the earnings release.

NYT PDFs #31–#33 were re-saved with images downsampled (originals 31–80 MB were too large to copy); extracted text was compared and is identical to the originals.

*Updated by `/add-sources`. Last updated: 2026-12-13 (Session 1, third pass).*

#34 transcript: SHA-256 of the transcript body computed in the browser matched the saved file exactly (24,310 characters). #35–#37 are PDFs Emma printed from the web on 2026-12-13; text extracted with `pdftotext -layout`.
