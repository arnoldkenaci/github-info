# Search strategy (self-updated each run)

Yield = new relevant stories ÷ times used. Drop at 0 after 2 uses.
Run 40 shortlist (best yield first; only if the user does not pause search rounds, rule 73): ZF.ro 'Afaceri de la zero' founder profiles (new in run 39; bank-sponsored like StartupCafe, so self-reported and relevance 3 at most unless the firm sells textiles or services to hosts or guesthouses; one search, worded with 'lenjerie', 'spălătorie', 'pensiuni', 'Airbnb'), biznis.rs textile-maker interviews with CompanyWall tables (run 39: S-238 from a run-32 lead; read with the html.unescape extractor, articleBody is not present). Run 39: both Dnevnik domain searches (the old pages no longer carry related-article links, so the harvest of rule 72(a) is impossible), Glas Istre/Zadarski/Novi list, Croatian and Albanian host-supply success, Istrian laundry, Turkish peshtemal founder, Zlatibor/Kopaonik, Arilje family textile, Albanian seamstress, Albanian hotel-textile (Monitor 2023 = S-046), Montenegrin linen and Dnevnik textile-closure queries gave no relevance-4 story.
Run 39 shortlist (best yield first): Dnevnik.hr 2009-2011 gospodarstvo/hrvatska crisis pieces on unpaid small firms (run 38: S-236 from the 'kako natjerati dužnike' piece; the only seam that gave a Balkan seller in runs 36-38: S-229, S-231, S-236; harvest each fetched page's related-article links and read the articleBody JSON instead of spending new searches), Croatian regional dailies (Glas Istre, Zadarski list) on small suppliers to apartment owners (2 uses since run 20, S-129-S-131, S-121; a success angle). Run 38: tour-operator collapses (regional, FTI), payment-first (Dnevnik/index 2012-2013), Balkan textile wholesaler, Temu (Albania/Kosovo), Croatian host exit, Slovenian, Albanian coastal, Montenegrin, Romanian and English unpaid-supplier, Greek island suppliers, Portuguese linen-supplier and a second Dnevnik 'Novac' query gave 0 new stories (the Novac query found S-231's Jan 2010 follow-up and logged pieces).
Run 38 shortlist (best yield first): tour-operator-collapse coverage that quotes small creditors (run 37: one Greek query gave S-234 and S-235, both verified), Croatian national news on small hosts leaving over fixed-cost rises (tportal/RTL, run 37: S-233, verified figures), Dnevnik.hr 2010 crisis-era small-owner pieces (run 37: S-231; 2 of 3 searches across runs 36-37 found a story). Run 37: the Spanish customs, Croatian court-notice, coastal-demolition, Kosovo-ban (kosovo-online Cloudflare-blocked), English hotel-bankruptcy, Albanian tax-closure, Durrës-port, Croatian laundry and Thomas Cook Bulgaria/Turkey queries gave 0; the Valbonë/Theth demolition seam is now four stories of one campaign and stops.
Run 37 shortlist (best yield first): lesson-confirmation searches worded around a concrete event or failure in news outlets (run 36: the demolition query gave S-228, a Serbian deposit query's result list gave S-229 on Dnevnik.hr, and a customs-permit query's result list gave S-230 on La Cámara; 3 stories from 16 searches, all from this angle), Dnevnik.hr gospodarstvo archive (Croatian small-firm pieces from the 2009-2013 crisis that name owners and debts). Run 36: How We Made It In Africa (4), Vanguardia, Gestión, VAT-failure (2), deposit, proof-of-origin, Theth/Valbonë 2026 season, Cyprus/Malta and the Mesa Redonda and Dnevnik snowballs gave 0.
Run 36 shortlist (best yield first): How We Made It In Africa (howwemadeitinafrica.com, new in run 35: one domain query on importers' first-shipment mistakes gave S-226 and S-227, founders naming a mistake with its cause; read with sed to strip tags, keep lines over 80 characters, datePublished JSON), Latin American regional and business-paper founder interviews (Gestión 'tendencias' S-224, Vanguardia 'Nuestro talento' S-225; relevance 4 only for importers or home-textile sellers, rule 63(a)). Run 35: HORECA fair reports (3: the Belgrade 2026 biznis.rs fair piece is S-034/S-035 already, the Podgorica ENTEXT piece has no date, Tirana gave no report), Bosnian and Macedonian portals (3), Moldovan, Turkish (3), Moroccan/Tunisian French, Colombian business press, Albanian chamber and Serbian/Croatian unpaid-invoice and unsold-stock failure queries gave 0.
Run 35 shortlist (best yield first): English trade news on a reseller that lost its brand or main supplier (run 34: 2 verified failures, S-220 StereoNET, S-222 Furniture News, from 2 searches; rule 68 caps it now that L-055 is high), trade-fair exhibitor reports from 2025-2026 HORECA fairs in Belgrade, Podgorica and Tirana (rule 21; untested since run 5; gap 71), Bosnian and Macedonian business portals (new, gap 71). Run 34: 9 biznis.rs and Kurir Biznis searches gave 2 relevance-3 stories (S-219, S-223) and no relevance-4 seller; the seam is spent for host-trade sellers; the Albanian named-firm search returned registry pages.
Run 34 shortlist (best yield first): biznis.rs sector analyses that quote named small owners (run 33: one query's result list gave S-214 Moj dom, relevance 4, and S-218; multi-firm analyses with CompanyWall data are news, unlike single-firm 'firme-u-fokusu' profiles), Kurir Biznis founder profiles (biznis.kurir.rs/amp pages, '<p>' extractor, datePublished JSON; run 33: S-213, a Rijeka cleaner whose first client was a short-term-rental agency), English news on a lost channel or supplier (Business of Home S-215, NBC S-216; both verified, relevance 3). Run 33: Forbes Polska/Hrvatska/Srbija, Novi list (advertorials), Infomercado, ZF textile, Bulgarian, Montenegrin and Polish/Serbian/Spanish counterparty queries gave 0.
Run 33 shortlist (best yield first): counterparty-failure stories from Central/Eastern European home-textile sellers (run 32: a Romanian failure query's result list led to AmourLinen's founder post on LinkedIn, S-205, and a Polish open-web query to Forbes Polska's Świat Lnu, S-206; both stated-cause losses from a buyer or channel failing), Peruvian popular-press founder profiles (Trome 'Emprende Trome' S-209, La República S-210; relevance 3), Novi list news on Croatian hosts and the new hospitality law (S-211, market evidence). Run 32: Infomercado (3 domain searches, 0), gap-67 Albanian label fines (data only), Serbian Turkish-towel, biznis.rs hotel textiles (leads only: Liteks M), Romanian hotel linen (Promar = S-138 again), Spanish Airbnb bedding (Limalinen = S-178 again) and Ecuador/Colombia hotel-linen closure queries gave 0. The TCN inspector series is now read in full (parts 1-13).
Run 32 shortlist (best yield first): Glas Poduzetnika's 2020 'Beware the Croatian Inspector' testimonies (total-croatia-news.com, readable by curl, '<p>' lines, datePublished JSON; Croatian originals on dnevnik.hr; run 31: S-197-S-200 from 2 searches, the first outright Balkan B2B failures since run 27; anonymous, so credibility 'anecdote'), Infomercado (run 31: 6 stories from 4 domain searches and 2 open-web queries, S-194-S-196, S-202-S-204; home-textile and importer stories at relevance 4), Primicias (Ecuador; one founders' failure piece gave S-201). Run 31: Euronews inland winter bookings, the Euronews road query (data only, gap 66), HORECA Tirana and Artatex (Albanian seller-side), Turkish hotel-textile, Spanish customs-retention, Spanish hotel-linen distributor and Croatian apartment-laundry queries gave 0.
Run 31 shortlist (best yield first): Infomercado (infomercado.pe; run 30: 5 stories, 4 at relevance 4, from an import-failure query, a representation query and an open-web Spanish query: S-186-S-190; failures sit inside recovery stories and carry stated causes), open-web Spanish home-textile queries (S-190, S-191), Euronews Albania inland reports (S-192 road blockage, S-193 staff; under the buyer cap). Run 30: Georgia Today (2), Albanian seller-side (2), Moroccan French linen, Colombian COD and La Nación/La República failure queries gave 0.
Run 30 shortlist (best yield first): Infomercado (infomercado.pe, Peru; new in run 29: a 'quebró/cerró' query gave two seller stories with a failure inside, S-181, S-182, and an open-web Spanish bedding query found S-178 Limalinen; readable with the '<p>' extractor, date from datePublished JSON), Georgia Today blogs (georgiatoday.ge; run 29: one Tbilisi-importer query gave S-179, S-180 from owners' own columns), Euronews Albania /en/ inland pages (run 29: the administrator query gave S-184, S-185). Run 29: 3 ABC News searches (Korçë/Pogradec, Golem, failure), an Albanian hotel-textile supplier query, a Kosovo Turkish-importer query, Shkodër, an Albanian Instagram-seller query and a Georgia Today Svaneti snowball gave 0 stories (data or leads only).
Run 29 shortlist (best yield first): Euronews Albania inland-town reports (run 28: the Berat/Përmet/Korçë query gave 2 relevance-4 stories, S-173, S-174; read named administrators in English /en/ pages too), ABC News Albania (abcnews.al; new in run 28: a Gjirokastër query restricted to euronews.al+abcnews.al+tvklan.al gave S-175 and S-176; date from the 'schedule' timestamp in the page, no JSON). Run 28: coastal Euronews queries (Sarandë/Vlorë, Velipojë/Shëngjin, Vlorë/Himarë), gap-56 and gap-58 searches, Tirana/Durrës rules, Euronews English entrepreneurs, Temu, REL Ohrid and Kosovo COD, and the Serbian importer query gave 0 stories (data only).
Run 28 shortlist (best yield first): Euronews Albania regional tourism reports (euronews.al; run 27: 4 stories, all relevance 4, from 3 searches on Durrës/Pogradec, Gjirokastër and Theth; named managers, chamber heads and owners, plus rule news; date from the datePublished JSON). REL thinned (1 story from 7 searches). Run 27: Monitor closure, gap-54 VAT, gap-56 diaspora (2), BIRN English, Citizens, Moldova/Georgia COD, Instagram COD and Euronews textile-import queries gave 0.
Run 27 shortlist (best yield first): REL (evropaelire.org) craft/maker and labour-shortage pieces whose result lists surface named Albanian, Kosovo and Macedonian small owners (run 26: 9 stories from 11 searches; 'zanat ... porosi online' and the Elbasan guesthouse query gave 2 each). Run 26: gap-54 rules, Kosovo mountain guesthouses, court/bankruptcy failure, hotel labour and small-capital queries gave 0.
Run 26 shortlist (best yield first): Radio Evropa e Lirë (evropaelire.org) broad queries whose result lists surface profiles across
REL's Tirana, Prishtina, Skopje and Montenegro desks (run 25: 8 stories from 11 REL/Top Channel searches; the 'online Instagram porositë'
and 'Shkodër/Pukë/Dibër returnee' queries gave 2 each; read with the <p>-extractor, date from the first datetime attribute). Run 25:
REL failure wording, Fishtë snowball, Kosovo shops/Temu, Theth supplies, Rugova and Top Channel gave 0.
Run 25 shortlist (best yield first): Radio Evropa e Lirë (evropaelire.org) Albanian human-interest profiles of returnees who opened
guesthouses or small businesses (run 24: S-147, S-148, S-150 from 4 searches; pages read with curl | grep '<p>'), Telegrafi reposts of REL
Kosovo reports (run 24: S-149). Run 24: Bulgarian (3), Montenegro (rtcg), StartupCafe, Rugova (2nd), Albanian TV laundry and open-web
Denizli queries gave 0; old-news.bnr.bg fails TLS verification; rtklive.com is Cloudflare-blocked.
Run 24 shortlist (best yield first): Mediapool.bg (Bulgaria) reportage that quotes named small owners (run 23: one failure-worded
query gave S-143-S-145 from a 2020 COVID piece; loads with curl), rtcg.me (run 23: S-141, Budva renters' association), indeksonline.net
(RTK reposts on Kosovo mountain tourism, loads with curl; run 23: S-142). Run 23: Bansko/Sunny Beach (novinite), Brezovica (BIRN),
Monitor small-hotel, Corfu/Epirus (Greek English media) and the StartupCafe hospitality harvest gave 0; ekathimerini.com and
kathimerini.gr were refused; koha.net and capital.bg are Cloudflare-blocked; 24chasa.bg is paywalled.
Run 23 shortlist (best yield first): rtcg.me (Montenegro public TV; loads with curl, run 22: S-140 from 1 search; use for regional
shock/season evidence only), StartupCafe.ro 'Business CheckIn' founder interviews (run 22: S-139, a Romanian manager; harvest the
series for hospitality suppliers). Run 22: 4 monitor.al service-trade/supplier searches, the Hysi name snowball, Bosnian, Croatian
(Reddit retellings), Macedonian (sdk.mk/plusinfo, 2020 COVID data), Romanian and Serbian failure lists and the gap-1/gap-47 searches
all gave 0 new stories; low yield (rule 56).
Run 22 shortlist (best yield first): Monitor.al service-trade features with named heads of Tirana firms (run 21: two cleaning-trade
pieces from Dec 2024 and Mar 2026 gave S-134-S-137 from 2 searches, one a snowball on an interviewee's name; rule 55), StartupCafe.ro
Romanian business news (run 21: S-138, relevance 2; new source). Run 21: Bosnian (2), Croatian cleaning-firm, courier, gap-1,
Instagram COD, Theth linen, Side Hustle School and Failory searches gave 0; CdM (Montenegro) is Cloudflare-blocked.
Run 21 shortlist (best yield first): Bosnian news on short-term rentals in Mostar/Sarajevo (run 20: one bljesak/klix/n1info.ba
query gave S-128, a Mostar agency managing ~50 pool villas, and S-133, a Sarajevo host; new country source, rule 54), Croatian
regional news on cleaning firms serving apartment owners (run 20: Glas Istre 2023 and 2024 pieces gave S-129-S-131 from 2
searches; seller stories with numbers), Euronews Albania year-end reports on Korçë hotels (run 20: S-127; timing for gap 43).
Run 20: Përmet/Leskovik, Shkodër old town, Dardhë/Boboshticë, Monitor returnees, Albanian laundries, Albanian hotel-textile
makers, Monitor 'Flet' supplier, Kosovo gap-1 and Croatian unpaid-bills (as failures) gave 0 new failures; 8 of 13 searches gave 0.
Run 20 shortlist (best yield first): Albanian town reportage that names owners in an inland heritage or mountain town (run 19:
a Berat/Gjirokastër query gave S-122, S-123 from a 2023 Monitor returnees feature and S-125, S-126 from a 2021 BIRN Gjirokastër
piece; a Dhërmi/Velipojë query surfaced a 2021 BIRN Valbonë piece, S-124), local Croatian news on host-service trades that quotes
a survivor on peers who closed (run 19: Zadarski list laundry piece, S-121; rule 53). Run 19: Kelmend/Lëpushë, Voskopojë follow-up,
Albanian closure/sale (3), Croatian laundry-opening and fit-out, Serbian bedding-seller (2) and Macedonian Ohrid queries gave 0.
Run 19 shortlist (best yield first): Albanian mountain-guesthouse reportage (Theth, Valbonë, Kelmend; run 18: S-115-S-117,
S-120 from 2 searches; rule 52), Novi list Croatian manager pieces (run 18: S-113, S-114), Kurir Belgrade daily-rental pieces
(run 18: S-118, S-119). Run 18: Pogradec/Korçë, Ulcinj (Albanian), Kosovo gap-1, Serbian cleaner-cost, guest-theft and all 3
host-service closure searches gave 0; 2 searches were refused (slobodnadalmacija.hr, jutarnji.hr).
Run 18 shortlist (best yield first): Serbian mainstream news on apartment owners (Kurir Biznis "nekretnine", Forbes Srbija
"novac"; run 17: S-111, S-112 from 2 searches, buyer evidence), Croatian news on businesses that serve apartment renters (run 17:
S-109, S-110 from 1 search, but Novi list "promo-sadrzaji" pages are advertorials, rule 51). Run 17: all 8 searches on Albanian
sources (monitor.al English titles, reporter.al market reportage, couriers, Durrës cleaners, Ksamil TV, Instagram closures)
returned only logged articles or data; Spanish, Polish, Budva and English Tirana-manager queries gave 0.
Run 17 shortlist (best yield first): monitor.al rental-market features found through English search-index titles and
fetched by their Albanian slug (run 16: S-104, S-105 from an unlogged June 2025 feature; rule 50), Reporter.al (BIRN) market
reportage that quotes named small traders (run 16: S-103 from a 2021 Selitë piece). Run 16: Citizens other-town reportage,
Balkan Insight coast and small-shop features, Forbes Srbija/BA and Albanian importer-failure queries gave 0 from 7 searches;
MENA founder media gave only relevance 2-3 failures (S-106, S-107) and one success (S-108).
Run 16 shortlist (best yield first): Citizens.al shock reportage that walks a named street or town (run 15: S-094-S-096 from one
closure query), MENA startup-media founder profiles for COD failures and cash lag (run 15: S-099, S-100 from 1 search), Balkan
Insight English features on the Albanian coast (run 15: S-102), Reporter.al Durrës reportage (run 15: S-097; rule 47 still holds
for Durrës, not for Vlorë/Sarandë). Run 15: Reporter Vlorë/Sarandë, Faktoje "Përtej", Turkish-import, Tirana-host and Petkit
queries gave 0 from 7 searches.
Run 15 shortlist (best yield first): Reporter.al (BIRN) reportage on Durrës and the coast by Gëzim Kabashi (run 14: 4 host/hotel
stories from 3 articles, 2 searches; rule 47), Faktoje.al features that pair a registered shop with an online seller (run 14:
2 Albanian seller stories from 1 article), Citizens.al features (buyer evidence only so far). Run 14: Kallxo (blocked),
Monitor English (WAF-blocked, big firms), Médias24 (blocked) and Kosovo outlets koha/insajderi/indeksonline gave 0.
Run 14 shortlist (best yield first): new Albanian/Kosovo source types for named small sellers (rule 46): citizens.al and
reporter.al features (run 13: S-083 buyer evidence from 1 search), Kallxo business profiles (S/Sprint lead), Monitor's
informality wording for trades that sell to flats (run 13: 2 stories, both larger firms). Run 13: the three queued
monitor.al shock queries, Turkish-supplier, copycat, BiH, Serbian COD and Moroccan seller-testimony queries gave 0 relevant
seller stories from 10 searches.
Run 13 shortlist (best yield first): monitor.al features on stock, season and crisis shocks across trades (run 12: the
three new stories came from a 2021 toy feature, a 2022 e-commerce feature and a Nov 2025 tourism-stock feature; rule 44),
Monitor sector features generally (rule 38). Run 12: street-name, laundry, mattress/curtain, Telegrafi-podcast, Prishtina
Insight and Forbes/biznis.rs queries gave 0 from 11 searches.
Run 12 shortlist (best yield first): monitor.al queries naming Tirana shopping streets or Monitor's "milionat e biznesit/
tregut" trade series (run 11: 3 Albanian stories from 2 searches; rule 42), Monitor.al sector features on fit-out trades
(rule 38), biznis.rs small-retailer profiles. Run 11: Forbes Srbija, Prishtina Insight, North Macedonia/Montenegro and
English-language Albanian media gave 0 from 10 searches.
Run 11 shortlist (best yield first): Monitor.al sector features on trades tied to short-term-rental fit-out and household
goods (run 10: 7 Albanian stories from 3 searches; rule 38), biznis.rs small-retailer profiles (run 10: 1), Forbes Srbija
"mali biznis" with new words only (run 10: 1 new, rest duplicates; rule 39), Prishtina Insight (run 10: 0). Run 10
Turkish, Greek, Failory-B2B and BiH online-shop queries gave 0.
Run 10 shortlist (best yield first): Forbes Srbija "mali biznis" (run 9: 2 named Serbian failures from 2 searches;
rule 36), Monitor.al sector features on other trades (run 9: flower feature gave 2 Albanian stories), Prishtina Insight
magazine pieces (run 9: 2 Kosovo Instagram sellers), biznis.rs small-retailer profiles, Monitor rental features (run 9:
exhausted for new hosts; data only). Run 9 open-web North Macedonia and EU host-supply queries gave 0.
Run 9 shortlist (kept for history): Monitor.al short-term-rental market features (run 8: 4 Tirana host/fit-out stories
from 2 articles found via one rental-market query; rule 31), Prishtina Insight magazine pieces on Kosovo small business
(run 8: 2 Kosovo shop stories from 1 search; rule 33), Monitor.al sector features on other trades (rule 27; run 8: the
cleaning-services feature gave S-056), Monitor.al closure surveys (no new waves indexed), Failory domain-restricted
interviews. Open-web Bulgarian, Romanian and Kosovo-towel-maker queries gave 0 in run 8.

## Queries

| Query | Uses | Stories found | Yield | Notes |
|---|---|---|---|---|
| Albanian woman entrepreneur online shop Instagram started small Tirana story | 1 | 2 | 2.0 | run 2: S-019, S-020 via Kosovo 2.0 link; snowball to K2.0 archive |
| Side Hustle School Failure Friday ordered too much inventory unsold stock | 1 | 2 | 2.0 | run 2: S-017, S-018; pages carry full transcripts |
| started business selling linens and supplies to Airbnb hosts story | 1 | 2 | 2.0 | run 1: S-001, S-002 |
| Kosovo e-commerce founder first customers cash on delivery story startup | 1 | 2 | 2.0 | run 1: S-006, S-007 |
| failory interview ecommerce store failed physical products inventory founder | 1 | 2 | 2.0 | run 1: S-008, S-013 |
| Kosovo OR Albania online shop startup failed closed founder lessons e-commerce interview | 1 | 2 | 2.0 | run 1: S-009, S-010 |
| "Failure Friday" side hustle import inventory lost money episode | 1 | 2 | 2.0 | run 1: S-011, S-012 |
| airhostsforum how often do you replace sheets and towels how many sets per bed | 1 | 1 | 1.0 | run 2: S-016 (buyer evidence) |
| starterstory Airbnb host supplies business hospitality amenities wholesale how I started | 1 | 1 | 1.0 | run 2: S-015 (BiggerPockets, not Starter Story) |
| Turkish towel import small business first order lessons story founder | 1 | 1 | 1.0 | run 1: S-004 |
| reddit airbnb host bought hotel linens wholesale bulk supplier experience | 1 | 1 | 1.0 | run 1: S-003 |
| "How I Started" starter story linen OR towels OR bedding hospitality hotels wholesale supplier | 1 | 1 | 1.0 | run 1: S-014 |
| "cash on delivery" returned small online store Morocco OR Egypt OR Pakistan seller story | 1 | 1 | 1.0 | run 1: S-005 |
| failory interview e-commerce failed startup Serbia OR Croatia OR Romania OR Bulgaria OR Greece OR Turkey | 1 | 0 | 0 | run 2: none; Failory has few Balkan e-commerce cases |
| romanian online shop founder interview colete refuzate ramburs | 1 | 0 | 0 | run 2: vendor/market data only |
| small business imported towels from Turkey Denizli first order experience | 1 | 0 | 0 | run 2: listings only (MOQs 50-1,000 pcs on Fibre2Fashion) |
| Endeavor Greece Pop Market e-commerce story | 1 | 0 | 0 | run 2: VC quick commerce, relevance 2; skipped |
| furnizues tekstile hotelerie Shqipëri biznes filloi histori | 1 | 0 | 0 | run 2: one promotional blog (Gjergji H Tektil), unverified |
| World Bank Kosovo women go online WOW | 1 | 0 | 0 | run 2: freelancers, not sellers |
| why my small import business failed lost money first order | 1 | 0 | 0 | vendor marketing |
| mbylla dyqanin online biznes dështoi histori Shqipëri | 1 | 0 | 0 | stats only |
| cash on delivery refusal rate online shop Serbia Romania Bulgaria lessons | 1 | 0 | 0 | vendor content |
| Albanian entrepreneur started importing products small business story Tirana | 1 | 0 | 0 | UNDP producer stories |
| hotel textile supplier Turkey small distributor Balkans Greece story | 1 | 0 | 0 | directories |
| I closed my ecommerce store what went wrong too much inventory beginner postmortem | 1 | 0 | 0 | Indie Hackers blocked |
| pagesa në dorëzim porosi të refuzuara dyqan online Shqipëri | 1 | 0 | 0 | policies only |
| property management Tirana Airbnb company founder story | 1 | 0 | 0 | directories |
| pre-orders deposits validate demand B2B wholesale story | 1 | 0 | 0 | how-to guides |
| zatvorio sam online prodavnicu iskustvo pouzeće (Serbian) | 1 | 0 | 0 | help pages |
| "we shut down" OR "why we closed" home textiles bedding startup | 1 | 0 | 0 | big DTC brands |
| airhostsforum selling to other hosts side business linens didn't work | 1 | 0 | 0 | |
| first container import mistake small business owner interview | 1 | 0 | 0 | forwarder marketing |
| reddit lost money first order alibaba towels bedding | 1 | 0 | 0 | |
| έκλεισα το eshop αντικαταβολή (Greek) | 1 | 0 | 0 | |
| **New for run 3** (rows below marked "run 4" were used in run 4) | | | | |
| airhostsforum.com OR community.withairbnb.com "linen service" OR "where do you buy" towels Europe | 0 | 0 | – | buyer evidence: where hosts buy and what they pay (carry to run 4) |
| Turkish: "Arnavutluk" havlu nevresim ihracat küçük alıcı OR "EUR.1" deneyim | 0 | 0 | – | gap 4, new language |
| Serbian/Bosnian: "posteljina za apartmane" dobavljač iskustvo OR "pokrenuo posao" | 0 | 0 | – | gap 2/4, new language |
| Kosovo/Albania "pagesa me para në dorë" OR "porositë e kthyera" biznesi online intervistë | 0 | 0 | – | gap 5; named-business angle |
| sipërmarrës i ri shqiptar dyqan online histori suksesi | 0 | 0 | – | seed, untried |
| property management supplies startup Balkans Greece Croatia | 0 | 0 | – | seed, untried |
| **Run 3 (2026-11-24)** | | | | |
| "ugasila" OR "ugasio" online shop iskustvo zašto sam zatvorio radnju priča preduzetnik Srbija | 1 | 1 | 1.0 | S-024 via Kurir Biznis "ispovest" (retold Reddit post); only Balkan failure so far |
| linge de maison conciergerie Airbnb fournisseur startup fondateur interview kits draps serviettes location courte durée | 1 | 1 | 1.0 | S-027 (La Conciergerie podcast on Ausha; show notes only) |
| sidehustleschool.com "Failure Friday" wholesale supplier shipment | 1 | 2 | 2.0 | S-025 (rel 3), S-026 (rel 2); 9 transcripts read, 7 irrelevant |
| Kosovo 2.0 online shop Instagram business closed women entrepreneurs struggle | 1 | 0 | 0 | only S-020 again and producer/COVID pieces |
| UN Women Albania woman entrepreneur online shop e-commerce story | 1 | 0 | 0 | programme news; Ana's Shop has no story detail |
| "property manager" Croatia apartments linen towels supplier experience laundry business started | 1 | 0 | 0 | directories, laundry stats (Makarska ~3 euros/kg laundry) |
| hotel linen supplier small business founder Greece OR Montenegro OR Croatia started selling to hotels apartments interview | 2 | 0 | 0 | DROP (also run 2 variant): big suppliers only |
| small pet store owner became distributor smart pet feeder brand small country experience interview | 2 | 0 | 0 | DROP (with run-2 Petkit query); Pet Age: a US distributor added PETKIT (2026), no small dealer |
| Albania online shop founder interview mistakes "cash on delivery" returns couriers lessons | 1 | 0 | 0 | market overviews; NetTrade/Aladini again (S-010) |
| Turkish towel wholesale business started small first order Denizli supplier story founder interview | 1 | 0 | 0 | Loomed NOLA found but page 404 (rule 12) |
| North Macedonia OR Serbia OR Bosnia online shop founder story started from Instagram import products interview | 1 | 0 | 0 | lead: "Bohochic Dreamer" Serbian Instagram brand interview (handmade), unread |
| Airbnb welcome kit amenities supplier business Europe founder story hosts Portugal OR Greece OR Spain | 1 | 0 | 0 | Beneki (France, 2020) directory only; founder search gave nothing |
| Shqipëri sipërmarrëse dyqan online Instagram rrëfim si fillova me pak para importoj nga Turqia | 1 | 0 | 0 | rules and smuggling news only (rule 4 holds) |
| Airbnb host Albania Tirana OR Durrës OR Sarandë furnishing apartment linens towels where bought | 1 | 0 | 0 | listing pages only |
| Tirana startup e-commerce shut down founder lessons why we closed Albania | 1 | 0 | 0 | none; SeeNews interview is bot-checked and is Valer Pinderi again |
| Croatian/Montenegrin "posteljina ručnici apartmani nabava iskustvo" | 1 | 0 | 0 | yacht-supplier directories |
| Kosovo online shop owner interview "cash on delivery" returned parcels couriers | 1 | 0 | 0 | vendor/courier pages (rule 3 holds) |
| **New for run 4** | | | | |
| ispovest zatvorio online prodavnicu iskustvo preduzetnik Srbija propao | 1 | 0 | 0 | run 4: only S-024 again; but surfaced biznis.rs, which led to S-030 |
| rrëfimi i sipërmarrëses mbylli dyqanin online Instagram Kosovë | 1 | 0 | 0 | run 4: K2.0 S-019/S-020 again, consumer-fraud news |
| затворив онлајн продавница искуство исповед Македонија бизнис | 1 | 0 | 0 | run 4: guides and stats only |
| "zatvorila" OR "ugasila" webshop OR "online trgovinu" ispovijest iskustvo Hrvatska Bosna poduzetnica dostava pouzećem povrati | 1 | 0 | 0 | run 4: courier/returns pages |
| conciergerie Airbnb fondateur témoignage linge hôtelier fournisseur erreurs "j'ai arrêté" OR "échec" blanchisserie location courte durée | 1 | 2 | 2.0 | run 4: La Conciergerie episode list → S-028, S-029 (rule 18) |
| "Bohochic Dreamer" intervju Instagram | 1 | 0 | 0 | DROP: name not indexed; snowball dead end |
| toptan havlu nevresim ilk sipariş deneyim küçük işletme otel tekstili ihracat Balkanlar başarı hikayesi | 1 | 0 | 0 | run 4: Turkish exporter success news (Denizli, Trendyol), no small buyer |
| Tirana Airbnb co-host property management service linen laundry fee owner pays apartment management company | 1 | 0 | 0 | run 4: AirROI ranking (fee range 10-30%) and named managers, no linen detail |
| Circlebnb OR "Kondo Stays" OR "I-Host" Tirana founder interview short-term rental management Albania | 1 | 0 | 0 | run 4: Airbtics stats only; no interviews online |
| Shqipëri biznes i vogël furnizim hotele apartamente çarçafë peshqirë filloi intervistë pronari importon nga Turqia | 1 | 0 | 0 | run 4: AIDA textile report, producers |
| posteljina peškiri za apartmane i hostele pokrenula posao priča preduzetnica Srbija Crna Gora dobavljač iz Turske | 1 | 0 | 0 | run 4: classifieds/directories (Arilje maker, EEN Turkish supplier profile) |
| telegrafi histori suksesi dyqan online nisi me pak para porositë Instagram importon mallra Kosovë | 1 | 0 | 0 | run 4: stats, fraud news |
| Balkan Insight OR Reporter.al Albania Instagram sellers online shop cash on delivery couriers returned parcels seller says | 1 | 0 | 0 | run 4: market overviews only |
| North Macedonia OR Bosnia small online store founder interview started with imported products from Turkey cash on delivery lessons | 1 | 0 | 0 | run 4: Grouper.mk, Helvetas BiH e-commerce report (no seller stories) |
| biznis.rs "99 najuspešnijih" mikro preduzeća trgovina preko interneta online prodavnica direktor kaže kupci | 1 | 2 | 2.0 | run 4: S-031, S-032 (S-030 came from the same series via search 1) |
| **New for run 5** | | | | |
| **Run 5 (2026-11-25)** | | | | |
| biznis.rs (allowed_domains) 99 najuspešnijih stečaj zatvorili gubitak trgovina | 1 | 0 | 0 | series excludes firms in bankruptcy or with losses; no failure route here |
| biznis.rs (allowed_domains) 99 najuspešnijih tekstil posteljina peškiri hoteli preduzeće | 1 | 0 | 0 | rankings only (clothing makers, hotels, laundries) |
| biznis.rs (allowed_domains) 99 najuspešnijih online prodavnica uvoz Turska roba vlasnica | 1 | 1 | 1.0 | led to S-033 (Tring, Montenegro) via "Teško je izboriti se na malom tržištu" |
| biznis.rs (allowed_domains) Crna Gora firma dobavljači iz Turske hoteli oprema tekstil | 1 | 0 | 0 | Turkish-investment news only |
| biznis.rs (allowed_domains) HoReCa snabdevanje hotela apartmana porodična priča posteljina hotelski program | 1 | 2 | 2.0 | HORECA fair report → S-034 (Aconi), S-035 (MMM Lasta); rule 21 |
| failory.com (allowed_domains) interview wholesale B2B supplier hotels restaurants failed | 1 | 1 | 1.0 | S-039 (The Punjab Kitchen, rel 3); Delite/Botnim are SaaS |
| telegrafi/top-channel/monitor.al/shqiptarja (allowed_domains) mbylli biznesin dyqanin falimentoi rrëfen pronari | 1 | 3 | 3.0 | Monitor 2020 closure survey → S-036, S-037, S-038; rule 22 |
| Monitor.al profil biznes i vogël familjar furnizim hotele tregti histori | 1 | 0 | 0 | stats and registry pages (gap 14 still open) |
| Türk tekstil tedarikçisi bayram tatili teslimat gecikmesi küçük alıcı ilk sipariş havlu nevresim | 1 | 0 | 0 | sector news: Kurban Bayramı breaks extended to ~15 days in some sectors (Sözcü); no buyer story |
| Greece Airbnb linen rental supply business founder property managers Athens (en + el) | 1 | 2 | 2.0 | company pages → S-040 (Cloudkeys), S-041 (Piney Essentials); rule 23 |
| vajza nisi dyqan online në Instagram me porosi nga Turqia histori suksesi Tiranë | 1 | 0 | 0 | DROP after 2 similar uses (run 3 variant): no Albanian Instagram-seller stories indexed |
| Tirana property management "linen" Kondo OR Circlebnb OR "I-Host" | 1 | 0 | 0 | rule 20 quota; Airbtics: 186 managers / 1,625 listings in Tirana; Enjoy Albania 76 listings |
| (fetch, no search) La Conciergerie episode list harvested from one page | 1 | 1 | 1.0 | S-042 ("8 000 € d'impayés": 15,000 euros to exit a linen contract) |
| **Run 6 (2026-11-25)** | | | | |
| monitor.al (allowed_domains) sondazh bizneset mbyllën aktivitetin status pasiv pronari tregon pse mbylli | 1 | 3 | 3.0 | 2018 survey (non-COVID) → S-043, S-044, S-045; same 2020 article also returned |
| biznis.rs (allowed_domains) sajam HORECA izlagač peškiri posteljina hoteli firma kaže | 1 | 0 | 0 | only the run-5 HORECA article (S-034/S-035) and tourism-fair news |
| upravljanje apartmanima posteljina i ručnici uključeni cijena usluge iznajmljivači Hrvatska | 1 | 0 | 0 | gap 15: linen sometimes in the cleaning fee, often billed separately (Kurir report on Croatian coast cleaners, 20-25 euros/hour); no named manager |
| lavanderi çarçafë peshqirë apartamente Airbnb Tiranë shërbim qiradhënie linen | 1 | 0 | 0 | rule-20 Tirana quota; Airbnb listing pages only. Gap 16 was answered instead by S-046 |
| failory.com (allowed_domains) interview failed ecommerce wholesale importer inventory supplier lessons | 1 | 2 | 2.0 | S-047 (Zor Technology), S-048 (CROSSNET); Vivalatina/Ropero again |
| biznis.rs/kurir.rs (allowed_domains) naplata od hotela dobavljač kasni plaćanje | 1 | 0 | 0 | ERROR: blic.rs and poslovni.hr are not allowed in allowed_domains (whole search refused); rule 25 |
| Turkish towel business founder interview first wholesale order Denizli supplier delay Bayram | 1 | 0 | 0 | DROP English Turkish-towel founder queries (runs 1, 3, 4, 6: only S-004). Teema Towels (Medium) and The Handloom (Faire blog) are bot-checked |
| "Nick Stobie" Teema Towels (rule-2 follow-up) | 1 | 0 | 0 | search index gave a summary only; not logged (rule 25) |
| telegrafi/monitor/kallxo/koha/ekonomia (allowed_domains) biznes i vogël furnizon hotelet me tekstile peshqirë çarçafë | 1 | 1 | 1.0 | Monitor interview → S-046 (Gjergji H. Tekstil); gaps 8, 14, 16 |
| Greek: διαχείριση Airbnb λευκά είδη ξενοδοχειακού τύπου ιδιοκτήτες χρέωση | 1 | 0 | 0 | Smoobu/Hostfully blog pages only |
| monitor.al (allowed_domains) intervistë administrator kompania furnizim hotele HORECA tekstile Airbnb | 1 | 0 | 0 | S-046 again; Melia Durrës GM interview (suppliers "adapted successfully" to brand standards; not logged), MiniInvest retail piece |
| kurir/biznis/nova/n1 (allowed_domains) kapar avans kupci online prodavnica pouzećem odbijeni paketi | 1 | 0 | 0 | gap 5: legal explainers (kapara vs avans); NBS says COD returns are far higher than card/IPS |
| (fetch, no search) La Conciergerie slug harvest | 1 | 0 | 0 | new slugs: regulation, cleaning staff (PassPass), July-August peak (managers restock fully in June), Ma Normandie est servie (plans a laundry); none logged |
| **Run 7 (2026-11-25)** (the five queued run-7 rows below were used; results in Notes) | | | | |
| monitor.al (allowed_domains) sondazh bizneset mbyllën aktivitetin pronari tregon pse mbylli dyqanin (other survey waves) | 1 | 0 | 0 | run 7: only the 2018 and 2020 surveys again; "Bizneset në shitje" (2018) is about banks and big firms |
| monitor.al (allowed_domains) Gjergji H Tekstil lavanderi qira çarçafësh hotele | 1 | 0 | 0 | run 7: only S-046 again; no news that the laundry/rental launched (gap 18 stays with the user) |
| monitor.al (allowed_domains) "Flet" administratore furnizim Airbnb apartamente pajisje mobilim | 0 | 0 | – | not run in run 7 (carry to run 8) |
| failory.com (allowed_domains) interview first order units started small physical product sold out reorder | 1 | 0 | 0 | run 7: Zor (S-047) again, SaaS and big brands |
| kallxo.com/koha.net/telegrafi.com (allowed_domains) biznesi mbylli dyqanin online importonte rrëfen | 1 | 0 | 0 | run 7: tax-inspection news on online sellers (Kosovo ATK: 51 cases; Albania registration deadline 31 Oct 2026) |
| Romanian: a pornit afacere lenjerie hotelieră prosoape pensiuni apartamente import Turcia antreprenor | 1 | 1 | 1.0 | S-050 Horecatex, but an advertorial (market evidence only); rest EEN supplier listings |
| Turkish: otel tekstili ihracat Arnavutluk Kosova küçük firma başarı hikayesi havlu nevresim | 1 | 1 | 1.0 | led to the archived USAID story S-049 (Florjan-V); Turkish trade-ministry Albania market reports (2025, 2026) |
| "Florjan" peshqirë fabrika Shqipëri Viktor Marku (follow-up) | 1 | 0 | 0 | registry PDFs only; current status unknown (gap 21) |
| biznis.rs/kurir.rs/nova.rs/n1info.rs (allowed_domains) Temu mali trgovci online prodavnica vlasnica pad prodaje | 1 | 0 | 0 | DROP: Temu platform news only |
| monitor.al/telegrafi/koha/euronews.al/top-channel (allowed_domains) Temu biznesi shqiptar dyqan online shitjet ranë pronari | 1 | 3 | 3.0 | surfaced the 2018 Monitor feature "Biznesi i vështirë i shitjeve online" → S-051, S-052, S-053 (no Temu link); rule 27 |
| monitor.al (allowed_domains) shitje online Instagram biznes i vogël porositë kthehen pronarja kostot korrieri | 1 | 0 | 0 | same 2018 feature again; 2026 tax-plan piece (2,016 registered online businesses, 68% in Tirana) |
| monitor.al (allowed_domains) hotelet vonojnë pagesat furnitorët biznes i vogël furnizues | 1 | 0 | 0 | gap 17: an old piece on supermarkets holding back supplier payments (no hotels) |
| Portuguese: empresa roupa de cama atoalhados alojamento local fornecedor fundadora história kits | 1 | 0 | 0 | makers and sponsored buy-vs-rent pieces; Botton laundries expanding to the Algarve (linen service, large firm) |
| sidehustleschool.com (allowed_domains) "Failure Friday" Airbnb OR hotels OR towels OR linens supplier | 1 | 0 | 0 | episodes 3548 (Vineyard Sun = S-025) and 3310 (Kettlebell Kings = S-011): duplicates (rule 29) |
| failory.com (allowed_domains) interview failed B2B wholesale hospitality supplies hotels restaurants | 1 | 0 | 0 | juice-startup ($3,000 loss, relevance 2) and list pages; not logged |
| **New for run 8** | | | | |
| **Run 8 (2026-11-25)** | | | | |
| monitor.al (allowed_domains) "tregon për Monitor" importues tekstile shtëpiake biznesi tregu | 1 | 1 | 1.0 | surfaced the 2018 cleaning-services feature → S-056 (AlbPastrim); textile results were old export news |
| monitor.al (allowed_domains) importuesit e vegjël doganat furnitorë Turqi biznesi i vështirë tregon pronari | 1 | 0 | 0 | sector pieces (dairy, drinks, used clothing from Turkey); no small importer quoted |
| monitor.al (allowed_domains) "Flet" administratore furnizim apartamente Airbnb pajisje mobilim biznes | 2 | 0 | 0 | DROP (run 7 carry + run 8): S-046 again, furniture exporter FPM, MiniInvest (large distributor) |
| monitor.al (allowed_domains) shitësit në Instagram dhe Facebook porositë e refuzuara korrieri kosto | 1 | 0 | 0 | 2026 tax-plan piece (2,016 registered online firms), 2019 piece (Movida Albania, NetTrade, gjejevete again; Movida quote is market comment, not logged) |
| Kosovo: prodhues peshqirë tekstile hoteliere Kosovë furnizon hotelet biznes familjar (open web) | 1 | 0 | 0 | Zara Home product pages only; gap 21 goes to the user |
| monitor.al (allowed_domains) biznesi i tekstileve shtëpiake çarçafë peshqirë konkurrenca importi nga Turqia pronari | 1 | 0 | 0 | S-046 again and fason/export news |
| prishtinainsight/K2.0/balkaninsight (allowed_domains) small business owner closed shop imports Kosovo interview | 1 | 2 | 2.0 | "Supermarket Giants Crush..." → S-054 (failure), S-055 |
| Airbnb linen rental laundry startup for hosts shut down why we closed founder lessons (en) | 1 | 0 | 0 | Washbnb already logged; US laundry apps (Washio, Prim) are VC, relevance 2 |
| Bulgarian: затворих онлайн магазина история наложен платеж върнати пратки | 1 | 0 | 0 | Russian/Czech legal pages; DROP Bulgarian open-web confession queries |
| monitor.al/euronews.al/telegrafi/shqiptarja (allowed_domains) menaxhimi i apartamenteve Airbnb Tiranë pronarët çarçafë pastrim | 1 | 4 | 4.0 | Monitor rental-market features → S-057, S-058 (2025), S-059, S-060 (2022); best query of run 8 (rule 31) |
| biznis.rs/kurir/nova/n1 (allowed_domains) sajam hotelijerstva izlagači posteljina peškiri hotelski tekstil | 1 | 0 | 0 | DROP (2nd trade-fair miss after run 6): lifestyle pieces on hotel towels |
| Romanian: am închis magazinul online povestea mea retururi ramburs stoc nevândut | 1 | 0 | 0 | DROP Romanian open-web (runs 2, 7, 8): help pages; capital.ro piece on refused parcels (no seller named) |
| "Pikhost" OR "Brendi Hoti" qira ditore menaxhim apartamentesh | 1 | 0 | 0 | PikHost ~136 listings (Airbtics), co-founded the Albanian Vacation Rental Association (AVRA); for the user's call list |
| prishtinainsight/K2.0 (allowed_domains) Kosovo small shop owner closed business sales fell competition | 1 | 0 | 0 | same article again; leads: "The collective memories of the village shop", "The cost of the crisis in Malisheva" (COVID) |
| **Run 9 (2026-11-26)** | | | | |
| failory.com (allowed_domains) interview home textiles bedding towels store failed inventory supplier | 1 | 0 | 0 | list pages; ShowNo Towels (Shark Tank, relevance 2) |
| monitor.al/prishtinainsight/K2.0 (allowed_domains) dyqan online mbylli pronari tregon porositë e kthyera korrierët | 1 | 0 | 0 | 2018 online-retail feature again (S-051-S-053) |
| prishtinainsight/K2.0/balkaninsight (allowed_domains) Kosovo small business imports from Turkey wholesale shop interview | 1 | 0 | 0 | BIRN Mitrovica traders piece is premium-only (first names only); trade statistics |
| monitor.al/euronews.al/shqiptarja/top-channel/telegrafi (allowed_domains) biznes i vogël importon tekstile nga Turqia çarçafë peshqirë pronari | 1 | 0 | 0 | trade statistics only (gap 3 stays open) |
| prishtinainsight/K2.0/balkaninsight/kallxo (allowed_domains) Kosovo online shop cash on delivery returned packages couriers | 1 | 0 | 0 | consumer-protection piece (2021), no seller (gap 4) |
| North Macedonia Ohrid apartment owners linen towels supplier small business story (open web) | 1 | 0 | 0 | DROP: listings only |
| monitor.al (allowed_domains) tregtarët tregojnë për Monitor importi biznesi i vogël xhirot ranë dyqani sezon | 1 | 2 | 2.0 | 2021 flower-trade feature → S-063 (importer), S-064 (grower); rule 27 holds for other trades |
| prishtinainsight/K2.0 (allowed_domains) Kosovo small business went online during pandemic Instagram orders | 1 | 0 | 0 | women entrepreneurs COVID piece: producers (cooperative, juice factory), not logged |
| biznis.rs/kurir.rs/nova.rs/n1info.rs (allowed_domains) mala porodična prodavnica opstala uprkos trgovinskim lancima | 1 | 2 | 2.0 | → S-065 (Forbes Srbija failure), S-067 (Family, Kraljevo); Kurir "Sergej" story skipped (anonymous, details point to Russia, not Serbia); Bosnian granap piece anonymous |
| Airbnb host supply business Europe founder started selling linen kits to hosts (open web) | 1 | 0 | 0 | DROP: Hostmaker (VC), Washbnb (already logged) |
| forbes.n1info.rs (allowed_domains) mali biznis zatvorila online prodavnicu greške lager | 1 | 1 | 1.0 | → S-066 (Zanateria); "Opekao sam se" event article (2024) is mostly services/software, DaLux curtains firm partial |
| (no search) "Snowball: Monitor 50-milion/Konkurrenca, Prishtina women entrepreneurs" fetches | 1 | 0 | 0 | data and producers only |
| **Run 10 (2026-11-26)** | | | | |
| forbes.n1info.rs / forbes.n1info.ba (allowed_domains) mali biznis propao zatvorila prodavnicu greške uvoz | 1 | 1 | 1.0 | run 10: S-065/S-066 again, plus the 2024 "Opekao sam se" piece → S-068 (DaLux, Turkish supplier lesson); section near exhausted (rule 39) |
| biznis.rs (allowed_domains) "Najveći uspeh je opstati" prodavnica vlasnik konkurencija lanci mala firma | 1 | 1 | 1.0 | run 10: S-069 (Miranita, Ljig); Dugme (Bela Crkva, 70 staff, relevance 2) skipped; S-067 again |
| monitor.al (allowed_domains) tregtarët tregojnë për Monitor mobilie tekstile shtëpie importi dyqan shitjet | 1 | 4 | 4.0 | run 10: 2019 used-clothing feature → S-070, S-071, S-072; 2019 furniture feature → S-073 (rule 38) |
| prishtinainsight/K2.0/balkaninsight (allowed_domains) Kosovo online shop owner registered business Instagram sales imports Turkey interview | 1 | 0 | 0 | run 10: thrift-shop and supermarket pieces again; Mitrovica traders piece (first names, premium) |
| Turkish: Türk havlu toptan ilk sipariş yurt dışı küçük alıcı deneyim kalite sorunu peştemal girişimci hikayesi (open web) | 1 | 0 | 0 | DROP: Faire/Alibaba/EEN listings only (one: MOQ 500 pcs, 6-8 weeks) |
| forbes.n1info.ba/rs, n1info.ba (allowed_domains) zatvorila online prodavnicu iskustvo greške zalihe kupci nisu platili | 1 | 0 | 0 | S-065 again; BiH inspectorate warnings, no seller |
| monitor.al/euronews.al/shqiptarja (allowed_domains) furnitorët e hoteleve vonesa në pagesa sezoni biznesi i vogël tregon | 1 | 0 | 0 | gap 17: tax and tourism pieces; Melia Durrës GM says local suppliers adapted fast (buyer view, not logged) |
| failory.com (allowed_domains) interview wholesale B2B supplier hotels restaurants startup failed lessons inventory | 1 | 0 | 0 | Punjab Kitchen (= S-039) again; Delite and Chowdy relevance 2, skipped |
| Greek: λευκά είδη ξενοδοχείων Airbnb μικρή επιχείρηση ιδρυτής ιστορία (open web) | 1 | 0 | 0 | DROP: Airbnb corporate history only |
| monitor.al/reporter.al/citizens.al (allowed_domains) dyqan online Instagram shitëse tregon porositë pagesa në dorëzim kthimet biznesi u mbyll | 1 | 1 | 1.0 | 2019 "Shitjet online në zgjerim" → S-076 (Movida Albania); Aug 2026 piece: 2,016 registered online sellers, tax action (gap 27 data) |
| **Run 11 (2026-11-26)** | | | | |
| monitor.al (allowed_domains) "Flet" administrator elektroshtëpiake OR mobilie OR pajisje kërkesa qira ditore Airbnb investitorët | 1 | 0 | 0 | only already-logged rental and sanitary-ware articles; no appliance/furniture interview indexed |
| monitor.al (allowed_domains) tekstile shtëpie çarçafë peshqirë dyqan tregtarët "tregon për Monitor" | 1 | 0 | 0 | S-046 article again; 2022 "Edhe Fashion vuan" piece has unnamed traders and big chains only |
| biznis.rs/forbes.n1info.rs (allowed_domains) uvoznik iz Turske iskustvo dobavljač kvalitet prva porudžbina tekstil | 1 | 0 | 0 | DROP: trade statistics only (gap 28 stays open) |
| prishtinainsight.com/K2.0/balkaninsight (allowed_domains) Kosovo seller registered business Instagram tax administration owner says online shop | 1 | 0 | 0 | ATK enforcement pieces, no seller (gap 27) |
| monitor.al/reporter.al/citizens.al/shqiptarja (allowed_domains) mbylli dyqanin online biznesi dështoi pronari tregon humbi para mallra nga Kina | 1 | 0 | 0 | S-051 article again, tax-evasion news |
| forbes.n1info.rs/ba, nova.rs, kurir.rs (allowed_domains) kako sam propao uvoz robe online prodaja izgubio novac greške | 1 | 0 | 0 | S-065 again; advice pieces |
| posteljina peškiri apartmani hoteli mala firma vlasnica (biznis.rs, forbes, cdm.me, bankar.me; vijesti.me refused) | 2 | 0 | 0 | DROP: S-034/S-035 article again, Okov retail promo; vijesti.me is refused and fails the whole search (rule 25) |
| Albanian entrepreneur imports towels bed linen hotels supplier started small (euronews.al, ADN, Tirana Times, exit.al, BI, monitor.al) | 1 | 0 | 0 | DROP: S-046 again (English version), big firms (Denisa, Marlotex) |
| forbes.n1info.ba/rs, biznis.rs, kurir, nova (allowed_domains) mali biznis online prodavnica uvoz iz Turske počela sa malim kapitalom | 1 | 0 | 0 | Wool Art (maker, export), S-065 again |
| North Macedonia small business owner online shop imports from Turkey (meta.mk, BI, Recursive, Trending Topics, Emerging Europe) | 1 | 0 | 0 | DROP: investment and startup-ecosystem pieces only |
| monitor.al (allowed_domains) pronari i dyqanit tregon për Monitor orendi shtëpiake importon nga Turqia shitjet | 1 | 1 | 1.0 | Jan 2026 clothing feature → S-077 (Bardhyl boutique of Turkish imports); also led to 2025 food-stock piece (big firms only) |
| monitor.al/euronews.al/scantv/tiranatimes hotel supplier Durrës Vlorë linens owner season orders | 1 | 0 | 0 | S-073 again; hotel revenue tables |
| forbes.n1info.rs/ba, biznis.rs, n1info.ba uvoznik zatvorio firmu lager ostao neprodat dobavljač kasnio | 1 | 0 | 0 | S-065 again; tax-law explainers (rule 39 confirmed) |
| monitor.al (allowed_domains) dyqanet e vogla rruga Bardhyl Myslym Shyri pronarët tregojnë shitjet ranë qendrat tregtare | 1 | 2 | 2.0 | named Tirana streets surface old features: → S-078 (Ola, 2019 used-clothing feature) and the 2019 cosmetics feature → S-079 (CP Cosmetics) (rule 42) |
| **Run 12 (2026-11-26)** | | | | |
| monitor.al (allowed_domains) "milionat e" tregut lodra OR elektroshtëpiake OR kancelari tregtarët tregojnë për Monitor | 1 | 1 | 1.0 | 2021 toy feature → S-080 (Shtëpia e Lodrave, online orders from the warehouse in lockdown); "Hapat e vegjël" too thin to log; appliance pieces are big chains (Neptun) |
| monitor.al (allowed_domains) rruga e Kavajës OR Pazari i Ri OR Komuna e Parisit tregtarët tregojnë dyqani importon shitjet | 1 | 0 | 0 | DROP: rent and retail-statistics pieces; no shop owner quoted |
| monitor.al (allowed_domains) distributor furnizon hotelet restorantet "Flet" administratori si nisi biznesi | 1 | 0 | 0 | gap 31: Lajthiza water (50% HoReCa), S-046 again, Melia Durrës GM interview (Nov 2024: local suppliers adapted fast; buyer view, not logged) |
| monitor.al (allowed_domains) lavanderi biznes Tiranë pronari tregon klientët Airbnb hotelet çarçafë larje | 1 | 0 | 0 | S-046 and rental articles again; no laundry owner indexed (gap 16 stays with the user) |
| monitor.al (allowed_domains) "milionat e biznesit" OR "milionat e tregut" perde OR mobilie OR orendi OR elektroshtëpiake | 1 | 1 | 1.0 | led to the 2022 feature "Informaliteti, thembra e Akilit të e-commerce" → S-081 (Graal); Pinderi (= S-010) and Movida (= S-076) quoted again |
| monitor.al/reporter.al/citizens.al/shqiptarja/lapsi.al (allowed_domains) dyqan online mbylli aktivitetin pronari rrëfen humbje mallra importuar Instagram dështim | 1 | 0 | 0 | S-051 article again; Lapsi.al 2016 "Shitjet on line: biznesi i vështirë" is 404 (rule 12) |
| podcast intervistë sipërmarrëse shqiptare si e nisa biznesin dyqan online gabimet (open web; exploration, rule 43) | 1 | 0 | 0 | DROP: Telegrafi "Think Big", "Rrugëtimi", "Telegrafi për Biznes" and the PM's podcast feature tech, career and big-business guests |
| prishtinainsight.com/kosovotwopointzero.com (allowed_domains) Kosovo entrepreneur imported goods shop closed debts lessons interview owner | 1 | 0 | 0 | S-054/S-055 again; "village shop" and "Malisheva" (COVID) pieces already known |
| forbes.n1info.rs/biznis.rs (allowed_domains) mali biznis tekstil za apartmane posteljina peškiri počela uvoz prve porudžbine iskustvo vlasnica | 1 | 0 | 0 | S-034/S-065 again; Mikos (paint), Spin (Leskovac minimarkets), Global Trade Yu (sewing machines) read: relevance 2, not logged |
| "Fenestra BMT" uvoz tkanina porodična firma (follow-up) | 1 | 0 | 0 | Belgrade fabric importer, ~500m RSD revenue, top textile wholesaler by profit: too big (relevance 2) |
| monitor.al (allowed_domains) dyshekë OR perde OR mbulesa shtrati tregu tregtarët tregojnë importi shitjet ranë | 1 | 0 | 0 | DROP: import statistics and Kosovo mattress exports only |
| monitor.al (allowed_domains) pajisje hotelerie importues furnizon hotelet bregdet administratori tregon sezoni porositë | 1 | 1 | 1.0 | led to the Nov 2025 feature "Turizmi zhgënjen në konsum, kompanive u mbeten produktet stok" → S-082 (Agna Group, relevance 2); Golem hotels cutting prices in 2026 |
| monitor.al (allowed_domains) "pronari" tregon për Monitor si e nisi biznesin me pak kapital importonte nga Turqia | 1 | 0 | 0 | Kosovo top-50 firms (Elkos), Pastrime Silvio (= S-056 article); no small importer |
| telegrafi.com (allowed_domains) "Think Big" OR "Rrugëtimi" OR "Telegrafi për Biznes" e-commerce dyqan online themeluesi | 1 | 0 | 0 | DROP: event promos and a 2010s piece on travel agencies and video shops |
| monitor.al (allowed_domains) dyqanet mbyllen pronarët tregojnë qiraja shitjet ranë 2025 Tiranë | 1 | 0 | 0 | S-077 article again and rent data; no named closure |
| **New for run 13** | | | | |
| monitor.al (allowed_domains) mallra stok magazina mbetën pa shitur sezoni turistik distributorët tregojnë | 1 | 0 | 0 | run 13: S-082 article again, distributor and dairy data; no small seller |
| monitor.al (allowed_domains) pandemia dyqanet kaluan online porositë shpërndarje nga magazina tregtarët tregojnë | 1 | 0 | 0 | run 13: S-080 article again; 2021 NetTrade interview (Pinderi = S-010, rule 41) |
| monitor.al (allowed_domains) Shoqata e Tregtisë Online anëtarët biznese të vogla tregojnë sfidat | 1 | 0 | 0 | DROP: AECA 2022 press statement on arrests, VAT-threshold news; no member quoted |
| **Run 13 (2026-11-27)** | | | | |
| monitor.al (allowed_domains) "Po na mbysin importet" tregtarët prodhuesit tregojnë | 1 | 0 | 0 | DROP: farm-import pieces only |
| Turkish towel supplier order delayed Bayram holiday small shop owner lesson lead time wholesale (open web, en) | 1 | 0 | 0 | DROP (rule 40 again): Faire/Fibre2Fashion listings; supplier FAQs give 2-8 weeks lead time |
| fr: e-commerce Maroc paiement à la livraison taux de retour témoignage vendeur appel de confirmation | 1 | 1 | 1.0 | → S-086 (Consonews/Challenge, Glovo Maroc director; relevance 3, market comment) |
| fr: e-commerçant marocain témoigne colis refusés confirmation téléphonique petit capital | 1 | 0 | 0 | DROP: YouCan confirmation-service marketing (rule 3) |
| monitor/reporter/citizens/faktoje/shqiptarja (allowed_domains) dyqan online mbylli pronarja tregon humbi Instagram porosi të refuzuara | 1 | 1 | 1.0 | gap-1 search (rule 45): no failure, but → S-083 (Citizens.al buyer complaints, Dec 2024); also Citizens 2022 informal-trade piece (unread body) |
| copycats flooded my niche small business owner sales dropped competitors copied (open web, en) | 1 | 0 | 0 | DROP: WSJ counterfeit-ad cases (Bee Cups, Ideam), anonymous Amazon/Square forum posts (gap 30 open) |
| klix.ba/akta.ba/biznisinfo.ba/capital.ba mala firma uvozi iz Turske posteljina peškiri vlasnica | 1 | 0 | 0 | DROP: customs fraud case, Prado BiH promo (imports Turkish goods for ~40 BiH firms), anonymous forum |
| koha/telegrafi/kallxo/ekonomiaonline/indeksonline biznes familjar tekstile importon nga Turqia furnizon hotelet | 1 | 0 | 0 | lead: Kallxo "Brenda fabrikës që prodhon veshje sportive" (S/Sprint began importing Turkish goods, now a maker) |
| monitor.al (allowed_domains) informaliteti tregtarët tregojnë konkurrenca e pandershme tekstile shtëpie dyqan humbi klientët | 1 | 2 | 2.0 | → S-084 (JYSK Albania 2018), S-085 (FPM furniture 2019); both relevance 2 (larger firms) |
| monitor.al (allowed_domains) "Flet" administrator dyqan jorganë çarçafë tekstile shtëpiake cilësi çmim | 1 | 0 | 0 | S-046/S-084/S-085 again; LC Waikiki manager (Oct 2026, big chain, not logged: buyers compare and want value, not the lowest price) |
| nova/n1info/biznis/kurir/021/bizlife online prodavnica pouzećem vraćeni paketi vlasnica iskustvo | 1 | 0 | 0 | DROP: consumer-rule and courier-fee news only |
| JYSK Shqipëri dyqane 2025 rritje shitjet tekstile shtëpie (open web) | 1 | 0 | 0 | fact for S-084: JYSK press release 6 Oct 2026 (6 Albanian stores; takeover 1 Jan 2027) |
| **New for run 14** | | | | |
| citizens.al/reporter.al (allowed_domains) shitëse online Instagram tregon biznesi im porositë klientët sfidat | 1 | 1 | 1.0 | run 14: no seller; read the unread 2022 Citizens piece → S-087 (buyer evidence) |
| kallxo.com (allowed_domains) biznes i vogël nisi me import nga Turqia pronari tregon dyqan | 1 | 0 | 0 | run 14: lead (Orhan Bullaku, Kosovo importer closed after Turkish partners disagreed) but kallxo.com is Cloudflare-blocked and web.archive.org blocked by egress; not logged (rule 47) |
| monitor.al (allowed_domains) small business owner Albania shop importer interview started (English) | 2 | 0 | 0 | DROP: run 14 used twice (also "shop online sales Instagram story"): logged 2018 article, social-business 2014 piece, 2020 large-factory COVID piece; /en/ pages WAF-blocked |
| fr: Médias24/LeDesk/L'Economiste/LeMatin/LaVieEco e-commerçant marocain fondatrice boutique en ligne retours paiement à la livraison | 1 | 0 | 0 | run 14: Oom.ma (2013, outcome unknown) and Cathedis (VC logistics, rule 8); medias24 Cloudflare-blocked; title follow-ups returned summaries only (rule 25) |
| **Run 14 (2026-11-27)** | | | | |
| reporter/citizens/faktoje/exit (allowed_domains) dyqan i vogël pronari tregon mbylli biznesin borxhe qiraja tatimet | 1 | 2 | 2.0 | gap-1 search (rule 45): no closure, but → Faktoje 2019 piece → S-088 (Silvana M.), S-089 (Ina K.) |
| faktoje.al (allowed_domains) tregtare dyqan veshjesh tregon shitjet ranë mbylli dyqanin online Instagram konkurrenca | 1 | 0 | 0 | S-088 article again; Vlorë 2020 COVID market traders and bars (rule 26, not logged) |
| faktoje/citizens/exit (allowed_domains) biznes online shitëse e paregjistruar tregon Instagram porosi korrier pagesë në dorëzim kthimet | 1 | 0 | 0 | logged articles; Exit 2020 Albartizan (nonprofit portal, no outcome) |
| koha/nacionale/insajderi/periskopi/indeksonline biznesi falimentoi pronari rrëfen importonte mallra nga Turqia | 1 | 0 | 0 | DROP: crime and court news; 2018 Kosovo closure statistics (1,619 closed) |
| faktoje/citizens/reporter/exit pronarët e apartamenteve qira ditore Airbnb tregojnë shpenzimet çarçafë pastrim Durrës Sarandë | 1 | 3 | 3.0 | → Reporter.al 2025 → S-090, S-091; Reporter.al 2026 → S-092 (Durrës hosts, buyer evidence) |
| reporter.al (allowed_domains) Gëzim Kabashi Durrës tregtarët dyqanet sezoni turistik shitjet pronari tregon | 1 | 1 | 1.0 | → July 2026 piece → S-093 (Durrës hotels' guest mix); other Kabashi pieces: souvenirs, building works |
| faktoje/reporter/citizens shitësit online regjistrimi NIPT 2026 tregtarja tregon Instagram kupon tatimor | 1 | 0 | 0 | logged Citizens articles; 2017 smuggling piece (gap 27 unanswered) |
| **Run 15 (2026-11-27)** (first four rows were queued in run 14) | | | | |
| reporter.al (allowed_domains) qira ditore Vlorë OR Sarandë OR Ksamil pronarët administratorët tregojnë pastrimi menaxhimi | 1 | 0 | 0 | run 15: only the logged April 2026 article (S-092); Vlorë/Sarandë host reportage not indexed |
| faktoje.al (allowed_domains) "Përtej" biznesi i vogël tregon shpenzimet tatimet dyqani online | 1 | 0 | 0 | run 15: logged S-088 article again; fact found: 2027 fiscal package proposal lowers the VAT threshold to 5m lek (gap 25) |
| reporter.al (allowed_domains) furnitorët e hoteleve Durrës Golem hotelieri tregon furnizimet tekstile pastrimi | 1 | 0 | 0 | run 15: logged 2025 B&B article; 2020 post-earthquake and waste pieces |
| citizens.al/faktoje.al (allowed_domains) mbylli dyqanin tregtarja tregon pse falimentoi | 1 | 3 | 3.0 | run 15 (gap 1 search): Citizens 2020 shock reportage → S-094, S-095 (Myslym Shyri), S-096 (Durrës beach); no closures, all still open; rule 49 |
| reporter/faktoje/citizens (allowed_domains) dyqan online Instagram falimentoi hoqi dorë shitësja tregon porositë kthehen korrieri | 1 | 0 | 0 | run 15: logged Citizens buyer-complaint pieces; Reporter Nov 2026 cash-economy piece not read |
| French: e-commerçant tunisien paiement à la livraison taux de retour colis refusés témoignage | 1 | 1 | 1.0 | run 15: Tunisie Numérique 2025 → S-101 (relevance 3, market comment); Kolonell blogs are vendor content (rule 3) |
| reporter/faktoje/citizens/exit (allowed_domains) Durrës pronarët e apartamenteve sezoni 2026 çmimet qira ditore pastruese | 1 | 1 | 1.0 | run 15: Reporter.al Sept 2026 Lagjja 1 reportage → S-097 |
| monitor.al (allowed_domains) "Flet" administratori shpërndarës furnizon hotelet restorantet klientët e parë | 1 | 1 | 1.0 | run 15: no distributor; Aug 2025 Durrës season feature → S-098 (hotels' market evidence); Gjergji H. Tekstil 2024 again (S-046) |
| Egypt small online store owner closed cash on delivery returns couriers lessons story | 1 | 2 | 2.0 | run 15: The Startup Scene Fincart profile → S-099 (founder's failed flask shop), S-100 (COD payout lag); Egyptian Streets COD-app pieces are vendor PR (rule 3) |
| reporter.al (allowed_domains) Gëzim Kabashi OR reportazh Vlorë Sarandë sezoni turistik 2026 apartamente | 1 | 0 | 0 | DROP (2 Vlorë/Sarandë Reporter queries in run 15 gave 0): ports, Sazan, Zvërnec news |
| reporter/faktoje/citizens (allowed_domains) importon mallra nga Turqia tregtari tregon dyqan tekstile shtëpie Tiranë | 1 | 0 | 0 | DROP: smuggling and trade-deficit news (gap 3/28 stay with the user's suppliers) |
| balkaninsight.com (allowed_domains) Albania small business owner shop struggling online sellers informal | 1 | 1 | 1.0 | run 15: 2019 Shëngjin feature → S-102; 2020 Mitrovica traders piece (anonymous, not logged); new English BIRN source, rule 49 |
| PETKIT dealer small shop experience Balkans OR Greece OR Romania distributor pet store owner interview | 1 | 0 | 0 | DROP (third Petkit query with 0): brand, Faire, eBay pages; gap 9 goes to the user's email to PETKIT |
| reporter/citizens/faktoje (allowed_domains) Tiranë apartamente me qira ditore Airbnb pronarët tregojnë menaxherët pastrimi | 1 | 0 | 0 | run 15: Tirana empty-towers and rent pieces, no hosts; Tirana host reportage not indexed in these sources |
| **New for run 16** | | | | |
| citizens.al (allowed_domains) tregtarët rrëfejnë bizneset Vlorë dyqanet xhiro ra pronari tregon | 1 | 0 | 0 | run 16: Vlorë land/court news and the logged 2020 Durrës and Myslym Shyri pieces |
| balkaninsight.com (allowed_domains) Albania Durres OR Vlora OR Saranda apartments holiday rentals owners feature | 1 | 0 | 0 | DROP (with the run-16 small-shop query, 2 Balkan Insight searches gave 0): 2015-2017 property-price pieces |
| thestartupscene.me OR wamda.com founder failed online store cash on delivery first business lessons | 1 | 1 | 1.0 | run 16: Wamda Nano E-Shop → S-108 (relevance 3); Abwaab founder's failed supermarket is VC/edtech (rule 8) |
| reporter.al (allowed_domains) Durrës Golem sezoni 2026 mbyllet tetor nëntor hotelet apartamentet | 1 | 0 | 0 | run 16: only logged 2025-2026 Durrës pieces (S-090-S-093, S-097); season to mid-October (already in S-097) |
| **Run 16 (2026-11-27)** | | | | |
| citizens/reporter/faktoje (allowed_domains) Shkodër OR Korçë dyqanet tregtarët tregojnë shitjet ranë mbyllën dyqanin pronarja | 1 | 1 | 1.0 | run 16: no Shkodër/Korçë seller, but → Reporter.al 2021 Selitë used-clothing market → S-103 |
| wamda.com (allowed_domains) founder first e-commerce venture failed within months shipping orders not worth it | 1 | 0 | 0 | DROP: VC startups (Wheels Express, Sprii, MyDeal.ma) |
| monitor/reporter/citizens/faktoje nuk e përballoja qiranë mbylla dyqanin tani shes online tregtarja tregon | 1 | 0 | 0 | logged Monitor 2018/2020 surveys and S-103 again; Monitor 2020 piece on closed firms unable to go passive (services only) |
| balkaninsight.com (allowed_domains) Albania small shop owner closed rent online Instagram seller feature | 1 | 0 | 0 | DROP: street-trader fines, crime and tax-raid news |
| wamda.com (allowed_domains) Making ecommerce work in Yemen small online store founder cash on delivery | 1 | 0 | 0 | DROP: platform overviews (Bazzarry, Tamween), no seller outcome |
| forbes.n1info.ba/rs zatvorila online prodavnicu iskustvo mali biznis uvoz propao | 1 | 0 | 0 | S-065/S-066 again (rule 39); Bosnian Forbes gave only chain news |
| thestartupscene.me founder my first business failed Instagram store Egypt inventory lessons | 1 | 2 | 2.0 | run 16: 2015 "5 Egyptian Startup Failures" → S-106 (Hedma, relevance 3), S-107 (Cirqy, relevance 2) |
| citizens/reporter/faktoje/monitor/balkanweb biznes online importues mbylli aktivitetin humbi paratë porositë nga Kina | 1 | 0 | 0 | gap-1 search: Monitor 2021 Valer Pinderi interview (already S-010 person, rule 41) and market pieces |
| reporter/citizens/faktoje tregu Shkozë OR "Kthesa e Kamzës" mallra nga Turqia tregtarja tregon | 1 | 0 | 0 | DROP: Selitë piece again, unrelated news |
| citizens/faktoje/monitor Sarandë Ksamil pronarët e apartamenteve qira ditore tregojnë sezoni pastrimi çarçafë | 1 | 2 | 2.0 | run 16: English index title "Daily rental homes have increased so much that less is being earned" → Albanian slug → S-104, S-105; Sarandë piece 404 |
| **New for run 17** | | | | |
| monitor.al (allowed_domains) English title words: daily rental apartments owners managers earn less Tirana Durres Vlora | 1 | 0 | 0 | run 17: S-104/S-105 and S-057/S-058 articles again; unlogged March 2024 AirDNA piece (Vlorë ~1,163, Tirana ~700, Durrës ~930 euros a month per unit in 2023) is data only, no named people |
| reporter.al (allowed_domains) tregu tregtarët ankohen shitjet qiraja tezga Tiranë Durrës reportazh | 1 | 0 | 0 | run 17: Selitë (S-103) again; 2015-2020 street-vendor and post-earthquake pieces |
| monitor.al (allowed_domains) English title words: small shops close rent high Tirana owners say | 1 | 0 | 0 | DROP (with the two other run-17 Monitor queries): 2020 closure survey again; headline only: shop rents up to 66% since COVID, more rises expected in 2027 |
| **Run 17 (2026-11-28)** (first three rows above were queued in run 16) | | | | |
| citizens/reporter/faktoje/monitor/balkanweb/euronews korrieri pagesa e parave shitësit online vonesa porositë me para në dorë | 1 | 0 | 0 | gap 37: logged 2018/2019 Monitor online-retail pieces; no courier payout schedule (stays with the user) |
| es: cerré mi tienda online pago contra entrega devoluciones emprendedor Colombia/Perú/México (open web) | 1 | 0 | 0 | DROP: Shopify/Tiendanube/Dropi vendor content (rule 3) |
| hr: najam posteljine za apartmane pokrenuo posao iznajmljivači praonica (open web) | 1 | 2 | 2.0 | run 17: Novi list 2019 promo article → S-109 (Pula laundry), S-110 (Pag laundry run by an apartment cleaner); advertorial for Bijeli svijet (rule 51) |
| pl: zamknęłam sklep internetowy dlaczego upadł za pobraniem towar z Chin (open web) | 1 | 0 | 0 | DROP: consumer-fraud and legal pages; Bezprawnik says emotional "closing our family shop" posts are often a Chinese sellers' marketing trick |
| reporter/citizens/faktoje/monitor/balkanweb/euronews/top-channel pastruese apartamente qira ditore Durrës punon për pronarët | 1 | 0 | 0 | gap 35: logged Monitor rental and textile articles only |
| Montenegro Budva apartment owners small business supplies linen cleaning story (open web, en) | 1 | 0 | 0 | DROP: Airbnb/Expedia listings only |
| top-channel/a2news/reportv/euronews/panorama/shqiptarja pronarët e apartamenteve Ksamil Sarandë sezoni 2026 | 1 | 0 | 0 | data only: Top Channel July 2026 says listed prices up over 15% on 2025, Sarandë ~120 euros a night (an expert's figure); no owners quoted |
| kurir/nova/n1info/biznis/021/bizlife iznajmljivači apartmana Zlatibor Kopaonik troškovi posteljina čišćenje | 1 | 1 | 1.0 | run 17: Kurir Biznis Jan 2024 → S-111 (anonymous Zlatibor owner: oversupply, guests take linen) |
| thestartupscene/wamda/magnitt/menabytes founder shut down online store cash on delivery returns couriers | 1 | 0 | 0 | rule 50 quota (1): Accept and VOO (courier-data startup) profiles, GoNabit (VC); no small seller |
| kurir/nova/n1info/telegraf/021/blic izdavanje apartmana vlasnica posteljina peškiri nabavka troškovi | 1 | 0 | 0 | ERROR: blic.rs refused again (rule 25); whole search failed |
| tiranatimes/exit/euronews/albaniandailynews/balkaninsight/invest-in-albania Tirana short-term rental manager interview linen | 1 | 0 | 0 | DROP: market and tax pieces (categorisation certificate, AirDNA occupancy ~59% in Tirana); no operator interviews |
| kurir/nova/n1info/telegraf/021 izdavanje apartmana vlasnica posteljina peškiri nabavka troškovi gosti iskustvo | 1 | 1 | 1.0 | run 17: Forbes Srbija Apr 2024 → S-112 (Belgrade host, business-premises rule); nova.rs piece retelling Croatian hosts' Reddit posts (Pula host nets ~6,500 euros a season, mother cleans) skipped as anonymous retold posts (rule 35); S-111 again |
| citizens/reporter/faktoje/monitor/euronews/top-channel/shqiptarja shitëse online mbylla faqen Instagram humba para mallra nga Turqia | 1 | 0 | 0 | gap-1 search (rule 45): logged Citizens/Monitor pieces; Reporter.al Jan 2026 fake-supplement network (fraud, not a seller story) |
| **New for run 18** | | | | |
| kurir.rs/nova.rs/forbes.n1info.rs (allowed_domains) vlasnici apartmana troškovi čistačica cena po izlasku gosta posteljina pranje | 1 | 0 | 0 | run 18: Kurir pieces on Croatian cleaners' rates (20-30 euros an hour; laundry 3-4 euros/kg), anonymous Facebook-group voices; data only |
| novilist.hr (allowed_domains) agencija za upravljanje apartmanima vlasnik posteljina praonica iznajmljivači | 1 | 2 | 2.0 | run 18: S-113 (Check-in point, Zagreb 2017 news), S-114 (Virtus/Molo Longo, 2021 promo); novilist.hr is accepted |
| kurir.rs/nova.rs/forbes.n1info.rs zatvorio praonicu agenciju za izdavanje apartmana zašto propao | 1 | 0 | 0 | DROP candidate: travel-agency bankruptcies, S-024 and S-111 again |
| kurir.rs/nova.rs gosti odnose peškire posteljinu iz apartmana vlasnici gubitak | 1 | 0 | 0 | DROP candidate: S-111 again, hotel-theft explainers, Airbnb checkout-rule news (hosts may still ask guests to gather towels) |
| **Run 18 (2026-11-28)** (first four rows above were queued in run 17) | | | | |
| reporter/citizens/faktoje/monitor/balkaninsight bujtina Theth Valbonë pronari tregon investimi dhomat sezoni | 1 | 3 | 3.0 | run 18: BIRN 2020 COVID reportage → S-115, S-116; Monitor 2018 Valbonë reportage → S-117; Faktoje 2023 (Bledar Kubani, power cuts only, not logged); new town angle per rule 51(a) |
| reporter/citizens/monitor/faktoje Pogradec OR Korçë apartamente qira ditore pronarët tregojnë | 1 | 0 | 0 | DROP: national rental data (26.3k Airbnb units in 2025, +25.3%; 134m euros); a Pogradec boat renter |
| hr (novilist/slobodnadalmacija/glasistre/dnevnik/index) otvorila praonicu rublja za iznajmljivače | 1 | 0 | 0 | ERROR: slobodnadalmacija.hr refused; whole search failed (rule 52) |
| forbes.n1info.rs/nova.rs/kurir.rs/n1info.rs stan na dan Beograd vlasnik troškovi posteljina čišćenje iskustvo | 1 | 2 | 2.0 | run 18: Kurir 2025 → S-118 (Milena, anecdote, with a cost table incl. linen washing 5,000 RSD a month); Kurir 2023 → S-119 (agency: linen a main cost problem) |
| Ulqin pronarët e apartamenteve sezoni pushuesit nga Kosova (open web, sq) | 1 | 0 | 0 | DROP: Telegrafi tourism-office notices and listings |
| kallxo/koha/prishtinainsight/citizens/reporter dyqan online mbylla biznesin humba paratë mallra nga Kina Kosovë | 1 | 0 | 0 | gap-1 search (rule 45): customs and trade statistics only |
| novilist/index/jutarnji/dnevnik/glasistre agencija za upravljanje apartmanima prestala raditi vlasnici ostali bez novca | 1 | 0 | 0 | ERROR: jutarnji.hr refused (rule 52) |
| reporter/citizens/faktoje/monitor/balkanweb/euronews bujtina Theth Shkodër pronarja tregon si filloi 2024 | 1 | 1 | 1.0 | run 18: Euronews Albania Dec 2025 → S-120 (20+ guesthouses open in winter); balkanweb owner news (fire, blocked road) not logged |
| novilist/index/dnevnik/glasistre propala agencija za upravljanje apartmanima vlasnici nisu dobili novac | 1 | 0 | 0 | DROP: real-estate fraud and fake-host scams; no management-agency closure |
| **New for run 19** | | | | |
| euronews.al/balkanweb.com/reporter.al(/citizens/monitor) bujtinat Kelmend Vermosh Lëpushë pronari tregon sezoni turistët | 1 | 0 | 0 | run 19: S-115's 2020 BIRN article again (Zef Nilaj, Lëpushë, 90% cancellations), 2021 road/travel pieces; DROP candidate |
| reporter/monitor/euronews/citizens/faktoje bujtina mbylli OR falimentoi OR shiti pronari Theth Valbonë Dhërmi Himarë hotel i vogël | 1 | 0 | 0 | run 19 failure search: Valbonë construction and demolition news, permits; DROP candidate |
| reporter/monitor/citizens/faktoje/euronews Berat Gjirokastër bujtina hotel familjar pronari tregon investimi dhomat turistët (variant of the queued Berat/Gjirokastër row) | 1 | 4 | 4.0 | run 19: Monitor Apr 2023 returnees feature → S-122 (Hotel Beratino), S-123 (Voskopojë hotel); BIRN Sept 2021 Gjirokastër piece → S-125, S-126; Euronews Roshnik piece is a video page with no owner text |
| novilist/index/glasistre/dnevnik praonica rublja apartmani iznajmljivači otvorio sezona posteljina | 1 | 0 | 0 | run 19: logged Novi list promo articles, a 2020 Glas Istre Pula laundry opening (promo-style), guest-complaint pieces; DROP candidate |
| **Run 19 (2026-11-28)** (first four rows above were queued in run 18) | | | | |
| euronews/reporter/citizens/monitor/faktoje/shqiptarja biznes i vogël mbylli aktivitetin borxhe importonte mallra pronari rrëfen | 1 | 0 | 0 | gap-1 search (rule 45): logged 2020 Monitor closure survey, 2018 "Bizneset në shitje" (banks, insurers, Sheraton), customs fraud |
| monitor/euronews/reporter/citizens Voskopojë OR Dardhë hotel pronari tregon dimri sezoni investoi kursimet | 1 | 0 | 0 | run 19: the same Monitor returnees article (S-123); Euronews church pieces |
| index/novilist/glasistre/dnevnik/zadarski zatvorila praonicu rublja nema radnika iznajmljivači apartmana gubitak vlasnica | 1 | 1 | 1.0 | run 19: Zadarski list Sept 2024 news → S-121 (Marvin laundry, 17 years; peers close in 2-3 years, serial non-payers, 6 vs 26 workers); zadarskilist.novilist.hr loads with curl |
| kurir/nova/forbes.n1info.rs/biznis/021/novilist/index pokrenula posao posteljina peškiri za hotele i apartmane šivenje mala firma | 1 | 0 | 0 | DROP: Kurir Stil hotel-linen tips and lifestyle pieces |
| monitor/euronews/reporter/citizens/faktoje/balkanweb pronari nxjerr në shitje hotelin e vogël humbje sezoni Durrës OR Sarandë OR Shëngjin OR Velipojë | 1 | 0 | 0 | run 19 failure search: BIRN 2021 demolitions piece (Shëngjin returnee's bar, rule 26), Balkanweb 2015 Durrës season (no named owners); DROP |
| novilist/zadarskilist/index/glasistre/dnevnik opremanje apartmana za iznajmljivanje firma vlasnik posao raste | 1 | 0 | 0 | DROP: furnishing advertorials (Lesnina, Lidl, mattress promo) |
| mk: Охрид сопственици апартмани издавање сезона постелнина трошоци приказна (open web) | 1 | 0 | 0 | DROP: Airbnb listing pages only; Macedonian open web gives no news (rule 53) |
| euronews/reporter/monitor/citizens/balkanweb/faktoje Dhërmi OR Velipojë bujtina familjare pronarja tregon si filloi dhomat turistët e huaj | 1 | 1 | 1.0 | run 19: no Dhërmi/Velipojë owner, but surfaced BIRN Aug 2021 Valbonë chefs piece → S-124 (Arjan Shiqerukaj); Alfred Selimaj (same article, informal guesthouses) not logged under the buyer-evidence cap |
| kurir/nova/forbes.n1info.rs/biznis/021/n1info zatvorio prodavnicu posteljine peškira uvoz iz Turske vlasnik ne isplati se | 1 | 0 | 0 | DROP: Turkish textile factories leaving Serbia (large firms) |
| **New for run 20** | | | | |
| euronews.al/monitor.al/reporter.al/citizens.al Voskopojë Dardhë Korçë hotelet dimri pronarët rezervimet | 1 | 1 | 1.0 | run 20: Euronews Nov 2025 → S-127 (35-room Korçë hotel full from the November holidays to New Year; bookings from October); Voskopojë Dec 2025 piece quotes an unnamed operator (gap 43 data only) |
| reporter/monitor/euronews/citizens/faktoje Përmet Leskovik bujtina agroturizëm pronari tregon investimi | 1 | 0 | 0 | DROP candidate: Monitor agrotourism features (Farma Sotira, no owner text), a 2025 Leskovik fire, grant-scheme news (bujtina grant 50% up to 1.5m lek, from search summary) |
| monitor.al (allowed_domains) të rikthyerit investojnë kursimet bujtinë hotel Shkodër Përmet pronari | 1 | 0 | 0 | DROP candidate: the 2023 returnees feature again (S-122, S-123) |
| zadarskilist.novilist.hr/novilist.hr/glasistre.hr/index.hr mnogi zatvore servis čišćenje apartmana iznajmljivači vlasnik kaže | 1 | 2 | 2.0 | run 20: no closures, but Glas Istre Apr 2023 → S-129 (Ben Fatto, Pula, 350 units, staff-capped), S-130 (San Manda, 12 years); Zadarski list 'sobarice' piece (Oliver, first name) not logged |
| monitor/reporter/citizens/faktoje/euronews lavanteri Tiranë Durrës hotele apartamente pronari tregon | 1 | 0 | 0 | DROP: property-price and rental-data pieces; no Albanian laundry indexed |
| **Run 20 (2026-11-28)** (first five rows above were queued in run 19) | | | | |
| reporter/monitor/euronews/citizens/faktoje/balkanweb Shkodër qendra historike bujtina hotel i vogël pronari tregon si filloi | 1 | 0 | 0 | DROP: Rozafa land dispute, tourist-mood pieces, S-115's article again |
| sidehustleschool.com/failory.com supplier wholesale inventory went wrong lost money lesson episode | 1 | 1 | 1.0 | run 20: ep. 3352 → S-132 (The Acadian, cancelled wholesale fair); ep. 2666 (first-name fashion boutique, stylised) skipped as weak; eps 1973, 2484, 3310 already logged (S-017, S-018, S-011 person) |
| prishtinainsight/kallxo/citizens/reporter/euronews biznes i vogël Kosovë mbylli dyqanin online importonte nga Turqia pronari rrëfen | 1 | 0 | 0 | gap-1 search (rule 45): trade statistics; Kallxo sportswear-maker lead (blocked, rule 47) |
| euronews/reporter/monitor/citizens/balkanweb/top-channel Dardhë Boboshticë Vithkuq bujtina pronari tregon investoi dhomat dimër | 1 | 0 | 0 | DROP: snow and road news, '100 villages' map |
| zadarskilist/novilist/index/glasistre/dnevnik vlasnici apartmana ne plaćaju račune servis pranje rublja čišćenje dugovi | 1 | 1 | 1.0 | run 20: no unpaid-bill story, but surfaced Glas Istre Aug 2024 → S-131 (Blistal, Rijeka); Airbnb Nov 2026 rule pieces (hosts may not ask guests to strip beds; cleaning is the host's job) |
| klix.ba/forbes.n1info.ba/n1info.ba/bljesak.info Mostar Sarajevo apartmani vlasnik iznajmljivanje turisti posteljina čišćenje troškovi priča | 1 | 2 | 2.0 | run 20: Bljesak June 2026 → S-128 (Hit Booker, ~50 of ~100 Mostar pool villas); Klix 2018 → S-133 (Sarajevo host, anecdote); Bljesak 2013 Mostar rentals piece is about students |
| monitor/euronews/reporter/citizens/top-channel/shqiptarja tekstile për hotelet prodhues shqiptar peshqirë çarçafë furnizon hotelet | 1 | 0 | 0 | DROP: S-046's article again, fish and dairy pieces |
| monitor.al Flet administratori kompania furnizon hotelet dhe apartamentet me qira ditore pajisje tekstile | 1 | 0 | 0 | DROP: S-046 and sanitary-ware features again (S-074, S-075); Monitor supplier interviews exhausted for this trade |
| **New for run 21** | | | | |
| bljesak.info/klix.ba/n1info.ba agencija za upravljanje apartmanima vlasnik Mostar OR Sarajevo OR Neum posteljina čišćenje sezona | 1 | 0 | 0 | run 21: Bljesak Apr 2026 'Od dva stana do 500 jedinica' is a promo text (Promotivni tekst) on Hit Booker = S-128's business (from 2 flats in 2018 to ~250 properties / 500+ units in BiH, Croatia, Montenegro); not logged (rules 23, 10); Airbnb no-strip rule and a Bjelašnica cleaner job ad |
| bljesak.info/klix.ba/n1info.ba zatvorio apartmane OR prodao apartman iznajmljivač ne isplati se Mostar Sarajevo | 1 | 0 | 0 | DROP: S-133's article again, Neum register and tax pieces |
| glasistre.hr/novilist.hr/zadarskilist.novilist.hr servis čišćenje apartmana vlasnica otvorila firmu posteljina pranje radnici | 1 | 0 | 0 | DROP: Zadarski list piece is Blistal again (S-131 person); Croatian cleaning-firm seam exhausted |
| monitor/reporter/citizens/euronews kompani pastrimi apartamente Tiranë Durrës mungesë punonjësish pronari | 1 | 2 | 2.0 | run 21: Monitor Dec 2024 'Në hall për pastrim, tarifat arrijnë në 1,000 lekë/orë' → S-134 (Debora S Clean), S-135 (placement agency); closed gap 45 |
| sidehustleschool.com "Failure Friday" trade show OR wholesale OR supplier OR "too much inventory" (harvest 'See also' links) | 1 | 0 | 0 | run 21: eps 3352, 1973, 3310, 2484 logged; 1798 = 3352 rerun; 2015 (Amazon ban), 2162 (maple syrup theft), 2498 not import/wholesale (rule 15); DROP |
| **Run 21 (2026-11-29)** (first five rows above were queued in run 20) | | | | |
| monitor/reporter/citizens/euronews/faktoje korrier pagesa në dorëzim dyqan online para vonohen shitësit ankohen | 1 | 0 | 0 | DROP: gap 37 not indexed; S-051's 2018 article and courier PR (AliExpress parcels) |
| monitor/reporter/citizens/prishtinainsight/euronews/faktoje dyqan online mbylli importonte nga Turqia humbi pronari rrëfen | 1 | 0 | 0 | gap-1 search (rule 45): market pieces only |
| failory.com failed ecommerce store home goods inventory supplier interview | 1 | 0 | 0 | DROP: Ropero, Vivalatina, ToyGaroo logged; Fab, Beardbrand, Combat Flip Flops VC or large |
| cdm.me/rtcg.me/bankar.me vlasnici apartmana Budva Kotor Ulcinj posteljina peškiri pranje troškovi | 1 | 0 | 0 | new country: CdM pages Cloudflare-blocked (2020 Budva owner on costly cleaning; hoteliers on blocked Asian seasonal workers), summary only, not logged (rule 2); gap 48 |
| startupcafe.ro/zf.ro/wall-street.ro afacere lenjerie prosoape pensiuni hoteluri regim hotelier firma | 1 | 1 | 1.0 | new source: StartupCafe 2016 → S-138 (Promar Textil linen rental, relevance 2); other results are host how-tos and ANAF data (22,000+ Romanian hosts, 260m lei 2023-24) |
| reporter/citizens/faktoje/euronews/kosovo2.0/prishtinainsight shitëse Instagram porosi të kthyera korrieri humbje | 1 | 0 | 0 | DROP: fraud and politics news |
| monitor/euronews/reporter/citizens "Debora S Clean" Blerina Gjyriqi pastrim (name snowball) | 1 | 2 | 2.0 | run 21: Monitor Mar 2026 'Në hall për pastrim… kushton më shtrenjtë se në Greqi' → S-136 (Mario Professional Cleaning), S-137 (Silvio); snowball on a named interviewee works on Monitor |
| euronews/reporter/monitor/citizens/faktoje/balkanweb Theth Valbonë bujtina blejnë çarçafë peshqirë Shkodër furnizim | 1 | 0 | 0 | gap 41: logged Alps pieces again; 2021 BIRN cooks piece already logged |
| **Run 22 (2026-11-29)** (first five rows were queued in run 21) | | | | |
| monitor.al Flet drejtuesja kompania e pastrimit hotele qira ditore klientë OR "kompania e pastrimit" tregon për Monitor | 1 | 0 | 0 | run 22: 2018 cleaning-trade feature (AlbPastrim, Silvio) already logged; S-134/S-136 articles again. DROP |
| monitor.al "Në hall për" OR "mungesa e fuqisë punëtore" hotele furnizues tekstile pronari | 1 | 0 | 0 | run 22: only the two logged cleaning pieces; the 'Në hall për' series is exhausted. DROP |
| monitor/citizens pronarët e apartamenteve me qira ditore pastrojnë vetë kosto ndërrimi çarçafët | 1 | 0 | 0 | gap 47: S-134 and S-057 articles again; costs 100-200 euros a month. DROP (gap goes to the user) |
| rtcg.me/bankar.me privatni smještaj vlasnici Budva Ulcinj troškovi čišćenje posteljina | 1 | 1 | 1.0 | run 22: RTCG July 2022 → S-140 (Nebojša Perović, 5 of 18 Budva apartments let); bankar.me Cloudflare-blocked; gap 48 closed |
| startupcafe.ro afacere mică pensiune OR apartamente regim hotelier proprietar a renunțat OR a închis | 1 | 1 | 1.0 | run 22: no closures, but 'Business CheckIn' July 2026 → S-139 (Social Spot, 150+ units from one Sinaia flat) |
| startupcafe/zf/wall-street/hotnews firme închise proprietarul povestește de ce am închis magazin online stoc furnizor | 1 | 0 | 0 | failure list: Mega Image warehouse, Domo chain, IT startup; no small seller. DROP |
| monitor.al furnizuesit e hoteleve pajisje tekstile sezoni porositë pronari tha për Monitor | 1 | 0 | 0 | S-046's 2023 Gjergji H. Tekstil interview again, sanitary-ware feature. DROP |
| Elisabeta Hysi "Gjergji H" tekstil hotele apartamente (name snowball, open web) | 1 | 0 | 0 | registry pages only; name snowballs work only inside monitor.al (rule 56). DROP |
| biznis/nova/n1info/forbes/kurir/021 vlasnik zatvorio firmu uvoznik robe iz Turske dugovi kupci nisu platili | 1 | 0 | 0 | failure list: Turkish textile factories leaving Serbia (large firms). DROP |
| klix/bljesak/n1info.ba agencija za čišćenje apartmana Sarajevo OR Mostar vlasnica posteljina pranje | 1 | 0 | 0 | Hit Booker again (S-128's business, 400+ units per Klix promo) and job ads. DROP; Bosnia exhausted |
| monitor/prishtinainsight/reporter/citizens/faktoje/euronews/K2.0 dyqan online mbylli porositë e kthyera pronarja rrëfen | 1 | 0 | 0 | gap-1 search (rule 45): logged Monitor online-retail and closure-survey features |
| glasistre/novilist/zadarskilist/index/dnevnik praonica rublja apartmani vlasnik posteljina iznajmljivači | 1 | 0 | 0 | Reddit retellings (Rijeka 23,000 euros a year; Pula 6,500 euros) skipped under rule 35/51(e); laundry piece is a promo. DROP |
| kapital/makfax/sdk/fokus/plusinfo Охрид приватно сместување сопственик постелнина набавка | 1 | 0 | 0 | new country via news domains: sdk.mk holiday-occupancy pieces, plusinfo 2020 COVID season; HOTAM head on private beds full at holidays; no owner story |
| startupcafe.ro afacere furnizor lenjerie prosoape pensiuni apartamente regim hotelier antreprenor | 1 | 0 | 0 | Social Spot and Promar Textil again (S-139, S-138) |
| monitor.al importues pajisje hoteliere furnizon hotelet dhe apartamentet me qira ditore | 1 | 0 | 0 | data only: AirDNA June 2026 (31,655 properties, +9.26%; demand +22.6%), into gap 23 |
| **Run 23 (2026-11-29)** (first five rows were queued in run 22) | | | | |
| startupcafe.ro "Business CheckIn" pensiune OR hotel OR HoReCa OR furnizor antreprenori | 1 | 0 | 0 | run 23: a glamping resort and a dental clinic, both in Banca Transilvania's sponsored series; no supplier. DROP |
| rtcg.me iznajmljivači apartmana Budva OR Herceg Novi OR Ulcinj vlasnik kaže sezona 2025 OR 2026 | 1 | 1 | 1.0 | run 23: TVCG Aug 2025 → S-141 (renters' association: professional renters ~85% vs most ≤50-60%) |
| novinite.com OR btvnovinite.bg Bansko OR Sunny Beach apartment owners rental season costs owner says | 1 | 0 | 0 | run 23: price and ski-pass news only; Bansko hotel union says prices flat for years. DROP |
| balkaninsight/prishtinainsight Rugova OR Brezovica guesthouse owner Kosovo tourism investment | 1 | 0 | 0 | run 23: Brezovica legal limbo and villa scandal; no owner. DROP |
| monitor.al (allowed_domains) hotel i vogël Tiranë pronari dhomat çmimi furnizim 2026 tha për Monitor | 1 | 0 | 0 | run 23: hotel-market and TripAdvisor pieces, no named small hotelier. DROP (rule 56(a) used) |
| ekathimerini/keeptalkinggreece Corfu OR Epirus OR Zagori small hotel owner short-term rental costs | 1 | 0 | 0 | REFUSED: ekathimerini.com not accessible; never put it in allowed_domains |
| koha/telegrafi/evropaelire/K2.0/prishtinainsight Rugovë bujtina pronari investoi turistët Pejë | 1 | 0 | 0 | run 23: lead only: Koha 'Rugova without visitors' (Ylber Rudi) is Cloudflare-blocked; gap 50 |
| capital/dnevnik/mediapool/economic/24chasa собственик фалит малък бизнес затвори магазин онлайн внос | 1 | 3 | 3.0 | run 23 failure search: Mediapool Mar 2020 COVID piece → S-143 (flower importer, rel 4), S-144, S-145 (rel 3); mixed, not failures |
| keeptalkinggreece/greekreporter/tovima Corfu OR Epirus short-term rental owners hotel owner costs staff | 1 | 0 | 0 | run 23: rates and regulation news only (Ioannina winter ADR ~71.5 euros). DROP |
| kathimerini.gr/insider/naftemporiki/news247/iefimerida έκλεισε την επιχείρηση ιδιοκτήτης εξηγεί | 1 | 0 | 0 | REFUSED: kathimerini.gr blocked; never put it in allowed_domains |
| startupcafe.ro "Business CheckIn" afacere textile OR lenjerie OR import OR magazin online | 1 | 1 | 1.0 | run 23: → S-146 (Filip Decor, turnkey fit-out incl. curtains, rel 3); series is bank-sponsored (rule 57) |
| rtcg/rtnk/standard.co.me Budva privatni smještaj izdavalac kaže popunjenost 2026 | 1 | 0 | 0 | run 23: S-141's article again and TO Budva data (~120,000 beds; private ~60% vs hotels ~90%). DROP |
| telegrafi/evropaelire/rtklive/indeksonline Rugova bujtinat pa vizitorë Ylber Rudi | 1 | 1 | 1.0 | run 23: no Ylber Rudi, but indeksonline (RTK repost, loads with curl) → S-142 (Agron Rudi, Bogë) |
| capital/dnevnik/mediapool/economic/24chasa/bnr къща за гости собственик сезон разходи спално бельо | 1 | 0 | 0 | run 23: 24chasa owner quotes paywalled, capital.bg Cloudflare; summary facts into gap 51 |
| **Run 24 (2026-11-29)** (first five rows were queued in run 23) | | | | |
| mediapool/dnevnik/bnr хотелиер собственик пране спално бельо разходи сезон персонал | 1 | 0 | 0 | run 24: a hotel-survey cost split (staff 60%, utilities 20%) and an old Sunny Beach laundry-delivery piece; no owner. DROP (second Bulgarian linen-cost search with 0) |
| mediapool.bg малък бизнес собственик затвори фалира магазин внос история | 1 | 0 | 0 | run 24 failure search: only the logged 2020 COVID piece (S-143-S-145) and big-firm bankruptcies. DROP |
| indeksonline/telegrafi bujtina Rugovë Brezovicë pronari turistët dimër investim | 1 | 1 | 1.0 | run 24: no guesthouse owner, but Telegrafi's repost of a REL Jan 2023 report → S-149 (Brezovica snowmobile renter, snowless winter) |
| rtcg.me Udruženje izdavalaca privatnog smještaja Ulcinj OR Herceg Novi OR Kotor predsjednik sezona 2026 | 1 | 0 | 0 | run 24: old association pieces only (Branka Džoganović). DROP; Montenegro is exhausted on rtcg |
| startupcafe.ro proprietar pensiune a închis afacerea cheltuieli lenjerie personal turiști | 1 | 0 | 0 | run 24 failure search: tax guides only. DROP; StartupCafe news has no owner closures |
| bnr/dnevnik/mediapool къща за гости собственик разказва нощувки туристи зима Родопи инвестиция | 1 | 0 | 0 | run 24: old BNR pieces; old-news.bnr.bg fails TLS verification with curl (never bypass). DROP |
| dnevnik/bnr "затвориха" магазин собственичка онлайн търговия разказва загуби наем | 1 | 0 | 0 | run 24 failure search: mall-tenant, Lidl and Temu news; the BNR Temu piece is audio only. DROP |
| telegrafi/indeksonline/kallxo/rtklive Rugovë Bogë bujtina pronari thotë sezoni turistët dhomat plot fundjavë | 1 | 0 | 0 | run 24: S-142's article again; RTK power-cut lead (rtklive.com is Cloudflare-blocked) into gap 50. DROP |
| euronews.al/a2news/top-channel/abcnews/panorama lavanderi Tiranë apartamente Airbnb çarçafë pronari biznes | 1 | 0 | 0 | run 24: no laundry; Top Channel data (lockboxes, July 2026 occupancy; draft e-Albania registration law) into gaps 52-53 and the plan. Top Channel pages read with grep '<p>' |
| evropaelire.org bujtina pronarja tregon turistët e huaj investimi dhomat Kosovë fshat | 1 | 1 | 1.0 | run 24: → S-147 (Bujtina Vitoria, Fishtë, Lezhë, 2024); new source |
| open web: Denizli towels wholesale small business owner started importing bought first order story | 1 | 0 | 0 | run 24: Faire/fibre2fashion listings; the one founder page (loomednola.bigcartel.com/our-story) returns 404, not logged. DROP |
| evropaelire.org u kthye nga emigracioni hapi bujtinë agroturizëm turistët rezervime Booking Shqipëri | 1 | 2 | 2.0 | run 24: → S-148 (Neomalsore, Shala), S-150 (Kukës returnee farmer, near-failure); best query of the run |
| evropaelire.org mbylli biznesin shiste online Instagram humbje tregon Shqipëri Kosovë | 1 | 0 | 0 | run 24 (failure-worded, counted with the 3 above as exploration): Kosovo scam and closure-statistics pieces; no named seller |
| evropaelire.org pronari i dyqanit tregon shitjet ranë qiraja Temu mallra nga Turqia biznes i vogël | 1 | 0 | 0 | run 24: S-150's article again and a 2019 Kosovo statistics piece (one thin shop quote, not logged) |
| **Run-25 queue (results)** | | | | |
| evropaelire.org bujtinë OR agroturizëm pronari u kthye Shkodër OR Pukë OR Dibër OR Përmet OR Kelmend | 1 | 2 | 2.0 | run 25: → S-151 (m-Kanda, Shkodër returnee ice-cream shop), S-152 (shepherd supplying Theth guesthouses); best query of the run (tied) |
| evropaelire.org u kthye investoi biznes zhgënjim mbylli OR hoqi dorë Shqipëri | 1 | 0 | 0 | run 25 failure search: Zvërnec, energy prices and capital-flight news; no named owner. DROP (REL failure wording has given 0 in runs 24-25) |
| evropaelire.org Fishtë OR Zadrimë OR Lezhë agroturizëm bujtina turistët | 1 | 0 | 0 | run 25: only S-147, S-148 again and a Zadrimë pottery workshop and weaving pieces (craft, not logged). DROP |
| evropaelire.org dyqan OR biznes i vogël pronari Prishtinë OR Prizren online shitje konkurrenca | 1 | 0 | 0 | run 25 (run as '... Temu', failure-leaning): 2018-2023 statistics, women's-fair and cash-register-cost pieces; no seller story. DROP |
| top-channel.tv qira ditore pronari apartament menaxher Tiranë OR Durrës tregon 2026 | 1 | 0 | 0 | run 25: crime and seized-asset stories plus the logged July 2026 data piece. DROP; Top Channel gives data, not owners |
| evropaelire.org Përmet turistët bujtina hotel pronari tregon ushqim vendas | 1 | 2 | 2.0 | run 25: no Përmet owner, but the result list gave S-153 (Seven Sisters, Skopje) and S-154 (Kosovo guide on bed shortage) |
| evropaelire.org Theth OR Valbonë bujtina pronarët sezoni furnizimi rruga turistët dimër | 1 | 0 | 0 | run 25: S-152's article and tourism statistics. DROP |
| evropaelire.org punëtori tekstili rrobaqepëse pronarja porositë biznes familjar Shqipëri Kosovë Maqedoni | 1 | 1 | 1.0 | run 25: labour-shortage pieces; → S-155 (Rigga shoes, Pejë) |
| evropaelire.org Rugovë OR Bogë OR Sharr bujtinë pronari turistët shtretër investim Kosovë | 1 | 0 | 0 | run 25: a Jan 2024 Bogë piece with anonymous villa owners (gap 50, not logged) |
| evropaelire.org nisi biznesin online Instagram porositë dërgesa pronarja tregon Shqipëri OR Kosovë OR Maqedoni | 1 | 2 | 2.0 | run 25: → S-156 (Kreshnik Cena, Tirana shoemaker selling via Facebook/Instagram), S-158 (Kosovo online buyers, 2025); best query of the run (tied) |
| evropaelire.org Strugë OR Ohër OR Dibër apartamente turistët pronari sezoni Maqedoni e Veriut shqiptarët | 1 | 1 | 1.0 | run 25: Ohrid/Struga labour pieces; → S-157 (Ulcinj beach leaseholders, Feb 2025) |
| **Run 26 (2026-11-30)** (first six rows were queued in run 25) | | | | |
| (no search) harvest the 'see also' links at the foot of REL articles already read (S-151-S-158 pages), one fetch each | 1 | 1 | 1.0 | run 26: the 8 pages link only 4 other REL articles (crafts, transhumance, an April 2023 North Macedonia online-fraud piece → S-159); REL 'see also' blocks are thin, 1 harvest is enough |
| evropaelire.org zanat punishte artizan porosi online Facebook Instagram pronari tregon | 1 | 2 | 2.0 | run 26: → S-160 (Tradita ime artizanale, Elbasan; guesthouses among buyers), S-161 (Zana e qilimave, Elbasan); best query of the run (tied); craft list also has Gojan pottery, embroidery (not logged) |
| evropaelire.org Ulqin OR Tuz apartamente pronarët sezoni turistët qiradhënësit | 1 | 1 | 1.0 | run 26: beach-tender pieces and the June 2025 season piece → S-163 (Montenegro accommodation VAT 7% → 15%); no apartment owner; Tuz not indexed |
| evropaelire.org rregullat e reja qira ditore OR apartamente turistike pronarët tatim regjistrim | 1 | 0 | 0 | run 26, gap 54: only Ulcinj beach rules and Kosovo foreigner/traffic rules; REL has not covered Albania's short-term-rental rules |
| evropaelire.org bujtinë OR shtëpi pritjeje Deçan OR Junik OR Dragash OR Prizren pronari turistët | 1 | 0 | 0 | run 26: old tourism overview (Deçan/Junik mountains unvisited for lack of roads), Fishtë and Peaks pieces already logged. DROP (Kosovo mountain guesthouses: 0 in runs 24-26 except S-154) |
| evropaelire.org biznes familjar Tetovë OR Gostivar OR Kërçovë pronari tregon shitje | 1 | 1 | 1.0 | run 26: property and politics pieces; the result list gave S-162 (Kosovo rural women's fair, ajvar maker) |
| reporter.al/citizens.al/faktoje.al/evropaelire.org falimentim gjykata biznes i vogël dyqan online mbylli borxhe pronari tregon | 1 | 0 | 0 | run 26 failure search (rule 59(d), court/bankruptcy angle): Reporter.al 2018 VAT-threshold opinion and 2019 INSTAT small-business data (gap 54 context), logged Citizens/Faktoje pieces. DROP: bankruptcies of small Albanian firms are not reported with names |
| evropaelire.org bujtina hotel familjar Elbasan OR Librazhd OR Pogradec pronari furnizim çarçafë peshqirë turistët | 1 | 2 | 2.0 | run 26: no Elbasan guesthouse, but the list gave S-164 (Kosovo energy liberalisation, Cadi Cleaning) and S-167 (Bardha's Cake); tied best |
| evropaelire.org hoteli pronari mungesa e punëtorëve sezoni turistik Shqipëri hotel familjar tregon | 1 | 0 | 0 | run 26: 2023 'Shumë turistë e pak punëtorë' (tour-agency head, hotel association; no seller), Ohrid/Struga labour piece (already seen run 25) |
| evropaelire.org dyqan online Shkup Tetovë porositë Instagram pronarja nisi biznesin | 1 | 1 | 1.0 | run 26: → S-166 (Skopje quilt maker, 2015); calligrapher, used-clothes shops (shop assistant only) not logged |
| evropaelire.org lavanteri pastrim biznes pronari hotele apartamente Kosovë Shqipëri tregon | 1 | 1 | 1.0 | run 26: crime pieces, but the Oct 2022 labour piece → S-165 (Savina Halili, Shkodër cleaning company) |
| evropaelire.org nisi biznesin me pak para kredi mijë euro pronari tregon Kosovë sot punëson | 1 | 0 | 0 | run 26: Bardha's Cake again (found by the Elbasan query), credit-subsidy and interest-rate news |
| **Run 27 (2026-11-30)** (rows 1, 3 and 5 below were queued in run 26; the queued REL VAT row was replaced by an open-web search) | | | | |
| evropaelire.org rrobaqepëse OR tekstil OR çarçafë OR peshqirë prodhim punishte Shqipëri Kosovë porosi hotele | 1 | 1 | 1.0 | run 27: → S-168 (Bujar Hajdini, Prishtina textile firm, 20 sewing jobs unfilled, 2022); rest logged or off-topic |
| evropaelire.org mërgimtarët blejnë OR porosisin apartament Durrës OR Shëngjin pajisje verë | 0 | 0 | – | not used as written; replaced by the open-web and REL Kosovar rows below |
| evropaelire.org Shkodër OR Lezhë OR Velipojë sipërmarrëse e re biznes pastrimi OR shërbime turistët | 1 | 0 | 0 | run 27: only logged S-147, S-151, S-165 pieces and a Shëngjin fire report |
| evropaelire.org TVSH akomodim OR taksa turistike hotelet bujtinat Shqipëri 2026 pronarët | 0 | 0 | – | not used; open-web VAT row below instead |
| evropaelire.org panair gratë prodhuese shitje online Kosovë Maqedoni 2025 | 1 | 0 | 0 | run 27: Aug 2026 Prishtina 'Gratë në Biznes' fair is a video with no named sellers; women-owned-business registry piece (no seller) |
| monitor.al bizneset mbyllën aktivitetin 2025 çregjistruan pronari tregon dyqan (failure, rule 60(d)) | 1 | 0 | 0 | run 27: logged 2020 survey (S-037) and 2025 aggregate data (Tirana +2,714 firms; 19 municipalities shrank); no named 2025 closure |
| (open web) mërgimtarët blejnë apartamente Durrës Shëngjin mobilim pajisje pronarët verë qira (gap 56) | 1 | 0 | 0 | run 27: Airbnb listings, a Shëngjin developer advert, Shqiptarja on Polish/Czech/Italian buyers in Durrës (undated); no seller |
| (open web) TVSH 6% akomodimi hotelet bujtinat pronarët ankohen taksa turistike 2026 Shqipëri (gap 54) | 1 | 0 | 0 | run 27: data only: tax office 2026 tourism plan targets hotels/guesthouses on the 6% rate; draft 6% to 10% from 2027 (already in albania-market-context) |
| balkaninsight.com Albania small business owner guesthouse apartment rentals 2025 2026 | 1 | 0 | 0 | run 27: tag pages, overtourism call-out, resort and coast pieces |
| euronews.al hotel pronari sezoni 2025 bilanci rezervime fundviti | 1 | 2 | 2.0 | run 27: → S-169 (Durrës season April-October, diaspora -20%), S-170 (Pogradec hotels, autumn groups); Voskopojë and Korçë pieces older or logged |
| citizens.al 2025 biznes i vogël pronari tregon dyqan Tiranë qira rritje mbyllje | 1 | 0 | 0 | run 27: public-space and tower pieces; logged 2020 piece |
| evropaelire.org lavanteri OR pastrim kimik OR rroba hotelesh biznes familjar punëtorë Kosovë Shqipëri pronari | 1 | 0 | 0 | run 27: labour-migration pieces; S-165 and S-164 articles again |
| euronews.al bujtina pronari Gjirokastër OR Berat OR Përmet sezoni dimëror turistët rezervime 2025 | 1 | 1 | 1.0 | run 27: → S-171 (Gjirokastër 80% booked Sep-Oct 2025; guesthouses beat hotels); Berat/Përmet not covered |
| evropaelire.org sipërmarrëse e re hapi dyqanin online porositë dërgesa Kosovë Shqipëri 2024 2025 | 1 | 0 | 0 | run 27: online-purchase data pieces and a July 2026 MerrJep phishing piece (anonymous seller; not logged) |
| (open web) "cash on delivery" small online shop owner Moldova OR Georgia OR Armenia started import interview | 1 | 0 | 0 | run 27: courier and SaaS guides only; no founder |
| (open web) shitëse online Instagram Shqipëri rrëfen porositë refuzohen korrieri paraja në dorëzim | 1 | 0 | 0 | run 27: Telegrafi reposts of logged REL buyer pieces |
| euronews.al tekstile shtëpiake çarçafë peshqirë dyqan pronari import Turqi çmimet shitjet | 1 | 0 | 0 | run 27: crime and category pages only |
| euronews.al bujtinat Theth Valbonë Lepushë pronarët investojnë dhoma të reja sezoni 2026 | 1 | 1 | 1.0 | run 27: → S-172 (Theth guesthouse demolished, July 2025); rule news: law 83/2026 summer construction freeze, Paketa e Maleve legalises only old buildings |
| evropaelire.org kosovarët apartamente Shëngjin OR Durrës blejnë pushime verore pronarë qira (gap 56) | 1 | 0 | 0 | run 27: 2024 prices piece (a Kosovar tourist), Nov 2025 capital-flight piece: Uni Projekt (Fitim Bacaliu) builds in Shëngjin/Lezhë, up to 4m euros a year (large firm; gap 56 data, not logged) |
| evropaelire.org fabrikë tekstili Kosovë OR Shqipëri pronari çarçafë jorganë prodhim vendor tregu import | 1 | 0 | 0 | run 27: Made-in-Kosova barcode piece, S-166 again |
| **New for run 28** | | | | |
| euronews.al Sarandë OR Vlorë OR Ksamil apartamente pronarët sezoni 2025 OR 2026 rezervime vjeshtë | 1 | 0 | 0 | run 28: Sarandë operators' head Arben Çipa (Sept 2024: September rivals August; data to gap 59); crime/seizure pages |
| euronews.al Berat OR Përmet OR Korçë bujtina hotel pronari tetor nëntor 2025 turistët e huaj | 1 | 2 | 2.0 | run 28: → S-173 (Korçë hotel, Anila Kapurani; /en/ page), S-174 (Përmet guesthouse, Altin Kola); Berat 2023 castle piece (restaurant, not logged), Berat 2022 official |
| euronews.al Valbonë OR Theth legalizim Paketa e Maleve bujtinat pronarët leje 2026 (+shqiptarja.com) | 1 | 0 | 0 | run 28: PM statements (about 300 properties legalised, about 40 demolished, as reported in search results); no owner |
| euronews.al Shëngjin OR Lezhë pallate të reja apartamente blerës kosovarë diaspora 2025 (+shqiptarja.com) | 1 | 0 | 0 | run 28: building-safety and price news; gap 56 handed to user's calls |
| euronews.al biznes i vogël mbyll dyqanin pronari tregon 2025 OR 2026 qiraja taksat | 1 | 1 | 1.0 | run 28: → S-177 (Skopje Çarshia clothing shop after the 2020 lockdown; mixed, not failure); otherwise tax-policy news (18,000-firm VAT claim, Nov 2026) |
| **Run 28 (2026-11-30)** (the five rows above were queued in run 27) | | | | |
| euronews.al Velipojë Shëngjin pushues sezoni 2025 pronarët e hoteleve apartamenteve ankohen | 1 | 0 | 0 | run 28: a journalist on flat euro prices (cheaper in lek), beach caps, fires; no owner |
| euronews.al Airbnb pronarët apartamenteve Tiranë Durrës qira ditore 2026 rregullat e reja regjistrim | 1 | 0 | 0 | run 28: data only: Golem AirDNA piece (11 Jun 2026; +34% listings), DIVA income-tax notice, 20-euro bed-tax report, Durrës agent Florjan Tahiri (Mar 2025) |
| euronews.al Vlorë Himarë Dhërmi hotelet bilanci sezoni 2026 pronarët turistët e huaj tetor | 1 | 0 | 0 | run 28: beach and fire news; journalist pieces; no owner |
| evropaelire.org Ohër Strugë Tetovë pronarët e hoteleve apartamenteve sezoni biznes familjar | 1 | 0 | 0 | run 28: Ohrid hotel association pieces (2021-2023: labour shortage, 30% empty at New Year); association heads, not logged |
| euronews.al/en young Albanian entrepreneur started small business online shop | 1 | 0 | 0 | run 28: startups, scams, agribusiness; drop |
| euronews.al OR abcnews.al OR tvklan.al Gjirokastër Berat bujtina pronarja rrëfen si e nisi biznesin | 1 | 2 | 2.0 | run 28: → S-175 (Gjirokastër hoteliers, staff), S-176 (Gjirokastër informal guesthouses, ABC News 2023); Mirditë 2019 guesthouse piece (Kol Marku; relevance 3, not logged) |
| evropaelire.org shitëse online Kosovë porositë e refuzuara pagesa në dorëzim | 1 | 0 | 0 | run 28: buyer-protection and scam pieces; drop (COD seller numbers are not in REL) |
| forbes.n1info.rs/biznis.rs/nova.rs uvoznik posteljine peškira iz Turske mali biznis | 1 | 0 | 0 | run 28: lifestyle and Reddit-retold pieces (rule 35); drop |
| euronews.al/abcnews.al Temu tregtarët dyqanet ankohen shitjet ranë | 1 | 0 | 0 | run 28: EU Temu probe, arrests; drop |
| **New for run 29** | | | | |
| abcnews.al Korçë OR Pogradec OR Përmet bujtina hotel administratori turistët e huaj sezoni | 1 | 0 | 0 | run 29: travel-magazine reposts, a 2020 COVID reportage with no owner (video only), Pogradec mayor; drop |
| abcnews.al Durrës OR Golem apartamente qira ditore pronarët administratori pallatit | 1 | 0 | 0 | run 29: police news on rented flats; a Golem price piece (Monitor data); drop |
| euronews.al OR abcnews.al Gjirokastër OR Berat hotelieri punonjës sezonal trajnim dhoma | 0 | 0 | – | gap 60: run 30 used a reworded version (row below; S-193); retire |
| euronews.al/en hotel administrator foreign tourists agencies booked Korçë OR Pogradec OR Berat OR Gjirokastër | 1 | 2 | 2.0 | run 29: → S-184 (Pogradec operators Gazi/Tasellari, Oct 2024), S-185 (Korçë administrator Koçibelli, Mar 2025); also S-173's /en/ page again |
| abcnews.al biznes mbyllet pronari tregon dyqan qiraja 2025 OR 2026 | 1 | 0 | 0 | run 29: bombings of rented premises, a 2019 footballer's rent story, a 2021 rent-index piece; drop |
| euronews.al/abcnews.al/shqiptarja.com/tvklan.al/a2news.com furnizues tekstile për hotele biznes familjar pronari peshqirë çarçafë | 1 | 0 | 0 | run 29: textile-export and COVID-list news; drop |
| telegrafi/indeksonline/kosovaonline/nacionale/periskopi Kosovë importues mallra nga Turqia pronari rrëfen furnizon hotelet | 1 | 0 | 0 | run 29: trade statistics, a TİM B2B meeting in Prishtina; drop |
| (open web, Spanish) emprendedora empezó vendiendo sábanas y toallas a hoteles y Airbnb pequeño capital historia | 1 | 2 | 2.0 | run 29: → S-178 (Limalinen, Peru), S-183 (Sábanas hechas en casa, Paraguay); a US-based Honduran cleaner/host (relevance 2, skipped) |
| euronews.al/abcnews.al Shkodër bujtina hotel pronari sezoni 2025 turistët e huaj rezervime tetor | 1 | 0 | 0 | run 29: tourist vox-pops and INSTAT Oct 2025 data (hotel occupancy 31.6%; to gap 59) |
| infomercado.pe emprendimiento blancos sábanas toallas para hoteles empezó proveedor | 1 | 0 | 0 | run 29: Limalinen again, a chocolate maker's failed 2017 sheets detour (no reason given; not logged) |
| infomercado.pe emprendimiento quebró cerró perdí todo error stock lecciones historia | 1 | 2 | 2.0 | run 29: → S-181 (Ezzeta), S-182 (Zapatillas Vera); Mily Spa (wholesaler 'quebró', no reason, rule 26), Romawi (vet), AArmyGym, Condiactor not logged |
| euronews.al/abcnews.al/tvklan.al/shqiptarja.com vajza nisi biznesin online shet në Instagram me porosi rrëfen | 1 | 0 | 0 | run 29: scam and crime news; drop |
| (open web) Tbilisi small business owner imported goods from Turkey shop closed OR struggling story interview | 1 | 2 | 2.0 | run 29: → S-179 (Svaneti village shop, Georgia Today), S-180 (Prospero's Books); jam-news.net Russian tags and dfwatch garment piece (data) |
| georgiatoday.ge Svaneti guest house owner Mestia season business story family guesthouse | 1 | 0 | 0 | run 29: Hanmer columns (Iskari guesthouse, Mestia 'A Likely Gamble' on gtarchive) as leads; not read this run |
| **New for run 30** | | | | |
| infomercado.pe emprendimiento importó mercadería China OR Turquía primer pedido perdió OR fracasó | 1 | 3 | 3.0 | run 30: → S-186 (Joanis, two pre-sold containers lost), S-187 (Lab Nutrition), S-188 (Ikupesa); Platanitos (70-shop chain, relevance 2), El Chupeton, La Fidelia not logged |
| infomercado.pe proveedor de hoteles hostales lencería hotelera amenities emprendimiento | 1 | 0 | 0 | run 30: hotel chains and a Cusco luxury-supplies firm (Artisano, not read), Wynwood House (Lima flat manager, lead); no linen supplier on Infomercado; drop |
| georgiatoday.ge guesthouse Svaneti OR Kazbegi owner credit OR loan OR closed winter supplies | 1 | 0 | 0 | run 30: only Hanmer's Etseri columns (S-179's family); drop |
| gtarchive.georgiatoday.ge "A Likely Gamble" Mestia guesthouse hotel competition | 1 | 0 | 0 | run 30: open web returned Mestia booking listings only; drop |
| euronews.al Korçë OR Pogradec OR Gjirokastër hotel owner manager bookings 2026 agencies | 1 | 1 | 1.0 | run 30: → S-192 (Pogradec-Librazhd road blockage, Mar 2026); Korçë year-end 'fully booked' pieces (Nov 2025, data for L-047) |
| euronews.al/abcnews.al Gjirokastër OR Berat hotelieri punonjës sezonal mungesa stafi dhoma pronari | 1 | 1 | 1.0 | run 30: → S-193 (Gjirokastër family business, Mar 2025); Bineri informality piece (Jun 2025, Bineri already logged); gap 60 |
| (open web, Albanian) Korçë OR Shkodër dyqan pajisje hoteliere furnizon hotelet pronari biznes familjar tregon | 1 | 0 | 0 | run 30: hotel-for-sale listings and registry PDFs; drop |
| georgiatoday.ge/jam-news.net/oc-media.org Georgia small business closed debt customers did not pay village guesthouse supplier | 1 | 0 | 0 | run 30: politics and consumer-authority news; drop |
| lanacion.com.py/infomercado.pe/larepublica.pe emprendedor importaba de China cerró deudas mercadería no se vendió | 1 | 0 | 0 | run 30: Maczanita (Apple-repair chain, relevance 2, not logged), Gamarra import data, extortion news; drop |
| (open web, Spanish) emprendimiento ropa de cama blancos para Airbnb y hoteles poco capital proveedor anfitriones historia | 1 | 2 | 2.0 | run 30: → S-190 (BuenBNB, Infomercado), S-191 (Tu Blanco, Caras/Perfil); Forbes Argentina lifestyle brand not read |
| (open web, Albanian) dyqan tekstile shtëpie perde çarçafë pronari rrëfen hotele apartamente Durrës OR Elbasan OR Prizren | 1 | 0 | 0 | run 30: Zara Home product pages only; drop |
| (open web, Spanish) emprendedora tienda online contraentrega devoluciones pedidos rechazados perdió dinero Colombia | 1 | 0 | 0 | run 30: dropshipping-coach blogs (rule 3 holds in Spanish); drop |
| (open web, French) fournisseur linge de maison riads hôtels Marrakech a commencé petit capital | 1 | 0 | 0 | run 30: telecontact/kerix directory entries (Pretty Linge, Le Blanc de Guéliz); no founder story; drop |
| infomercado.pe representación exclusiva marca extranjera distribuidor empezó poco capital | 1 | 1 | 1.0 | run 30: → S-189 (Campo Grande); Novaleé (group-import service, rule 23 offer, not logged), Yolu and Beauty Secrets leads |
| **New for run 31** | | | | |
| infomercado.pe perdí contenedor OR mercadería importación proveedor estafa primera importación emprendedora | 1 | 1 | 1.0 | run 31 (worded 'perdí mi primera importación proveedor me estafó emprendedora'): → S-195 (VitaJuice); Joanis again (S-186), Jarusa lead (logged via a later query), Dulce Alpaca (customs certificates, staff betrayal; chain, not logged) |
| infomercado.pe dependía de pocos clientes OR un solo cliente quebró emprendimiento distribuidor | 1 | 1 | 1.0 | run 31: → S-194 (Romawi; seen in run 29, logged now for its stated cause); Mily Spa again (no cause, rule 26); no second L-053 case |
| infomercado.pe Wynwood House OR administra departamentos Airbnb amoblados Lima propietarios | 1 | 1 | 1.0 | run 31: → S-196 (Wynwood House, relevance 2; finances owners' furniture); BuenBNB again (S-190); retire |
| (open web, Spanish) distribuidora blancos hoteleros empezó importando toallas Turquía OR Pakistán emprendedor historia | 1 | 0 | 0 | run 31: Mexican maker directories (revistaequipar, cosmos.com.mx, Solá Textil history: a maker, not an importer); one more use with a named firm, then drop |
| euronews.al bllokim rruge OR rruga e mbyllur Korçë OR Përmet OR Theth turizmi anulime bujtina | 1 | 0 | 0 | run 31: data only for gap 66 (Theth road rockfalls 3 Nov 2023 and floods 13 Nov 2026; Korçë petition 27 Feb 2026 on transport and goods prices); the Bilo/Koçollari piece on another URL repeats S-192 (not logged); retire |
| **New in run 31 (used)** | | | | |
| euronews.al Përmet OR Berat OR Shkodër bujtina hotel pronari sezoni dimëror 2026 rezervime turistë të huaj | 1 | 0 | 0 | run 31: /en/ INSTAT and old Berat/Shkodër features only; inland buyer seam thinning; drop |
| (open web, Serbian/Croatian) firma izgubila glavnog kupca zatvorila mali biznis dobavljač hotela ispovest vlasnika | 1 | 2 | 2.0 | run 31: → S-197 (Šibenik wholesaler), S-198 (Velika Gorica cleaning firm) from one Dnevnik.hr piece; biznis.rs consultant piece on one big client (rule 3); Kurir 'uložio 50.000 evra' already logged |
| (open web, Spanish) emprendedora cerró su tienda de sábanas y toallas por qué fracasó lecciones importación | 1 | 1 | 1.0 | run 31: → S-201 (Primicias, Quito refill shop beaten by an informal VAT-free truck); Marco Sánchez in the same piece not logged (same URL); Expansión/Modaes/elfinancierocr leads not read |
| (open web, Albanian) panairi HORECA Tirana furnizues tekstile hoteliere firma shqiptare pronari tregon klientët hotelet | 1 | 0 | 0 | run 31: fair listings (HORECA Albania, Feb-Mar), Telegrafi HO.RE.CA Kosovë 2026 exhibitor list (ARTATEX Group lead); drop |
| (open web, Albanian) Artatex Kosovë tekstil hotele peshqirë çarçafë kompania themeluesi | 1 | 0 | 0 | run 31: Arta Tex makes gloves, hats and scarves (directory), not hotel linen; drop |
| (open web, Turkish) otel tekstili toptancı küçük başladı Arnavutluk Kosova ihracat havlu nevresim hikayesi girişimci | 1 | 0 | 0 | run 31: Turkish trade-ministry reports and the Florjan-V USAID text again; drop |
| (open web, Spanish) emprendedor importador perdió dinero mercadería retenida aduana cerró negocio Perú OR Ecuador OR Bolivia | 1 | 0 | 0 | run 31: SUNAT/La Cámara guidance and fraud news; no founder; drop |
| (open web, Spanish) emprendimiento lavandería ropa de cama para Airbnb y hostales anfitriones Cusco OR Arequipa OR Lima | 1 | 1 | 1.0 | run 31: → S-202 (Panaka Hotel, Cusco, Infomercado); otherwise Airbnb listing pages |
| (open web, Croatian) Glas poduzetnika svjedočanstvo zatvorio firmu uvoznik mali poduzetnik roba carina inspekcija | 1 | 1 | 1.0 | run 31: → S-199 (Zagreb liquidation, TCN #11); surfaced the TCN 'Beware the Croatian Inspector' series (#1-#12+) |
| infomercado.pe importa desde China emprendedora tienda de ropa de cama toallas mayorista empezó con poco capital | 1 | 1 | 1.0 | run 31: → S-203 (Jarusa); Sifrah (86 shops, relevance 2), ASPEM (association, rule 23), Michell (large) not logged |
| (open web, Croatian) vlasnik apartmana posteljina ručnici dobavljač mali obrt pranje rublja za iznajmljivače Split OR Zadar OR Dubrovnik 2026 | 1 | 0 | 0 | run 31: Airbnb listing pages, emajstor directory, Novi list advertorial (rule 51); drop |
| total-croatia-news.com "Beware the Croatian Inspector" apartment renter OR wholesaler OR import shop closed | 1 | 1 | 1.0 | run 31: → S-200 (#10 sponge importer); parts #2, #5-#9, #12 not yet read (bar, tent stand, others) |
| (open web, Spanish) importador emprendedor textil hogar edredones cortinas toallas Gamarra empezó importando poco capital historia | 1 | 1 | 1.0 | run 31: → S-204 (Textiles Blankita, Infomercado); La República Gamarra TikTok sellers (Jan 2026) and Wayi Jeans (Trome) leads |
| **New for run 32** | | | | |
| total-croatia-news.com Beware the Croatian Inspector parts 2, 5-9, 12 (read each page once; log only closures or losses with a stated cause) | 1 | 2 | 2.0 | run 32: tag pages listed parts 1-13; read 2-9, 12, 13 → S-207 (#9 stand trader fined), S-208 (#12 Krapina premises sealed); the rest are labour/transport disputes with no loss; series exhausted, retire |
| (open web or euronews.al/monitor.al, Albanian) gjobë etiketë mallra importi OR kupon tatimor dyqan pronari tregon sekuestruan mallin | 1 | 0 | 0 | run 32: data for gap 67 only (Albanian 50,000-lek labelling fine via shqiptarja; Kosovo court record on an unlabelled-goods fine, Cloudflare-blocked); no named owner; retire (gap 67 goes to the accountant) |
| infomercado.pe proveedor de hoteles OR distribuidor perdió su principal cliente quebró volvió a empezar | 1 | 0 | 0 | run 32: Colombian/Peruvian hotel-sector news only; drop |
| larepublica.pe emprendedoras de Gamarra ventas TikTok importan telas OR textiles hogar | 1 | 2 | 2.0 | run 32: → S-210 (Katia Canaza, La República Jan 2026) and S-209 (Rudda's House, Trome, in the same result list); clothing, relevance 3 |
| (open web, Croatian) Glas poduzetnika iznajmljivač apartmana kazna inspekcija zatvorio OR odustao od iznajmljivanja | 1 | 1 | 1.0 | run 32: → S-211 (Novi list, Jul 2026: building-consent law pushes Rijeka/Split hosts to sell or go long-term; market evidence); inspectorate data (149 illegal rentals in 1,656 checks, as reported in search results) |
| **New in run 32 (used)** | | | | |
| infomercado.pe emprendedor importa toallas sábanas hoteles distribuidor empezó | 1 | 0 | 0 | run 32: retail listings and the logged Textiles Blankita (S-204); drop |
| infomercado.pe "perdí" importación primera vez lección emprendedor mercadería no se vendió | 1 | 0 | 0 | run 32: masterclass and directory pages; Infomercado domain queries 0 from 3 this run; drop |
| (open web, Serbian) uvozio peškire posteljinu iz Turske mali biznis isporuka hotelima apartmanima priča vlasnika | 1 | 0 | 0 | run 32: EEN supplier ads, Trendyol and Halo oglasi listings; drop |
| (open web, Romanian) "am închis" firma import textile lenjerii hoteluri pensiuni povestea antreprenor pierderi | 1 | 1 | 1.0 | run 32: no Romanian story, but the summary named AmourLinen's marketplace loss → snowball → S-205 |
| (open web, English) AmourLinen lost 30,000 euros marketplaces bankrupt (snowball) | 1 | 1 | 1.0 | run 32: → S-205 via a LinkedIn activity page; the post URL loads with curl (datePublished JSON); retire |
| (open web, Spanish) emprendedor Ecuador OR Bolivia OR Colombia proveedor de lencería hotelera hostales empezó con poco capital historia cerró | 1 | 0 | 0 | run 32: Primicias pieces already logged (S-201), Lemaler (clothing maker, not logged), a Primicias branded piece (rule 23); drop |
| biznis.rs hotelski tekstil posteljina peškiri mala firma počeli apartmani hoteli vlasnica priča | 1 | 0 | 0 | run 32: leads only (Liteks M hotel programme, Sandra Nikolić interview; Betex Plus); the 'firme-u-fokusu' page is promotional (rule 23) |
| (open web, Polish) pościel ręczniki dla apartamentów i hoteli mała firma historia właścicielka zaczynała od straciła klienta | 1 | 1 | 1.0 | run 32: → S-206 (Świat Lnu, Forbes Polska 2024: lost IKEA, now 500+ clients); Zakopane apartment-owner piece (Forbes) not read |
| (open web, English) small linen supplier lost biggest hotel client went under owner story Balkans OR Greece OR Cyprus OR Malta | 1 | 1 | 1.0 | run 32: → S-212 (Tasneens Linen, South Africa, company page); UK/NZ laundry news, Rentokil exit (large) |
| (open web, Romanian) afacere lenjerie hotelieră prosoape pensiuni Airbnb a pornit cu economii primul client povestea | 1 | 0 | 0 | run 32: Promar Textil again (S-138, other URL form), 24Linen Brașov (service offer), Pro TV/Antena 3 paid content (rule 23); drop |
| (open web, Spanish) emprendedora importa ropa de cama toallas para Airbnb y hoteles empezó con poco capital primer pedido historia Colombia OR México OR Chile | 1 | 0 | 0 | run 32: Limalinen again (S-178, Gestión version), sourcing guides, Holded's Parachute piece (US, large); drop |
| **New for run 33** | | | | |
| biznis.rs Sandra Nikolić Liteks M hotelski program dobavljač hotela (read the /vesti/ interview, not 'firme-u-fokusu') | 1 | 0 | 0 | run 33: the Dec 2023 interview is about a Belgrade synthetic-filling maker (pillows for megamarkets), no hotel programme; lead closed, retire |
| (open web, Polish) "straciliśmy" klient zbankrutował nie zapłacił mała firma tekstylia pościel ręczniki hotele | 1 | 0 | 0 | run 33: debt-collection guides only; drop |
| (open web, English) founder "we lost" marketplace OR wholesaler OR distributor bankrupt bedding OR towels OR home textile small brand | 1 | 2 | 2.0 | run 33: → S-215 (Teak, Business of Home) and the Jane.com lead → S-216 (NBC); AmourLinen (S-205) again |
| (open web, Serbian/Croatian) kupac bankrotirao nije platio mala firma tekstil hoteli priča vlasnika | 1 | 0 | 0 | run 33: Novosti/b92 payment-risk explainers, Home Plus bankruptcy (consumers); drop |
| forbes.pl pościel hotelowa OR ręczniki firma rodzinna klienci hotele apartamenty | 1 | 0 | 0 | run 33: Emkap 1926 (Poznań duvets, retail), Forbes.cz Polstrin (furniture maker's hotel showroom); not logged; drop |
| (Albanian, data) projektligji turizmit regjistrim e-Albania apartamente qira ditore pëlqimi bashkëpronarëve 2026 | 1 | 0 | 0 | run 33: data for gap 69 (July 2026 draft amending Law 93/2015; no consent rule; Law 55/2025 covers shared spaces); retire |
| **New in run 33 (used)** | | | | |
| (open web, Croatian/Serbian) Forbes Hrvatska OR Lider.media mala tvrtka posteljina ručnici za apartmane i hotele vlasnica počela | 1 | 0 | 0 | run 33: directories, Electrolux pages, Stefan Arilje directory ad; drop |
| (open web, Serbian) Forbes Srbija firma oprema za apartmane i hotele posteljina vlasnik počeo od nule | 1 | 0 | 0 | run 33: biznis.rs furniture and Spa Lux M (Novi Sad host; buyer, not read); drop |
| novilist.hr tvrtka opremanje apartmana iznajmljivači posteljina ručnici poduzetnik | 1 | 0 | 0 | run 33: Lesnina, Emmezeta, Mima advertorials (rule 51); drop |
| (open web, Spanish) emprendedor "distribuidor" quebró y no me pagó perdí mercadería importada historia pyme | 1 | 0 | 0 | run 33: Argentine macro pieces; iProfesional shoe-brand and home-goods concurso leads (larger firms, not read); drop |
| infomercado.pe emprendedor importa productos hoteles Airbnb primer contenedor aprendió | 1 | 0 | 0 | run 33: Importa con Cathe (import coach, rule 3), masterclass pages; Infomercado stops (rule 66(a)) |
| (open web, Serbian) firma za čišćenje i posteljinu za apartmane Beograd Novi Sad vlasnik iskustvo biznis.rs | 1 | 1 | 1.0 | run 33: result list surfaced Kurir Biznis's Rijeka cleaner → S-213 (relevance 4) |
| biznis.kurir.rs posteljina peškiri apartmani hoteli otvorila firmu priča | 1 | 0 | 0 | run 33: no Kurir result; Merla (siol.net advertorial), Bohéme Collection (cc.cz 'Native'), Brno duvet maker; drop |
| Kurir biznis servis za čišćenje apartmana Airbnb vlasnica prvi klijent agencija iskustvo zatvorila | 1 | 0 | 0 | run 33: Airbnb help pages and a Kurir note on Airbnb's 20 Nov rule (guests paying a cleaning fee no longer strip beds); drop |
| (open web, English) "Jane.com" seller owed money small business closed after marketplace shutdown home decor | 1 | 0 | 0 | run 33: retellings of the NBC piece (S-216); retire |
| biznis.kurir.rs iznajmljivači apartmana dobavljač posteljine pranje rublja servis Rijeka Split preduzetnica | 1 | 0 | 0 | run 33: Airbnb listings, Novi list host tips; drop |
| (open web, Croatian) praonica rublja za apartmane iznajmljivače otvorio posao prvi klijenti posteljina najam priča vlasnika 2025 | 1 | 0 | 0 | run 33: Novi list 'promo-sadrzaji' Bijeli svijet pieces (Lancun = S-109); drop |
| (open web, English) Total Croatia News small business supplying apartment owners linen laundry story owner | 1 | 0 | 0 | run 33: TCN laundry-investment rewrite (Bijeli svijet claims), Split laundromat for sale; drop |
| zf.ro antreprenor afacere lenjerie prosoape pentru hoteluri și apartamente regim hotelier a pornit cu clienți | 1 | 0 | 0 | run 33: 24Linen and Kromatic again, paid content; led to ZF 'Afaceri de la zero' (Mura my Laundry, Pitești dry cleaner, relevance 2, not logged) |
| (open web, English) Bulgaria small business supplies linen towels to guest houses hotels Bansko founder | 1 | 0 | 0 | run 33: maker pages, LinkedIn, Booking listings; drop |
| zf.ro "Afaceri de la zero" textile de casă lenjerii import Turcia magazin online hoteluri pensiuni | 1 | 0 | 0 | run 33: Confort Merino/Valeria Home (duvet maker, 7m lei, relevance 2; not logged), craft micro-firms; drop |
| zf.ro "Afaceri de la zero" curățenie apartamente Airbnb regim hotelier proprietari administrare | 1 | 1 | 1.0 | run 33: → S-217 (Cleany, StartupCafe 2019; tested in an Airbnb manager's flats) |
| bloombergadria.com mala firma oprema apartmana iznajmljivači posteljina tekstil vlasnik priča rast | 1 | 2 | 2.0 | run 33: no Bloomberg Adria piece, but biznis.rs sector analyses with named owners → S-214 (Moj dom, Ruma; relevance 4), S-218 (Night Secret, Sjenica) |
| (open web, Serbian/Montenegrin) Crna Gora Budva firma za održavanje apartmana posteljina pranje vlasnica počela | 1 | 0 | 0 | run 33: Airbnb listings only; drop |
| **New for run 34** | | | | |
| biznis.rs (allowed_domains) analiza kućni tekstil OR posteljina OR peškiri OR zavese mala preduzeća vlasnik kaže CompanyWall | 1 | 1 | 1.0 | run 34: → S-219 (Betex Plus, Ruma; relevance 3); Spin market (Leskovac mini-market chain, 'Firme u fokusu', relevance 2, not logged), Liteks M ranking again |
| biznis.kurir.rs (allowed_domains) preduzetnica OR preduzetnik apartmani turizam usluga iznajmljivači prvi klijent | 1 | 0 | 0 | run 34: storage-rental and tax pieces, S-213's article family; drop |
| (open web, Serbian) izgubili zastupstvo brenda mala firma uvoznik proizvođač prešao na direktnu prodaju vlasnik priča | 1 | 1 | 1.0 | run 34: → S-221 (Delta Sport lost Nike, Telegraf 2015; relevance 2); Gala Plus/Lavazza Croatia (distributor ended the contract itself; not logged); retire (L-055 high) |
| (Albanian, 1 named-firm search, rule 66(f)) "Gjergji H. Tekstil" OR "Florjan-V" hotele furnizim tekstile 2025 2026 | 1 | 0 | 0 | run 34: QKB registry pages (a Vlorë HORECA trading firm registered Jan 2026), a Podgorica HORECA-fair piece on ENTEXT (no date, not logged; gap 71); drop |
| **New in run 34 (used)** | | | | |
| biznis.rs (allowed_domains) zavese mala firma vlasnik uvoz Turska analiza prihodi CompanyWall | 1 | 0 | 0 | run 34: S-214's carpet analysis again, textile-import data; drop |
| biznis.rs (allowed_domains) hotelska oprema dobavljač hotela mala firma vlasnik peškiri posteljina hoteli apartmani | 1 | 0 | 0 | run 34: hotel-investment news, loans, 'Firme u fokusu' profiles of unrelated trades (Dami BKM 025, Bell Chemicals; not logged); drop |
| biznis.rs (allowed_domains) perionice veša analiza mala preduzeća hoteli apartmani posteljina CompanyWall | 1 | 0 | 0 | run 34: only '99 najuspešnijih' rankings; drop |
| (open web, English) small distributor lost exclusive distribution rights brand went direct "we lost" importer story owner | 1 | 1 | 1.0 | run 34: → S-220 (Audio Active/Emotiva, StereoNET 2020, verified); US alcohol-distribution news (large); retire (L-055 high) |
| (open web, English) small online retailer "our supplier" stopped supplying us went direct-to-consumer we had to close homeware | 1 | 1 | 1.0 | run 34: → S-222 (Shabby, Furniture News 2022, verified); Teak again (S-215); Areaware closure (Fast Company, JS-blocked, not logged) |
| (open web, Serbian) zatvorila radnju posteljina peškiri kućni tekstil vlasnica razlog kineske radnje online prodaja | 1 | 0 | 0 | run 34: Halo oglasi and Zara Home pages; drop |
| biznis.kurir.rs firma posteljina peškiri hoteli Zlatibor Kopaonik apartmani dobavljač vlasnik počeo | 1 | 0 | 0 | run 34: planplus directory pages (Stefan Arilje, Stilex); drop |
| biznis.rs (allowed_domains) region hotelski tekstil proizvođač Makedonija Crna Gora Bosna mala firma | 1 | 0 | 0 | run 34: Liteks M 'Firme u fokusu' again, Arilje and furniture data; drop |
| (open web, Serbian) Kurir biznis žena pokrenula firmu za opremanje apartmana posteljina peškiri iznajmljivači | 1 | 1 | 1.0 | run 34: → S-223 (Kloopko, biznis.rs 2020; relevance 3); Romana Zec = S-213; Novi list Bijeli svijet and Lesnina advertorials (rule 51) |
| biznis.rs/biznis.kurir.rs turizam vlasnik apartmana Zlatibor Kopaonik troškovi pranje posteljine čišćenje 2026 | 1 | 0 | 0 | run 34: Kurir aparthotel piece (data for gap 71: rental pools, 20-40% commission), cleaning-price pieces; data only |
| biznis.rs (allowed_domains) mali uvoznik iz Turske firma vlasnik kupci hoteli restorani oprema | 1 | 0 | 0 | run 34: BMS Chemie, Tring (Montenegro), large or promotional; drop |
| biznis.kurir.rs moj-biznis posteljina peškiri online prodaja Instagram kućni tekstil | 1 | 0 | 0 | run 34: generic side-business pieces; drop |
| **Run 35 (2026-12-02)** (the first five rows below were queued in run 34) | | | | |
| biznis.rs/open web HORECA sajam 2025 izlagači hotelski tekstil posteljina peškiri firma vlasnik (queued row 1) | 1 | 0 | 0 | run 35: the Feb 2026 biznis.rs Belgrade-fair piece is already S-034 (Aconi) and S-035 (MMM Lasta); Poreč/Zagreb fair pages; drop |
| (open web) HORECA fair Podgorica OR Budva 2025 exhibitors hotel textile linen supplier Montenegro (queued row 2) | 1 | 0 | 0 | run 35: Caffe Montenegro ENTEXT page (fit-out supplier, exclusive Hespo distributor, 20% fair discount; no date in page or JSON, offer not outcome; not logged); drop |
| (Albanian) panairi HORECA Tirana 2025 ekspozuesit tekstile hoteleri furnizues biznes (queued row 3) | 1 | 0 | 0 | run 35: Visit Tirana event page, ICE fair list, Telegrafi HO.RE.CA Kosovë 2026 promo; drop |
| (open web, Bosnian) mala firma hotelski tekstil posteljina peškiri apartmani vlasnik priča capital.ba OR faktor.ba OR poslovni.ba (queued row 4) | 1 | 0 | 0 | run 35: no result from the three portals; biznisinfo.ba 2018 dorm-furniture maker and biznis.rs Mamić (CompanyWall promo), relevance 2, not logged; drop |
| (open web, Macedonian) хотелски текстил мала фирма сопственик хотели апартмани Охрид (queued row 5) | 1 | 0 | 0 | run 35: Russian and Croatian supplier pages; stop Macedonian (rule 20(d)) |
| (open web, Serbian) firma koja snabdeva hotele i apartmane posteljinom nenaplaćena potraživanja hoteli nisu platili vlasnik zatvorio | 1 | 0 | 0 | run 35: Croatian court notices, Sarajevo hotel water debt, Home Plus bankruptcy; drop |
| (open web, Serbian) ostala mi je roba na lageru neprodata sezona propala mala firma uvoz tekstil vlasnica ispovest | 1 | 0 | 0 | run 35: court notices, biznis.rs sector data (underwear stocks up, carpet makers' losses); drop |
| (Turkish) Denizli havlu nevresim küçük firma Balkanlar Arnavutluk Kosova otellere ihracat girişimci hikaye | 1 | 0 | 0 | run 35: Denizli sector and fair news (76% of Turkish towel exports), Panayır Tekstil; drop |
| (open web, Croatian) Tekstilpromet apartmani iznajmljivači posteljina ručnici direktor intervju | 1 | 0 | 0 | run 35: company pages and Novi list advertorials; drop |
| (open web, Spanish) emprendedora lencería hotelera blancos para hoteles empezó con poco capital Colombia OR México OR Chile | 1 | 0 | 0 | run 35: Mexican hotel-linen makers' trade-magazine profiles (Blancos Linen, Zermatex), theses; drop |
| (Albanian) Dhoma e Tregtisë anëtarët furnizues hotelerie tekstile intervistë pronari 2025 | 1 | 0 | 0 | run 35: chamber pages, registry extracts (gap 71 chamber angle tested once); drop |
| (French) linge/literie fournisseur hôtels riads jeune entrepreneur Tunisie OR Maroc témoignage | 1 | 0 | 0 | run 35: directories again (rule 64(e)); led to How We Made It In Africa; drop |
| howwemadeitinafrica.com (allowed_domains) importer mistakes lost money first shipment small business owner lessons | 1 | 2 | 2.0 | run 35: → S-226 (Vivo Activewear, Kenya; relevance 3), S-227 (Sourcing and Produce, Nigeria; relevance 2); a list piece on exporters' mistakes (advice, not logged) |
| howwemadeitinafrica.com (allowed_domains) hotels supplier linen towels guesthouses entrepreneur started | 1 | 0 | 0 | run 35: hotel-group founders (Curiocity, Azalaï), a Kenyan cleaner (Alex Nyaga, lead only); no linen supplier |
| (Romanian) Moldova antreprenor lenjerie prosoape hoteluri pensiuni import Turcia | 1 | 0 | 0 | run 35: Kompass listings (Relaxe, Millitex) and government trade decks; drop Moldova |
| biznisinfo.ba praonica rublja hoteli apartmani mala firma vlasnik Mostar Sarajevo | 1 | 0 | 0 | run 35: Novi list 'promo-sadrzaji' Bijeli svijet pieces again (Lancun = S-109); drop |
| (open web, Spanish) emprendedora textiles para hoteles hostales Airbnb "empecé" Guatemala OR Bolivia OR Ecuador OR República Dominicana | 1 | 0 | 0 | run 35: company listings, theses; drop |
| (Turkish) Arnavutluk'ta iş kuran Türk girişimci Tiran mağaza tekstil ithalat hikayesi | 1 | 0 | 0 | run 35: Turkish trade ministry country reports (about 1,000 Turkish firms in Albania; MÜSİAD Albania founded 2024); data only |
| (Turkish) otel tekstili küçük firma alacaklarını tahsil edemedi oteller ödeme yapmadı kapandı | 1 | 0 | 0 | run 35: large Turkish textile bankruptcies, hotel concordat news; drop |
| (open web, Spanish) pequeña importadora textiles para el hogar hoteles fundadora Colombia larepublica/portafolio/elespectador | 1 | 1 | 1.0 | run 35: → S-225 (Yo amo mi cama, Vanguardia 2023; relevance 4, weak); El Tiempo 'contenido comercial' pages are paid (rule 67(e)) |
| (open web, Spanish) gestion.pe emprendedor importó de China primer contenedor perdió dinero errores negocio textil hogar | 1 | 1 | 1.0 | run 35: → S-224 (Dante Oliveros, Gestión 2024; relevance 4, course seller); Andina/Infomercado import-advice pieces |
| (open web, Spanish) gestion.pe OR elcomercio.pe emprendedora negocio de sábanas ropa de cama toallas vende a hoteles | 1 | 0 | 0 | run 35: Limalinen in Gestión (= S-178), Infomercado makers; drop |
| **Run 36 (2026-12-02)** (the first five rows below were queued in run 35) | | | | |
| howwemadeitinafrica.com (allowed_domains) retailer first stock mistake supplier minimum order unsold lessons (queued row 1) | 1 | 0 | 0 | run 36: SA hair-care maker with unsold first run, Nigerian lemonade/snack makers (makers, relevance 2); old-style URLs redirect to page-not-found; drop |
| howwemadeitinafrica.com (allowed_domains) distributor clients did not pay credit lost money lessons small business (queued row 2) | 1 | 0 | 0 | run 36: Kenyan dairy (distributors ran off with money), Fastizers (vendors on credit relocated), Larrem (cash up front; relevance 2, not logged); the useful pages 404 on both URL forms; drop |
| howwemadeitinafrica.com (allowed_domains) Morocco OR Tunisia OR Egypt importer small business mistakes customs (queued row 3) | 1 | 0 | 0 | run 36: generic exporter-mistake and North Africa overview pieces (Tunisian dinar rules, data only); drop |
| vanguardia.com "Nuestro talento" ropa de cama OR toallas OR textiles hogar emprendimiento (queued row 4) | 1 | 0 | 0 | run 36: Yo amo mi cama again (= S-225), Kreanna basketry, La Morada bags (2023); El Tiempo contenido comercial; drop |
| gestion.pe tendencias importador emprendedor perdió contenedor permisos aduana error (queued row 5) | 1 | 1 | 1.0 | run 36: no Gestión story; result list held La Cámara's Jul 2025 retention piece → S-230 (Mesa Redonda toy importers, market evidence); Sunat procedure pages |
| (open web) Fastizers cookie Nigeria vendors credit relocated distributors howwemadeitinafrica | 1 | 0 | 0 | run 36: follow-up for rule 2; the /p/ page 404s with curl, so not logged (rule 12); drop |
| (open web, Spanish) Mesa Redonda importadores juguetes contenedores retenidos Sunat Digesa pérdidas importador testimonio 2025 | 1 | 0 | 0 | run 36: Exitosa Dec 2024 protest report (unnamed trader; used in S-230 notes), Congress pages; no named importer |
| (open web) small online shop owner "didn't register for VAT" HMRC backdated bill business closed story | 1 | 0 | 0 | run 36: HMRC forum threads, tribunal rulings, adviser pages; rule 69(d) L-037 test; drop (rule 70(d)) |
| (open web, Serbian/Croatian) "PDV" prag prekoračila mala firma online prodavnica knjigovođa greška kazna zatvorila priča vlasnica | 1 | 0 | 0 | run 36: tax-office opinions and guides only; drop |
| (open web) small curtain OR upholstery business owner "no deposit" customer cancelled order lost money now always take deposit story | 1 | 0 | 0 | run 36: shop policies, US consumer complaints, sign-maker forum; L-034/L-001 test; drop |
| (open web) guesthouse demolished illegal construction supplier unpaid owner lost season Montenegro OR Albania OR Kosovo OR Greece news 2025 2026 | 1 | 1 | 1.0 | run 36: → S-228 (Euronews /en/ Valbonë demolitions, Sept 2025); Tirana Times Theth piece (same event as S-172, noted); L-052 test |
| (open web) small importer textiles proof of origin rejected customs retrospective duty bill thousands owner says story 2025 | 1 | 0 | 0 | run 36: Indian customs orders and tribunal rulings only; L-054 test; drop |
| euronews.al+tiranatimes.com+albaniandailynews.com+exit.al+reporter.al Theth OR Valbona guesthouse owners 2026 season after demolitions rebuilt legalization permits | 1 | 0 | 0 | run 36: only the 2025 demolition pieces; no 2026 season report (gap 58) |
| (open web) Cyprus OR Malta small business supplies linen towels to Airbnb holiday rentals founder started interview | 1 | 0 | 0 | run 36: Malta linen-rental service pages (offers, rule 23; Rozie prices EUR 6-12 a double set, EUR 1.50-3 a towel), Cyprus hotel-tech; drop |
| (open web, Serbian) mali preduzetnik "avans" kupci odbijaju da plate unapred izrada po meri zavese nameštaj vlasnik priča iskustvo | 1 | 1 | 1.0 | run 36: result list held Dnevnik.hr 2010 → S-229 (Ivan Mirković, unpaid invoices); Kurir advance-payment guide, biznis.rs one-client risk piece |
| dnevnik.hr OR index.hr mali poduzetnik isporučio robu hotelima apartmanima nisu platili dugovi obrt priča vlasnik | 1 | 0 | 0 | run 36: S-229 again, theses, guides; snowball spent |
| **Run 37 (2026-12-03)** (the first five rows below were queued in run 36) | | | | |
| dnevnik.hr mali obrtnik dužnici nisu platili zatvorio firmu dobavljač hotelima nelikvidnost (queued row 1) | 1 | 1 | 1.0 | run 37: → S-231 (Edo Smajlović, joiner, Nov 2010, 120,000 kn owed, now payment first); S-229 again; index.hr bakery closure (service, rule 26) |
| (open web, Albanian) IKMT prishi bujtinat pronari humbi sezonën Valbonë Theth Lëpushë Vermosh (queued row 2) | 1 | 1 | 1.0 | run 37: → S-232 (BalkanWeb 13 Sept 2025, elderly Valbonë couple, 3 structures built by emigrant sons); also Shqiptarja IKMT 2025 report (447 demolitions, 130 in Theth, 26 in Tropojë; data), a2news Theth cancellations (Cloudflare-blocked); Valbonë/Theth seam now holds 4 stories of one campaign: stop |
| (open web, Spanish) importador mercadería retenida aduana descripción errónea perdió temporada emprendedor testimonio Chile Colombia (queued row 3) | 1 | 0 | 0 | run 37: customs procedure pages, court rulings, one reclamos.cl complaint (anonymous); drop |
| (open web, Serbian/Croatian) dobavljač hotelima posteljina neplaćeni račun hotel stečaj mali dobavljač ostao bez novca (queued row 4) | 1 | 0 | 0 | run 37: e-oglasna court notices only (HOTEL LAUNDRY j.d.o.o. bankruptcy, Stari Grad; no story); drop |
| (open web) Montenegro OR Albania coastal apartments demolished OR sealed inspection owners lost season 2025 2026 news (queued row 5) | 1 | 0 | 0 | run 37: gov.me statements, Žabljak 70 buildings sealed (montenegrobusiness.eu, data), Russian property portals; no owner; drop |
| dnevnik.hr obrtnik dobavljač turističkoj sezoni apartmanima robu nisu platili izgubio novac priča 2011 2012 | 1 | 1 | 1.0 | run 37: no Dnevnik archive piece; result list held tportal 9 Jun 2026 → S-233 (Topić family quit two Baška Voda apartments over fixed-cost rises); Dnevnik 2026 rules pieces |
| (open web) Kosovo importer goods stuck customs Serbia ban 2023 small business owner lost money textiles story | 1 | 0 | 0 | run 37: wire stories and kosovo-online.com analyses (Cloudflare-blocked, 403); association head says small Albanian-owned distributors of Serbian brands were hurt (search index only, not logged); drop |
| (open web) hotel went bankrupt owed linen supplier laundry small business unpaid thousands owner says 2024 2025 | 1 | 0 | 0 | run 37: US Chapter 11 creditor lists (Mission Linen owed $1.4m, large), UK hotel-venue collapses; drop |
| (open web, Albanian) tatimet mbyllën dyqanin pronari tregon gjobë fature tatimore mall i sekuestruar biznes i vogël Tiranë | 1 | 0 | 0 | run 37: Shqiptarja closures of restaurants and a Golem business (services, rule 26), KLSH audit PDFs; gap 67 stays the accountant's question; drop |
| (open web, Croatian) tportal OR index.hr iznajmljivači odjavljuju apartmane paušal 2026 vlasnica priča troškovi posteljina pranje | 1 | 0 | 0 | run 37: S-233 again; flat-tax rise data (100→150 euros a bed in the most developed areas, informator.hr); data only |
| (open web) containers held port Durrës customs importers waiting weeks goods 2025 2026 businesses complain | 1 | 0 | 0 | run 37: one April 2026 container misrouted to Piraeus (alfapress, IP hold), 2023 congestion pieces; no importer; drop |
| (open web) Greek island small business supplier hotels unpaid invoices hotel closed owner Crete Rhodes ekathimerini OR keeptalkinggreece OR greekreporter | 1 | 2 | 2.0 | run 37: → S-234 (Al Jazeera 2019, Lesvos agency, Thomas Cook exclusivity, 82,000 euros), S-235 (To Vima 2025, island hotel foreclosures); new angle: tour-operator collapses name small creditors |
| (open web, Croatian) zatvorila praonicu rublja apartmani hoteli vlasnica 2025 2026 nema radnika troškovi struje priča | 1 | 0 | 0 | run 37: Kurir cleaner-wage piece, Novi list Pag laundry (= S-110), Romanian and Serbian hotel pieces; drop |
| (open web) "Thomas Cook" collapse small supplier hotels Bulgaria OR Turkey OR Cyprus owner unpaid exclusive contract lost euros small business | 1 | 0 | 0 | run 37: federation figures only (Turkish small hotels owed up to $35,000 each; Cyprus ~50m euros; a Crete owner owed 650,000 euros); no small supplier named; drop |
| **Run 38 (2026-12-03)** (the first five rows below were queued in run 37) | | | | |
| (open web) tour operator OR travel agency collapse 2024 2025 hotels unpaid small hotel owner says owed euros Albania OR Montenegro OR Croatia OR Bulgaria (queued row 1) | 1 | 0 | 0 | run 38: FTI Greek totals (Proto Thema), Cocktail Holidays (Romania), Balkan Holidays UK closure; businessnow.mt (Apr 2025) fetched: a Qawra hotel unaffected, FTI left 'certain hotels' owed; no small creditor; drop |
| (open web, Croatian) iznajmljivač odustao apartmani 2026 paušal Dalmacija Istra vlasnik priča RTL OR tportal OR index (queued row 5) | 1 | 0 | 0 | run 38: S-233 again, flat-tax and registration-number rule pieces (data); drop |
| (open web, Serbian/Croatian) obrtnik prvo uplata pa posao avans kupci ne plaćaju dnevnik.hr OR index.hr 2012 2013 (queued row 2) | 1 | 1 | 1.0 | run 38: result list held Dnevnik.hr 7 Nov 2009 'Kako natjerati dužnike' → S-236 (Dragoš Jakšić, ~30 debtors); Slovenian and Serbian advance-payment guides |
| (open web) small textile wholesaler Balkans customer bankrupt owed hotel chain unpaid supplier news Serbia OR Croatia OR Slovenia 2024 2025 (queued row 3) | 1 | 0 | 0 | run 38: Varteks, Agrokor, Studenac (large firms; Studenac pre-bankruptcy Sept 2026, data); drop |
| (open web) Albania OR Kosovo shop owner Temu competition closed store 2025 2026 interview named (queued row 4) | 1 | 0 | 0 | run 38: Prishtina Insight supermarket piece (= S-054/S-055), periskopi.com Kosovo closure counts with no names; stop Temu searches (gap 7) |
| (open web) FTI Touristik insolvency 2024 small hotel owner unpaid Greece OR Bulgaria OR Turkey OR Egypt says lost euros | 1 | 0 | 0 | run 38: ~1.8m euros owed to ~300 Greek hotels (Proto Thema), TUI and WKO notices; no small creditor named; drop (rule 72(b)) |
| (open web, Croatian) dnevnik.hr gospodarstvo mali poduzetnik dobavljač hotelu isporučio robu hotel nije platio stečaj izgubio 2010 2011 | 1 | 0 | 0 | run 38: S-229 and S-231 pages again, 'panika u hotelima' (hotel firms, data), e-oglasna notices; drop |
| (open web, Slovenian) dobavitelj hotelom neplačani računi mali podjetnik hotel stečaj ostal brez denarja zgodba 24ur OR delo OR n1info.si | 1 | 0 | 0 | run 38: e-justice and e-oglasna pages, S-229 again; Slovenian gives no stories; drop |
| (open web, Albanian) hotelet nuk paguajnë furnitorët borxhe biznesi i vogël furnitor ankohet Durrës OR Vlorë OR Sarandë faturat e papaguara | 1 | 0 | 0 | run 38: tax-office hotel closures, water and staff pieces; a Telegrafi Jul 2024 Ksamil piece (beach-service owners, rule 26; curl text cut) not logged; drop |
| (open web) Montenegro hotel bankruptcy small suppliers unpaid bills Budva OR Ulcinj OR Herceg Novi supplier says owed euros 2023 2024 2025 | 1 | 0 | 0 | run 38: Hotel Plaža Herceg Novi auction (biznis.rs, Sept 2026; creditors are workers, municipality, utility), Sveti Stefan, D&B directories; drop |
| (open web, Romanian) furnizor hoteluri neplătit hotel insolvență mic antreprenor a pierdut bani facturi neîncasate poveste 2024 2025 | 1 | 0 | 0 | run 38: Cocktail Holidays (resellers paid hotels from own funds; no named small agency), Vega and Nord Airport hotel insolvencies (data); drop |
| (open web) small linen supplier switched to payment upfront after hotels didn't pay family business news interview owner unpaid invoices tourism | 1 | 0 | 0 | run 38: invoice-finance and debt-collection vendor pages only (rule 3); drop |
| dnevnik.hr emisija Novac mali poduzetnik kupci ne plaćaju lista dužnika obrt sin dug kuna 2009 2010 | 1 | 0 | 0 | run 38: S-236 again; Jan 2010 'neplaćanje ubija biznis' = S-231's owner (200,000 kn owed, 7 workers; noted on L-029, not a new story); 2009-2011 pieces with no small owner (DIV, 450 workers; debt agencies; 'fikus' firms) |
| (open web) Crete OR Rhodes OR Corfu hotel owes suppliers small local supplier unpaid laundry linen bakery hotelier debts suppliers 2024 2025 news owner says | 1 | 0 | 0 | run 38: Thomas Cook and foreclosure pieces = S-234/S-235; Golden Sun Corfu (undated); drop |
| (open web, Portuguese) empresa pequena fornece roupa de cama toalhas alojamento local começou negócio fundadora entrevista Portugal lavandaria | 1 | 0 | 0 | run 38: Doinn (funded platform, rule 8), Lavateria (franchise chain), Botton laundries (EUR 3m), Momo Cotton (no host angle); dnbrasil and dnoticias bodies load by JavaScript; drop |
| **New for run 39** | | | | |
| dnevnik.hr (allowed_domains) mali poduzetnik nelikvidnost dužnici tekstil OR tiskara OR pekara OR veletrgovina 2009 2010 2011 vlasnik | 1 | 1 | 1.0 | run 39: result list held 'Nikad u blokadi' (Jan 2011) → S-237 (Neda textile factory, pay-on-delivery buyers; relevance 2); otherwise S-236 again and Vjesnik printworks (large); old pages carry no related links (harvest impossible) |
| dnevnik.hr (allowed_domains) obrtnik naplata unaprijed avans kupci hoteli turistička sezona dobavljač 2011 2012 2013 | 1 | 0 | 0 | run 39: 2025-2026 tax and season pieces, a Dubrovnik guide pre-sold two years ahead (tax story, no supply angle); drop |
| glasistre.hr OR zadarski.hr OR novilist.hr praonica OR posteljina iznajmljivači apartmani mala tvrtka vlasnica počela posao 2025 2026 | 1 | 0 | 0 | run 39: Zadar laundry piece = S-121, Novi list promo page, 2026 rules pieces (data); drop |
| (open web, Croatian) dobavljač iznajmljivačima posteljina ručnici mala firma prva sezona apartmani Dalmacija priča 2024 2025 | 1 | 0 | 0 | run 39: Lesnina promo, municipal renters' handbooks (110,000 private beds in Split-Dalmatia), agency pages; drop |
| (open web, Albanian) biznes i vogël furnizon hotelet bujtinat me çarçafë peshqirë filloi nga zero rrëfim 2025 2026 | 1 | 0 | 0 | run 39: Zara Home product pages only; drop |
| **Run 39 (2026-12-03)** (the five rows above were queued in run 38) | | | | |
| (open web, Croatian) Glas Istre pranje rublja za apartmane obrt vlasnik proširio posao iznajmljivači Poreč Rovinj Umag | 1 | 0 | 0 | run 39: istra.hr directories and Airbnb listings; drop |
| (open web) Turkish towel peshtemal small business started supplying hotels boutique founder first order Denizli story interview | 1 | 0 | 0 | run 39: Faire, EEN and fibre2fashion listings; Daily Sabah 2016 export trend piece (no founder); drop (rule 40 holds in English too) |
| (open web, Serbian) Zlatibor OR Kopaonik firma posteljina peškiri za apartmane vlasnik počeo posao priča kurir OR nova.rs OR rts | 1 | 0 | 0 | run 39: halooglasi listings, planplus directory (Stefan Arilje), a Kurir dirty-apartment complaint; drop |
| (open web, Serbian) Arilje posteljina porodična firma vlasnik počeo od jedne mašine hoteli apartmani prodaja priča | 1 | 1 | 1.0 | run 39: planplus directories; biznis.rs Arilje 2022 cluster piece (clothing); Liteks M interview (Dec 2023) → S-238 (relevance 3) |
| (open web, Albanian) rrobaqepëse prodhon çarçafë mbulesa për hotelet dhe bujtinat biznes familjar tregon porositë | 1 | 0 | 0 | run 39: QKB registry pages and Airbnb listings; drop |
| euronews.al+abcnews.al+evropaelire.org+monitor.al+telegrafi.com (allowed_domains) tekstile hotelerie prodhim vendas çarçafë peshqirë hotele biznesi pronari tregon | 1 | 0 | 0 | run 39: Monitor 2023 hotel-textile piece = S-046; 'why hotel sheets are white' explainers; Kosovo HORECA fair notice; drop |
| rtcg.me+bankar.me+standard.co.me+portalanalitika.me (allowed_domains) posteljina za hotele i apartmane mala firma Crna Gora vlasnica šivenje porudžbine primorje | 1 | 0 | 0 | run 39: hotel investment and ranking pieces only; drop |
| dnevnik.hr (allowed_domains) zatvorio obrt tekstil kupci nisu platili robu dug ostao bez posla vlasnik priča | 1 | 0 | 0 | run 39: Provjereno joinery-advance scam (buyer side), Estere Culto workers (2016), a firm owed 1.4m euros by Slovenian/Austrian buyers (police case, no owner), 'Nikad u blokadi' again (= S-237); drop |
| (open web, Romanian) afacere lenjerie prosoape pensiuni hoteluri a pornit de la zero furnizor mic antreprenoare poveste clienți pensiuni | 1 | 1 | 1.0 | run 39: Promar (= S-138), 24Linen Brașov rental page → S-239 (market evidence, relevance 3); ZF 'Afaceri de la zero' series (Mura my Laundry, a Pitești dry-cleaner, 150,000 euros invested, consumer, not logged); new seam: ZF Afaceri de la zero |
| **New for run 40** (only if search rounds continue, rule 73) | | | | |
| zf.ro (allowed_domains) Afaceri de la zero lenjerie OR spălătorie OR pensiuni OR Airbnb furnizor hoteluri | 0 | 0 | – | rule 73(c); founder profiles with numbers; bank-sponsored (rule 57(a)) |
| biznis.rs (allowed_domains) proizvodnja posteljine peškira hotelski program mala porodična firma CompanyWall rang lista | 0 | 0 | – | rule 73(c); textile-maker interviews (S-238 seam) |
| (open web) Airbnb host linen supply side business started Greece OR Portugal OR Croatia founder interview first clients property managers 2025 2026 | 0 | 0 | – | rule 73(c); one English success try |
| **(Run-9 queue, results above)** | | | | |
| monitor.al (allowed_domains) qira ditore pronarja tregon hoqi dorë apartament Durrës OR Vlorë OR Sarandë | 1 | 0 | 0 | run 9: only the run-8 articles (Entela = S-057, Suela = S-058) and price/occupancy pieces |
| monitor.al (allowed_domains) Arrijnë 50 milionë euro fitimet qira ditore 2026 / "Konkurrenca me hotelet dhe informaliteti" | 1 | 0 | 0 | run 9: data only (27.7k listings H1 2026, +4.2% vs 2025 average, +1.1k units; hotels hold 22% of ~285k beds); no named managers (gap 23) |
| prishtinainsight.com (allowed_domains) online shop Instagram business Kosovo founder closed OR struggled | 1 | 2 | 2.0 | run 9: "Transforming the thrift shop" (2021) → S-061, S-062 (successes, not failures) |
| monitor.al (allowed_domains) arredim apartamente qira ditore kompani mobilimi tekstile pronarët Airbnb | 1 | 2 | 2.0 | run 10: no furnisher, but led to the Aug 2026 sanitary-ware feature → S-074, S-075 (STR investors as fit-out buyers; AirDNA unit split) |


## Sources

| Source | Uses | Yield | Notes |
|---|---|---|---|
| Failory (interviews + "31 failed e-commerce startups" list page) | 12 | 0.75 | S-008, S-009, S-013, S-021, S-022, S-023, S-039, S-047, S-048 (run 6); runs 7 and 10: 0 (run 10: only duplicates and relevance-2 SaaS/food); mostly US/UK/Mexico/India |
| Side Hustle School (episode pages incl. full transcripts) | 7 | 1.0 | S-011, S-012, S-017, S-018, S-025, S-026; run 3 stories only relevance 2-3 (rule 15); run 7: 2 duplicates (rule 29) ; run 20: S-132 (ep. 3352, cancelled wholesale fair); pages carry 'See also' links to related Failure Friday episodes (rule 54) |
| Kosovo 2.0 (archive.kosovotwopointzero.com readable; main site loads by JS) | 3 | 0.67 | S-019, S-020; runs 3-4: 0 |
| Serbian mainstream news on apartment owners (Kurir Biznis "nekretnine", Forbes Srbija "novac"; readable by curl; Kurir body text sits in the page's JSON) | 14 | 0.43 | run 34: 0 from 4 Kurir searches (aparthotel data for gap 71 only); run 33: S-213 (Kurir Biznis May 2025, Rijeka cleaner serving a short-term-rental agency; amp pages read with the <p> extractor) from 2 Kurir searches; run 19: 0 from 2 seller-side queries (linen-business start, bedding-shop closure: lifestyle tips and factory exits); run 18: S-118, S-119 from 4 searches (Belgrade host and agency; relevance 3); run 17: S-111, S-112 (buyer evidence, relevance 3-4); many Kurir/nova pieces retell anonymous Reddit or Facebook posts (rule 35) |
| Croatian news (Novi list; "promo-sadrzaji" and "ostalo/promo" pages are advertorials; index.hr, dnevnik.hr, glasistre.hr, zadarskilist.novilist.hr accepted; jutarnji.hr and slobodnadalmacija.hr refused) | 11 | 0.91 | run 33: 0 (advertorials only); run 32: S-211 (Novi list Jul 2026, new hospitality law; market evidence); run 20: S-129, S-130 (Glas Istre 2023), S-131 (Glas Istre 2024) from 2 searches, cleaning firms capped by staff; run 19: S-121 (Zadarski list 2024 news, a laundry owner on peers who close) from 3 searches (opening and fit-out queries return promo); run 18: S-113 (2017 news), S-114 (2021 promo) from 3 searches (2 refused or fraud-only); run 17: S-109, S-110 from one 2019 promo article (market evidence only, rule 51) |
| Albanian mountain-guesthouse reportage (Reporter.al 2020 COVID Alps piece, Monitor 2018 Valbonë reportage, Euronews Albania Theth reports; readable by curl) | 4 | 1.25 | run 19: S-124 (BIRN 2021 Valbonë piece) from 2 searches (Kelmend 0); run 18: S-115, S-116, S-117, S-120 (buyer and market evidence, relevance 4); new town angle (rule 52) |
| Balkan "confession" news (Kurir Biznis "ispovest", retold Reddit posts) | 5 | 0.2 | S-024 only; run 4: 4 confession queries (sr, sq, mk, hr/bs) gave 0 |
| French conciergerie podcasts (La Conciergerie on Ausha) | 4 | 1.0 | S-027, S-028, S-029, S-042; run 6 harvest: 0 (recent episodes are regulation and staffing); each episode page embeds the descriptions and slugs of many other episodes (rule 18); show notes only |
| biznis.rs "99 najuspešnijih" (Serbian micro-firm profiles, CompanyWall financials) | 5 | 0.8 | S-030, S-031, S-032 (run 4), S-033 (run 5); excludes firms with losses or in bankruptcy, so no failures; run-5 ranking queries mostly returned tables |
| biznis.rs trade-fair reports (HORECA sajam) | 3 | 0.67 | run 35: 0 (the 2026 Belgrade piece is the one S-034/S-035 came from; no other fair report with exhibitor outcomes indexed); S-034, S-035 (run 5): several exhibitors quoted in one article |
| Monitor.al closure surveys (named owners of closed businesses) | 4 | 1.5 | run 27: 0 (2025 deregistration query gave only the logged 2020 survey and 2025 aggregate data); S-036, S-037, S-038 (run 5, 2020 COVID survey, shock-driven); S-043, S-044, S-045 (run 6, February 2018 survey, no shock); count each article as one source; run 7: no other waves indexed |
| Monitor.al supplier interviews ("Flet <name>, administrator/e ...") | 3 | 0.33 | S-046 (run 6, Gjergji H. Tekstil); named Albanian firms, self-reported, no financials |
| Albanian inland heritage-town reportage (Monitor 2023 returnees feature on Berat/Korçë/Voskopojë, BIRN 2021 Gjirokastër bazaar piece; Euronews Albania Korçë year-end reports; readable by curl) | 6 | 0.83 | run 20: S-127 (Euronews Korçë) from 5 searches; Përmet/Leskovik, Shkodër, Dardhë and returnee follow-ups gave 0 (rule 54(d)); run 19: S-122, S-123, S-125, S-126 from 1 search (+1 follow-up 0); names small hotel owners (buyer evidence) and bazaar sellers |
| Monitor.al sector features (several named sellers quoted per article) | 16 | 1.44 | run 22: 0 from 4 searches (cleaning, 'Në hall për', hotel suppliers, hotel-equipment importers: only logged articles and AirDNA data); run 21: S-134-S-137 from the Dec 2024 and Mar 2026 cleaning-trade features (2 searches; the second a snowball on an interviewee's name); run 15: S-098 (Aug 2025 Durrës hotel-season feature, market evidence) from 1 search; run 12: S-080 (2021 toys), S-081 (2022 e-commerce informality), S-082 (Nov 2025 tourism stock; relevance 2) from 9 monitor.al searches, 6 of which returned only logged or data articles; run 11: S-077 (Jan 2026 clothing), S-078 and S-079 (2019 used-clothing and cosmetics, via a street-name query); run 10: S-070-S-072 (2019 used clothing), S-073 (2019 furniture), S-074, S-075 (2026 sanitary ware), S-076 (2019 online retail); run 9: S-063, S-064; run 8: S-056; run 7: S-051-S-053; count each article as one source; rules 27, 38 |
| Manager / linen-service company pages and advertorials (Greece; Croatia run 6; Romania run 7; South Africa run 32) | 5 | 0.8 | run 32: S-212 (Tasneens Linen founder story on a directory page, relevance 3); S-040, S-041 (run 5); offers, not outcomes (rule 23) |
| Forbes Polska (forbes.pl; readable by curl; body text in the page, date in datePublished) | 2 | 0.5 | run 32 (new): S-206 (Świat Lnu, large linen mill, relevance 2); look for smaller home-textile firms |
| Founders' LinkedIn posts (public activity URLs load with curl; datePublished JSON) | 1 | 1.0 | run 32 (new): S-205 (AmourLinen); source_type 'social', self-reported; log only when the post URL itself loads (rule 2) |
| Business of Home (businessofhome.com; US home-trade news; readable by curl, body in the page) | 1 | 1.0 | run 33 (new): S-215 (Teak, importer that lost its main supplier's product; both sides quoted, verified) |
| NBC News (nbcnews.com; articleBody in the page JSON) | 1 | 1.0 | run 33 (new): S-216 (Jane.com seller owed $152,000; liquidator's documents, verified); one-off for gap 68 |
| StereoNET (stereonet.com; Australian hi-fi trade news; readable by curl, '<p>' lines, datePublished JSON) | 1 | 1.0 | run 34 (new): S-220 (distributor lost Emotiva overnight; verified) |
| Furniture News (furniturenews.net; UK furniture trade news; readable by curl) | 1 | 1.0 | run 34 (new): S-222 (Shabby administration; causes stated by the administrator) |
| Telegraf.rs (Serbian daily; readable by curl) | 1 | 1.0 | run 34 (new): S-221 (Delta Sport lost Nike, 2015; large group, relevance 2) |
| Peruvian popular press founder profiles (Trome 'Emprende Trome', La República economía; readable by curl with a browser user agent) | 1 | 2.0 | run 32 (new): S-209, S-210 from one La República query; clothing sellers, relevance 3 |
| Host forums (airhostsforum `.json`, BiggerPockets) | 3 | 1.0 | S-003, S-015, S-016; buyer voices, anecdote |
| Starter Story | 3 | 0.67 | S-001, S-004; site search via WebSearch weak |
| Balkan startup media (Trending Topics SEE, StartUs Magazine, The Recursive, StartupYard) | 3 | 0.67 | S-007, S-010; StartupYard only duplicated Gjirafa |
| USAID / UNDP / EBRD / World Bank / UN Women case studies | 5 | 0.4 | S-006, S-049 (archived 2006 USAID story, rule 28); mostly producers/freelancers; UN Women 0 in run 3 |
| Prishtina Insight (BIRN magazine; readable by curl) | 10 | 0.4 | run 12: 0 (same two articles); run 11: 0 (ATK enforcement pieces); run 10: 0 (same articles); run 9: S-061, S-062 from 4 searches; run 8: S-054, S-055 from 2 searches; run 3: COVID piece on producers |
| Monitor.al short-term-rental market features (named hosts, managers, fit-out firms) | 3 | 2.0 | run 17: 0 (English-title query returned logged articles and a 2024 data piece); run 16: S-104, S-105 (June 2025 feature, found via its English index title; rule 37 was too strict); run 8: S-057, S-058 (Feb 2025), S-059, S-060 (May 2022); buyer evidence (rule 7, rule 31) |
| Forbes Srbija "mali biznis" section (forbes.n1info.rs; readable by curl) | 9 | 0.33 | run 16: 0 (S-065/S-066 again; forbes.n1info.ba chain news); run 12: 0 (S-065 again); run 11: 0 from 3 searches (only S-065 again); exhausted, rule 43; run 10: S-068 (DaLux) from the 2024 "Opekao sam se" piece; S-065/S-066 again; run 9: S-065 (Ana Nešić), S-066 (Zanateria); rules 36, 39 |
| biznis.rs small-retailer profiles (outside the "99" series) | 12 | 0.83 | run 34: S-219 (Betex Plus), S-223 (Kloopko) from 7 searches, both relevance 3; most hits are 'Firme u fokusu' profiles of unrelated trades or data pieces; spent for host-trade sellers (rule 68); run 33: S-214 (Moj dom, Ruma) and S-218 (Night Secret, Sjenica) from multi-firm sector analyses with CompanyWall data; run 12: 0 (paint maker, minimarket chain, sewing-machine importer: relevance 2); run 9: S-067 (Family, Kraljevo); run 10: S-069 (Miranita, Ljig) |
| Radio Evropa e Lirë, Albanian service (evropaelire.org; Tirana, Prishtina, Skopje and Montenegro desks; readable with curl, take the '<p>' lines) | 34 | 0.65 | run 28: 0 from 2 (Ohrid/Struga/Tetovë hotel pieces 2021-2023, Kosovo COD buyer pieces); run 27: S-168 only from 7 searches (textile, fair, Shkodër/Lezhë, laundry, young online sellers, Kosovars in Shëngjin, textile factories; the rest returned logged pieces or video-only reports); the seam is thinning; run 26: S-159-S-167 from 11 searches plus 1 see-also harvest (9 stories, 4 at relevance 4-5); best seams were the craft/maker list and result lists of off-target queries; REL failure, court and Kosovo-guesthouse queries gave 0; | run 25: S-151-S-158 from 10 searches (2 failure-worded gave 0); human-interest profiles of makers and returnees, success-biased; | run 24 (new): S-147, S-148, S-150 from 4 searches; human-interest profiles of returnees name the person, place and date; 2 searches on shops/Temu and online closures gave 0 |
| Euronews Albania regional tourism reports (euronews.al; readable with curl, take the '<p>' lines; date from the "datePublished" JSON, not the page text) | 23 | 0.57 | run 36: S-228 (Valbonë demolitions, /en/ page, via an open-web query) from 2 searches; | run 31: 0 from 2 (road-closure data for gap 66; inland winter bookings gave old /en/ features); | run 30: S-192 (road blockage), S-193 (Gjirokastër staff) from 2 searches; | run 29: S-184, S-185 from the /en/ administrator query; Shkodër gave data only; | run 28: 4 stories from 11 searches (S-173, S-174 inland towns; S-175 with ABC/TV Klan in the domain list; S-177 a 2020 Skopje shop); coastal, rules, Temu and English-entrepreneur searches gave data only; inland towns still yield, the coast does not; run 27: S-169 (Durrës), S-170 (Pogradec), S-171 (Gjirokastër) from 2 searches and S-172 (Theth demolition) from 1; 1 textile-import search gave 0; buyer evidence and named managers, mostly 2025; also gives rule news (law 83/2026 construction freeze, Paketa e Maleve) |
| ABC News Albania (abcnews.al; readable with curl; date from the 'schedule' timestamp near the body, no JSON-LD; page carries a long sidebar of other headlines, so grep the topic word) | 5 | 0.2 | run 29: 0 from 3 (Korçë/Pogradec travel reposts, Golem police news, closure query gave crime news); stop unless a gap names it; | run 28 (new): S-176 (Gjirokastër informal guesthouses, Nov 2023) from a shared euronews/abcnews/tvklan query; a Temu query gave 0; short TV write-ups with named officials and owners |
| Infomercado (infomercado.pe, Peru; founder stories, many with an earlier failure; readable by curl, '<p>' lines, datePublished JSON) | 14 | 1.14 | run 33: 0 from 1; stopped (rule 66(a)); run 32: 0 from 3 domain searches (hotel supplier, towel importer, 'perdí'); thinning; | run 31: 6 stories (S-194-S-196 from 3 domain searches; S-203 from a 4th; S-202, S-204 via open-web Spanish queries); importers and home-textile sellers at relevance 4; | run 30: 5 stories from 3 domain searches plus 1 via open web (S-186-S-190); best seller seam; Platanitos-size chains are relevance 2; | run 29 (new): S-178 (via open web), S-181, S-182; Latin American small sellers at relevance 3-4; the 'quebró' list surfaces failures inside recovery stories |
| Georgia Today blogs and columns (georgiatoday.ge; gtarchive.georgiatoday.ge for old columns; readable by curl) | 4 | 0.5 | run 30: 0 from 2 (only Hanmer's own columns, already S-179; Georgian news on debt is political); stop; | run 29 (new): S-179 (Svaneti village shop), S-180 (Tbilisi bookshop) from an open-web query; Svaneti snowball gave leads only |
| La Nación Paraguay 'Emprendedores LN' (lanacion.com.py; readable by curl) | 2 | 0.5 | run 30: 0 (shared failure query returned crime news); | run 29 (new): S-183 via an open-web Spanish query |
| Caras (caras.perfil.com, Argentina; 'Caras Like' founder Q&A, likely promotional; readable by curl, datePublished JSON) | 1 | 1.0 | run 30 (new): S-191 via an open-web Spanish query; no numbers, self-reported |
| Total Croatia News 'Beware the Croatian Inspector' series (total-croatia-news.com, Apr-May 2020; testimonies collected by the lobby Glas Poduzetnika; readable by curl, '<p>' lines, datePublished JSON) | 3 | 1.67 | run 32: S-207, S-208 from the rest of the series (parts 1-13 now all read; exhausted); | run 31 (new): S-197 (#1), S-199 (#11), S-200 (#10); anonymous, credibility 'anecdote'; one source family when judging confidence |
| Dnevnik.hr (Nova TV news; Croatian original of the Glas Poduzetnika testimonies; gospodarstvo archive back to 2009; readable by curl, datePublished JSON; full text in the articleBody JSON) | 8 | 0.63 | run 38: S-236 (Nov 2009 'Novac' piece, ~30 debtors) via a Serbian/Croatian payment-first query; 2 Dnevnik-aimed searches gave logged pieces and S-231's Jan 2010 follow-up (same person); | run 37: S-231 (Nov 2010 joiner, '<p>' lines) from 2 searches; the index holds few 2011-2013 pieces; run 36: S-229 (2010 unpaid-invoice piece on a souvenir maker) via a Serbian query; a snowball gave 0; | run 31 (new): S-198 (Velika Gorica cleaning firm); same piece carries S-197's case |
| Primicias (primicias.ec, Ecuador; full text is in the articleBody JSON, the '<p>' lines are cut) | 1 | 1.0 | run 31 (new): S-201 via an open-web Spanish failure query |
| Top Channel (top-channel.tv; readable with curl, '<p>' lines) | 2 | 0 | run 25: crime and seized-asset news; stop (data only); | run 24: market data only (lockboxes, July 2026 occupancy, draft registration law) |
| Bosnian news (Bljesak.info, Klix.ba, N1 BiH; readable by curl; Bljesak 'Promotivni tekst' pages are advertorials) | 4 | 0.5 | run 22: 0 (Hit Booker again); run 21: 0 from 2 (Hit Booker promo = S-128's business; S-133's article again); run 20: S-128 (Mostar villa agency, 2026), S-133 (Sarajevo host, 2018); new country source |
| Romanian business news (StartupCafe.ro; readable by curl; 'Business CheckIn' is a Banca Transilvania-sponsored series, rule 57) | 8 | 0.5 | run 33: S-217 (Cleany 2019 blitz interview, via a zf.ro query); run 24: 0 (closure query gave tax guides); stop StartupCafe (rule 58); | run 23: S-146 (Filip Decor, rel 3) from 2 series searches; run 22: S-139 (Social Spot, 2026 'Business CheckIn' interview) from 2 searches, plus 1 failure-list search (zf/wall-street/hotnews) with 0; run 21: S-138 (Promar Textil, 2016, relevance 2) |
| Montenegrin news (CdM and bankar.me: Cloudflare-blocked; rtcg.me readable by curl, Latin text inside the Cyrillic URL; rtnk.me and standard.co.me give tourism-board data) | 5 | 0.4 | run 24: 0 (old association pieces); exhausted; | run 23: S-141 (TVCG Aug 2025, renters' association) from 2 searches; run 22: S-140 (RTCG July 2022, Budva owner) from 1 search; run 21: CdM summaries only (rule 2) |
| Bulgarian news (mediapool.bg readable by curl; capital.bg Cloudflare-blocked; 24chasa.bg paywalled; old-news.bnr.bg fails TLS; novinite.com English gives prices, not owners) | 7 | 0.43 | run 24: 0 from 4 (linen costs, closures, Rhodope guesthouses, shop closures); stop Bulgaria (rule 58); | run 23: S-143-S-145 from one Mediapool 2020 COVID piece (1 search); novinite Bansko/Sunny Beach and the guesthouse-cost search gave 0 |
| Kosovo news reposts (indeksonline.net readable by curl, carries RTK reports; telegrafi.com readable after stripping script/style, carries REL reports; koha.net and rtklive.com Cloudflare-blocked) | 4 | 0.5 | run 24: S-149 (Telegrafi repost of REL, Brezovica) from 2 searches; | run 23: S-142 (Agron Rudi, Bogë) from 1 search; the Koha Rugova piece is a lead only (gap 50) |
| Greek news (ekathimerini.com, kathimerini.gr: refused in allowed_domains; tovima.com English readable by curl, datePublished JSON; Al Jazeera English on Greece readable) | 7 | 0.29 | run 38: 0 from 2 (FTI and island-supplier queries: Proto Thema totals, logged pieces); stop; | run 37: S-234 (Al Jazeera, Lesvos agency), S-235 (To Vima, hotel foreclosures) from 2 open-web searches with no allowed_domains; Greece works for tour-operator and hotel-failure events, not for supplier profiles; | run 23: 2 refused, 1 with no owner |
| Macedonian news (sdk.mk, plusinfo.mk; readable) | 1 | 0 | run 22: occupancy and COVID-season pieces; no owner stories |
| How We Made It In Africa (howwemadeitinafrica.com; founder interviews with named mistakes; readable by curl, strip tags and keep long lines; datePublished JSON) | 6 | 0.33 | run 36: 0 from 4 (3 domain searches and a Fastizers follow-up; old-style /slug/id/ URLs redirect to page-not-found and some /p/ pages 404; most hits are Sub-Saharan makers); stop (rule 70(b)); | run 35 (new): S-226 (Vivo Activewear, Kenya), S-227 (Sourcing and Produce, Nigeria) from 1 of 2 domain searches; relevance 2-3 unless a North African or small-market importer |
| Gestión (gestion.pe, Peru; 'tendencias' founder Q&As; readable by curl with a browser user agent, datePublished JSON) | 2 | 0.5 | run 36: 0 (the query surfaced La Cámara instead); | run 35 (new): S-224 (Dante Oliveros, importer who lost a container over permits; course seller) |
| Vanguardia (vanguardia.com, Bucaramanga, Colombia; 'Nuestro talento' local founder profiles; readable by curl, text inline) | 2 | 0.5 | run 36: 0 (S-225 again; column's indexed items are 2023 crafts); stop; | run 35 (new): S-225 (Yo amo mi cama); short and promotional, no numbers |
| La Cámara (lacamara.pe; Lima Chamber of Commerce magazine; readable by curl, '<p>' lines, datePublished JSON) | 1 | 1.0 | run 36 (new): S-230 (Mesa Redonda toy importers' held containers, association claim) via a gestion.pe query |
| BalkanWeb (balkanweb.com; Albanian news; readable by curl, '<p>' lines; date in the page header text, e.g. '13 Shtator, 2025', no JSON) | 1 | 1.0 | run 37 (new): S-232 (Valbonë couple) via an Albanian open-web query |
| tportal.hr (Croatian news; retells RTL reports; readable by curl, '<p>' lines, datePublished JSON) | 2 | 0.5 | run 37 (new): S-233 (Topić family) via a Dnevnik query; a direct follow-up gave only S-233 again |
| Pet trade press (Pet Age) | 1 | 0 | distributor news, no small dealer |
| STR trade press (ShortTermRentalz, BizTimes, PhocusWire) | 2 | 0.5 | S-002 |
| YourStory (India SMB stories) | 1 | 1.0 | S-014; bot check, use search snippets |
| Faktoje.al (fact-checking site; "Përtej" features; readable by curl) | 6 | 0.33 | run 26: 0 (S-088 article again); run 15: 0 from 2 searches (S-088 article again; fiscal-package fact for gap 25); 2020 Vlorë COVID piece quoted bars and market stalls only (rule 26); run 14: S-088, S-089 from one 2019 article pairing a registered shop with an Instagram seller; other searches repeated it |
| Reporter.al (BIRN) reportage, esp. Gëzim Kabashi on Durrës (readable by curl) | 14 | 0.43 | run 26: 0 (2018 VAT-threshold opinion, 2019 INSTAT small-firm data; gap 54 context); run 17: 0 (market reportage query returned S-103 again); run 16: S-103 (2021 Selitë market reportage) from 3 searches touching reporter.al; run 15: S-097 (Sept 2026 Lagjja 1) from 8 searches touching reporter.al; Vlorë/Sarandë, hotel-supplier, Turkish-import and Tirana-host queries gave 0; run 14: S-090-S-093 from three articles (2025-2026 hosts, hotels); closures and NIPT searches 0 |
| Citizens.al (readable by curl) | 13 | 0.38 | run 27: 0 (2025 public-space and tower pieces; logged 2020 Myslym Shyri piece); run 26: 0 (logged 2020 pieces); run 16: 0 from 2 other-town searches (Vlorë, Shkodër/Korçë not indexed); run 15: first sellers, S-094-S-096, from two 2020 shock reportages (Myslym Shyri, Durrës beach), found via a closure query; runs 13-14: S-083, S-087, both buyer evidence |
| Balkan Insight (BIRN English; readable by curl) | 4 | 0.25 | run 27: 0 (tag pages, overtourism call-out, resort pieces); run 16: 0 from 2 (old property pieces, crime/tax news); run 15: S-102 (2019 Shëngjin feature); features name small owners on the Albanian coast and in Kosovo |
| MENA startup media founder profiles (The Startup Scene, Wamda; readable by curl) | 6 | 0.83 | run 17: 0 from 1; run 16: S-106, S-107 (2015 failure list), S-108 (Wamda) from 4 searches, all relevance 2-3; run 15: S-099, S-100 from the Fincart profile; vendor-PR app articles (Egyptian Streets) excluded under rule 3 |
| Blocked for curl (Kallxo, Médias24, kosovo-online.com, a2news.com: Cloudflare; Monitor /en/: WAF; web.archive.org: egress) | 3 | 0 | run 14: leads seen only via search index; not logged (rule 47) |
| Albanian/Kosovar business media (Euronews Albania, Scan TV, Shqiptarja, SeeNews, Kallxo, Koha, Telegrafi, Exit, Tirana Times, ADN; Monitor.al has its own rows) | 10 | 0 | run 12: Telegrafi 0 (podcast and event pages); run 11: 0 again; stats/reports, customs rules, smuggling news; SeeNews bot-checked |
| Reddit | 2 | 0 | not surfaced by WebSearch |
| Indie Hackers, IdeaProof | 2 | 0 | blocked or JS-only |
| Podcasts with Balkan founders (Endeavor Greece; run 12: Albanian Telegrafi podcasts "Think Big", "Rrugëtimi") | 2 | 0 | summaries only, VC, tech and career guests; no shop owners |
| Portuguese business/lifestyle media (NiT, Observador, ECO) | 1 | 0 | run 7: makers and sponsored content |
| Turkish- and Greek-language open web (supplier and host-supply stories) | 2 | 0 | run 10: listings and Airbnb corporate history only; rule 40 |

## Learned rules

1. **Skip supplier/forwarder blogs written as first-person "I lost $X" stories**: anonymous content marketing. (run 1)
2. **Bot-checked pages** (Indie Hackers, YourStory, usaid.gov, PhocusWire): run one follow-up WebSearch on the exact
   title, record details as "read via search index", never fill gaps by guessing. (run 1)
3. **Generic "COD refusal rate" queries return vendor marketing**; search operator-written pieces instead. (run 1, confirmed run 2 for Romania)
4. **Albanian-language failure queries return statistics, not stories**; use named businesses, founder interviews and
   Balkan media; keep 1-2 Albanian queries per run as exploration. (run 1)
5. **Cap at ~15 searches per run and fetch only pages with a named person/business.** (run 1; run 2 kept to 12 searches + page fetches)
6. **Prefer list pages and transcripts over show notes**: Failory's failure list and Side Hustle School transcripts gave
   6 detailed stories in run 2 with no extra searches. (run 2)
7. **Buyer-behaviour threads** (hosts describing their own buying) are logged as stories with model "other", outcome
   "mixed" and business starting "Buyer evidence:"; they may support lessons about demand but never count as seller
   successes/failures. (run 2)
8. **Skip VC-funded or quick-commerce stories (relevance ≤2)** unless the lesson is about a small seller (skipped Pop Market, Lidyana). (run 2)
9. **Stylised, first-name-only podcast stories are "anecdote"** and may never be the only evidence for a lesson (S-018). (run 2)
10. **One article can hold several stories**: dedupe on business+person; the same URL is allowed for different businesses (S-019/S-020). (run 2)
11. **Failures still skew to US/UK.** Run 3 must spend at least 3 searches on Balkan/Albanian failures through K2.0, UN Women,
    local-language named-business queries, not on Failory. (run 2)
12. **Check the source URL loads before logging a story** (`curl -s -o /dev/null -w "%{http_code}"`). A story whose
    only page is dead (Loomed NOLA, 404) is not logged even if the search index still shows its text. (run 3)
13. **Balkan failure stories surface as local-language "confession" news** (Serbian "ispovest", news retelling Reddit
    posts), not through English e-commerce queries, K2.0 or UN Women. Run 4 spends at least 3 searches on
    sr/sq/mk confession-style queries naming a shop type (online shop, Instagram shop, boutique, importer). (run 3)
14. **Low yield in run 3 (1 story with relevance 4-5).** Run 4 must: (a) stop after 2 zero-yield searches on the same
    gap and switch gap; (b) put at least 50% of searches in local languages (sq, sr, mk, tr, fr for managers);
    (c) keep 1 search for a snowball lead from the previous run (Bohochic Dreamer, La Conciergerie). (run 3)
15. **Side Hustle School is a US side-hustle source**: max 1 query per run, and only keep episodes about supplier,
    wholesale/B2B or import problems; 7 of 9 transcripts read in run 3 were irrelevant. (run 3)
16. **Respect the search cap.** Run 3 used 21 searches (cap ~15) chasing dead ends; count searches as you go and stop
    a line of inquiry after 2 empty results. (run 3)
17. **Use the biznis.rs "99 najuspešnijih" series for Balkan seller stories**: named owners, official revenue
    (CompanyWall) and a ranking table of similar micro firms on the same page. It gave 3 Balkan stories in run 4 when
    9 other searches gave 0. Remember the series excludes loss-makers, so it is success-biased. (run 4)
18. **Harvest episode slugs from one La Conciergerie (Ausha) page** instead of searching per topic: each page embeds
    descriptions of ~20 other episodes; read the target's description from the `3c:T` payload (look for
    "CHAPITRES"). Episodes by the podcast host count as the same person as S-027 (do not log as a new story). (run 4)
19. **Open-web confession queries are exhausted for Balkan failures** (run 4: 0 from 4 queries in sr, sq, mk, hr/bs).
    Run 5 spends at most 2 searches on Balkan failures, both domain-restricted (allowed_domains: kurir.rs, blic.rs,
    biznis.rs, telegrafi.com, top-channel.tv) or on biznis.rs "stečaj" coverage, and at least 1 more on failures
    elsewhere (Failory list) so failures are not skipped. (run 4)
20. **Gaps that need primary research go to the user, not more searches**: gap 2b/12 (who owns linen in Tirana flats)
    returned only listings and rankings 3 runs in a row; list the named managers in `gaps.md` for the user to call
    and spend at most 1 search per run on it. (run 4)
21. **Search Balkan trade-fair coverage for supplier stories**: biznis.rs reports from the Belgrade HORECA fair quote
    several exhibitors (makers, importers, distributors) with numbers in one article (S-034, S-035 from one search in
    run 5). Ranking-table queries for "99 najuspešnijih" mostly return tables; use at most 1 per run. (run 5)
22. **Albanian failures come from Monitor.al closure surveys**, found with a domain-restricted Albanian query
    (allowed_domains monitor.al, telegrafi.com, top-channel.tv, shqiptarja.com). Stories from one survey article
    are logged separately (rule 10) but count as one source for a lesson's confidence, and shock-driven closures
    (earthquake, COVID) must be labelled as such in the lesson. (run 5)
23. **Company service pages are offers, not outcomes**: log a manager's or competitor's page only as "Buyer evidence:"
    or "Market evidence:" with outcome "mixed", relevance at most 4, and never as a seller success; quote only what
    the page states. (run 5)
24. **Albanian B2B seller stories come from Monitor.al supplier interviews** ("Flet <name>, administratore e <company>"),
    found with a monitor.al-restricted Albanian query naming the buyer sector (hotele, HORECA, Airbnb, tekstile). They are
    self-reported and often promotional: log them with credibility "self-reported", quote only what the owner says,
    and treat claims about buyers ("Airbnb owners want quality") as a seller's claim, not buyer evidence. (run 6)
25. **Check allowed_domains before searching**: blic.rs and poslovni.hr are refused and make the whole search fail; use
    biznis.rs, kurir.rs, nova.rs, n1info.rs, monitor.al, telegrafi.com, failory.com. Medium (Authority Magazine) and the
    Faire blog are bot-checked; if the rule-2 follow-up search returns only a summary, do not log the story. (run 6)
26. **Survey articles hold several shop types; log only sellers** (retail, import, B2B) with a stated reason for closing,
    and skip bars, cafés and services even when named (run 6: 3 of ~20 named owners in the 2018 survey logged). (run 6)
27. **Monitor.al sector features quote several named Albanian sellers in one article** (run 7: the 2018 feature
    "Biznesi i vështirë i shitjeve online" gave S-051-S-053 when closure-survey and supplier-interview queries gave 0).
    Search monitor.al for features on a trade (online retail, textiles, importers) with words like "aktorët e tregut"
    or "tregon për Monitor"; log each named seller (rule 10), count the article as one source, and treat market-wide
    claims ("30% of clothing returned") as the sellers' estimates. (run 7)
28. **Archived donor stories**: old USAID pages survive on webarchive.library.unt.edu; insert `id_` after the timestamp
    in the URL to get the raw page. Log the year the story describes, mark donor stories "self-reported" (donor PR),
    and check whether the firm still exists before the plan relies on it. (run 7)
29. **Check names before fetching podcast episodes**: Side Hustle School re-features earlier guests (run 7: episodes
    3548 and 3310 were S-025 and S-011). Grep `stories.jsonl` for the person or business named in the snippet first.
    Advertorials (pages labelled "Advertorial", "(P)" or "publicitate") are company offers under rule 23. (run 7)
30. **Run 7 logged 5 stories (aim 8-15).** Run 8 must spend at least 4 searches on Monitor.al sector features (rule 27)
    and at most 1 each on Temu, Portuguese or Romanian open-web queries, which gave no seller outcomes. (run 7)
31. **Monitor.al rental-market features quote named Tirana hosts, managers and fit-out firms** (run 8: one query gave 4
    stories from 2 articles). Search monitor.al for "qira ditore" / Airbnb features and read to the end: the host
    cases sit under sub-heads like "A ia vlen?!" and "Tendenca". Log hosts as "Buyer evidence:" (rule 7) and firms as
    "Market evidence:" (rule 23); first-name-only hosts are "anecdote" (rule 9). (run 8)
32. **Unescape Monitor pages before reading**: curl + sed leaves HTML entities (&euml;) and a long JSON-LD block. Pipe
    through `python3 -I -c 'import sys,html;print(html.unescape(sys.stdin.read()))'` and start reading at "Publikuar më";
    grep for a keyword with 1,500 characters of context to find case stories in long features. (run 8)
33. **Prishtina Insight (BIRN) carries Kosovo small-business stories in English** and loads with curl; search it with
    allowed_domains prishtinainsight.com (it gave the first Kosovo failure, S-054, when Kosovo outlets in Albanian gave 0
    in runs 4 and 7). Its PDF back issues (2009-2013) are old; prefer "-mag/" articles. (run 8)
34. **Run 8 failures were thin (1 failure from 3 failure searches, 0 from Bulgarian and Romanian open-web queries).**
    Run 9 spends its failure searches on domain-restricted sources that have produced failures (Prishtina Insight,
    monitor.al closure and rental features, failory.com), not on new-language open-web confession queries. (run 8)
35. **Check translated "confession" stories for their real country**: Kurir's "Sergej" piece (run 9) used dinars but
    described a Moscow purchase and the 17 August 1998 crash, so it is a retold foreign story; skip such pieces unless
    the country, name and business are clear. (run 9)
36. **Forbes Srbija's "mali biznis" section carries named Balkan failures with details** (run 9: S-065, S-066 from 2
    searches when 5 Kosovo/Albanian failure searches gave 0). Search with allowed_domains forbes.n1info.rs (and
    forbes.n1info.ba for Bosnia) using "propao", "zatvorila", "kraj"; it loads with curl. Spend at least 1 failure search
    per run there. (run 9)
37. **Monitor rental-market features are exhausted for new host stories** (run 9: both queued rental queries returned
    only S-057-S-060 and data). Use at most 1 Monitor rental query per run, for data on operators (gap 23), not for
    host stories. (run 9)
38. **Monitor.al sector features work for many trades, not just online retail** (run 10: used-clothing, furniture and
    sanitary-ware features gave 7 Albanian stories from 3 searches). Search monitor.al for trades that sell to
    short-term-rental owners or households (furniture, sanitary ware, appliances, home textiles) and read the "Flet
    <name>" interview box at the end. Log importers' market claims as "Market evidence:" (rule 23). (run 10)
39. **Forbes Srbija "mali biznis" failure queries now mostly return S-065/S-066** (run 10: 2 searches, 1 new story from an
    older group piece). Use at most 1 per run there, with new words (uvoznik, dobavljač iz Turske, lager) and skip
    articles already logged. (run 10)
40. **Turkish- and Greek-language open-web queries return listings, not stories** (run 10: 0 from 2). For Turkish-supplier
    experience, search Balkan importers' interviews (Forbes Srbija, biznis.rs, Monitor) instead of Turkish sites. (run 10)
41. **Old Monitor features re-quote people already logged** (run 10: Valer Pinderi = S-010 person, gjejevete.al = S-053):
    grep `stories.jsonl` for each name before logging, and log only new names. (run 10)
42. **Name a Tirana shopping street or Monitor's trade-series wording in monitor.al queries** (run 11: "Bardhyl / Myslym
    Shyri ... pronarët tregojnë" and a household-goods query surfaced three features with named sellers, S-077-S-079,
    when 12 other searches gave 0). Grep each name in `stories.jsonl` first (rule 41), and skip named owners who give no
    reason for closing (rule 26: Flutura Muço). (run 11)
43. **Run 11 was thin (3 stories, all Monitor; 0 from 12 other searches).** Forbes Srbija, Prishtina Insight and
    open-web Balkan/English queries are exhausted for now: run 12 spends at most 1 search on each, puts at least 6 of
    ~12 searches on monitor.al (rules 38, 42), and tries one new Albanian source type (a podcast or YouTube interview
    series with Albanian shop owners, read via search index) as exploration. vijesti.me is refused like blic.rs. (run 11)
44. **Monitor features about a shock (lockdown, a missed tourist season, informality) quote named sellers when trade-name
    and street-name queries return only logged articles** (run 12: the 3 new stories, S-080-S-082, came from a 2021 toy
    feature, a 2022 e-commerce feature and a Nov 2025 tourism-stock feature, while 6 other monitor.al queries repeated
    logged articles). Search monitor.al with shock words (stok, magazina, mbetën pa shitur, pandemia, sezoni zhgënjen,
    informaliteti) plus a trade, and grep names first (rule 41). Albanian podcasts on Telegrafi ("Think Big",
    "Rrugëtimi", "Telegrafi për Biznes") host tech, career and big-business guests: drop them. (run 12)
45. **Gap 1 (an Albanian/Kosovar online, importer or B2B failure) has had no new story for 2 runs** (runs 11-12: 0 from
    6 failure searches; the last was S-070, a Tirana used-clothing shop, run 10). From run 13 spend at most 1 search per run on it and record it in `gaps.md` as a question for the
    user's accountant and courier contacts (rule 20). Use the freed searches on lessons still at low confidence (L-007,
    L-024, L-039, L-041) with any small-importer story at relevance 3 or more. Run 12 logged 3 stories (2 at relevance
    4-5, 1 at relevance 2): not low yield by the rule, but far below the 8-15 aim. (run 12)
46. **Low yield in run 13 (1 new story with relevance 4-5, a buyer-evidence piece; 0 seller stories at relevance 4-5).**
    The three queued monitor.al shock queries and three other monitor.al queries returned only logged articles and large
    firms' "Flet" interviews (JYSK, FPM, LC Waikiki): Monitor's indexed small-seller features look exhausted. Run 14 puts at
    most 4 of ~12 searches on monitor.al, at least 4 on new Albanian/Kosovo source types (citizens.al, reporter.al,
    kallxo.com, Monitor's English magazine), and reads the full body of any feature that names a person before
    dismissing it. Log large chains' interviews only as relevance 2 market evidence and never count them toward the
    low-yield threshold. Open-web English queries for L-024/L-039/L-041 (Turkish supplier, copycats) return listings and
    US counterfeit stories: hand L-039 and L-024 to the user's Turkish suppliers (rule 20) and spend no more than 1 search
    per run on them. (run 13)
47. **New Albanian source types work: Reporter.al (BIRN) reportage and Faktoje.al features** (run 14: 6 Albanian stories,
    S-088-S-093, from 4 articles when Monitor English, Kallxo and Kosovo outlets gave 0). Reporter.al reportage by Gëzim
    Kabashi quotes named Durrës hosts, administrators and hotel managers; Faktoje pairs a registered shop with an online
    seller. Run 15 puts at least 4 searches there, and at most 3 on monitor.al. Do not fetch kallxo.com or medias24.com
    (Cloudflare) or web.archive.org (blocked by egress); log a lead seen only in a search summary as a gap for the user,
    never as a story (rules 2, 25). Monitor's /en/ pages are WAF-blocked: fetch the same slug without /en/. (run 14)
48. **No new failure in runs 12-14 (0 from 9 failure searches), and mixed stories (52) now outnumber successes (22) and
    failures (19) together.** Struggling-but-open sellers (S-088) and buyer evidence are useful but do not test failure
    lessons. Run 15 keeps 3 failure searches but words them as closures in the new sources (Reporter.al/Faktoje "mbylli",
    "falimentoi", "hoqi dorë") plus 1 in a new COD market with an operator-written press (e.g. Tunisia or Egypt in
    French/English) for L-007 seller numbers, and drops Kosovo open-news outlets (koha, insajderi, indeksonline). (run 14)
49. **Shock reportage and founder profiles find stories when closure queries do not** (run 15: a Citizens.al closure query
    surfaced two 2020 shock reportages that walk a named street or beach district and quote 3 Albanian sellers, S-094-S-096;
    a MENA startup-media profile gave an Egyptian founder's failed online shop and COD cash-lag evidence, S-099, S-100; a
    Balkan Insight English feature gave Shëngjin market evidence, S-102). Run 16: at least 2 searches on Citizens.al
    reportage in other towns (Vlorë, Shkodër, Sarandë, Korçë) and label shock-driven stories as such (rule 22); 1-2 on
    Balkan Insight English features about the Albanian coast; 1 on MENA startup founder profiles (thestartupscene.me,
    wamda.com) for failures, since founders often name an earlier shop that failed; at most 3 on reporter.al/faktoje.al
    (Vlorë/Sarandë and Tirana-host reportage is not indexed there) and at most 3 on monitor.al. Count stories still open
    after a shock as mixed, not failure. Egyptian/Gulf COD-app articles are vendor PR (rule 3). (run 15)
50. **Search-index titles in English can point to unlogged Albanian Monitor features** (run 16: a Sarandë/Ksamil query
    returned the English title "Daily rental homes have increased so much that less is being earned"; its Albanian slug
    gave a Tirana flat manager and PikHost, S-104, S-105, after rule 37 had called Monitor rental features exhausted). When a
    monitor.al result shows a /en/ title, fetch the same slug without /en/ (rule 47) and grep names first (rule 41). Rule 37
    is relaxed: up to 2 Monitor rental searches per run, worded with English title words. Citizens.al other-town reportage
    (Vlorë, Shkodër, Korçë) and Balkan Insight English features gave 0 from 4 searches: at most 1 each next run. MENA
    founder media yield only relevance 2-3 stories (VC or accelerator startups, rule 8): at most 1 search per run, for
    failure balance only. Run 16 logged 6 stories (3 at relevance 4-5, 2 of them from one article): not low yield by the
    rule, but below the 8-15 aim for the fourth run in five. (run 16)
51. **Low yield in run 17 (1 new story with relevance 4-5, S-111, an anonymous anecdote; 0 failures from 4 failure searches).**
    All 8 searches on Albanian sources (monitor.al English titles, reporter.al, citizens/faktoje, Albanian TV sites, English
    Albanian outlets) returned only logged articles or data: the indexed Albanian archive looks exhausted for new named
    sellers and hosts. Run 18: (a) at most 3 searches on Albanian sources, each with a new angle (a town, trade or year not yet
    in `stories.jsonl`), plus the 1 gap-1 search (rule 45); (b) at least 4 on Serbian and Croatian mainstream news about
    apartment owners and the businesses that serve them (kurir.rs, nova.rs, forbes.n1info.rs, novilist.hr), where run 17 found
    S-109-S-112; (c) word 2 of the failure searches as closures of host-service businesses in the region (laundries,
    apartment-management agencies, linen rental), not new-language e-commerce confessions (Spanish and Polish open-web
    queries gave vendor and fraud pages); (d) pages whose URL or label says "promo-sadrzaji", "promo", "(P)" or
    "sponzorirano" are advertorials: log them only as "Market evidence:", relevance 3 at most (rule 23); (e) skip Kurir/nova
    pieces that retell anonymous Reddit or Facebook posts (rule 35), but a reporter's own anonymous interviewee may be logged
    as "anecdote" buyer evidence; (f) count a refused search toward the ~15 cap and never put blic.rs or vijesti.me in
    allowed_domains (run 17 repeated the rule-25 error; total 16 searches, over the cap). (run 17)
52. **New-town angles on Albanian sources still work; buyer evidence is now crowding out seller stories** (run 18: a Theth/Valbonë
    guesthouse query and a Theth follow-up gave 4 Albanian stories, S-115-S-117, S-120, when Pogradec/Korçë, Ulcinj and Kosovo
    queries gave 0; all 8 new stories were buyer or market evidence and 0 failures came from 3 failure searches, the third run
    running). Run 19: (a) keep rule 51(a) but name a tourist town or valley not yet in `stories.jsonl` (Kelmend/Lëpushë, Berat,
    Gjirokastër, Dhërmi, Velipojë), at most 4 Albanian searches plus the gap-1 search; (b) at least 2 failure searches worded as
    closures or sales of named guesthouses, small hotels or their suppliers in Albanian regional news, and 1 on Croatian/Serbian
    laundry or linen-rental closures in index.hr/novilist.hr news; (c) log at most 3 new buyer-evidence stories per run unless they
    answer an open gap's exact question (what hosts or guesthouses pay for linen, where they buy, how often), so the time goes to
    seller stories; (d) never put jutarnji.hr, slobodnadalmacija.hr, blic.rs, vijesti.me or poslovni.hr in allowed_domains (each
    refusal kills the whole search; run 18 lost 2 of 13 searches this way). (run 18)
53. **Inland heritage-town reportage works; failure searches have failed four runs running** (run 19: one Berat/Gjirokastër query gave
    4 Albanian stories, S-122, S-123, S-125, S-126, and a Dhërmi/Velipojë query surfaced a Valbonë piece, S-124, while 0 failures came
    from 5 failure searches, the fourth run with none; the only failure signal was a survivor's claim that many laundries close in 2-3
    years, S-121). Run 20: (a) word at most 2 failure searches as survivors talking about peers who closed ("mnogi zatvore", "shumë
    mbyllen", "many close within") in trade news on host-service businesses (laundries, cleaning, linen), since named closures are
    not indexed; spend 1 more on a failure-rich source outside the region (Failory or Side Hustle School supplier/inventory
    episodes, rules 6, 15) so failure lessons get fresh evidence, and if all 3 give 0, record it and do not add more failure
    searches that run; (b) keep up to 4 Albanian searches on inland towns not yet in `stories.jsonl` (Korçë/Voskopojë/Dardhë,
    Përmet, Leskovik, Lin, Tepelenë, Shkodër old town), worded "<town> bujtina/hotel pronari tregon investimi", and read every named
    owner in the article; (c) the buyer-evidence cap of rule 52(c) stands (3 per run); when an article names more hosts than the
    cap allows, put the extra facts in the gap they answer instead of logging them; (d) Macedonian open-web queries return Airbnb
    listings: skip North Macedonia unless a news domain is named in allowed_domains; (e) zadarskilist.novilist.hr is accepted and
    loads with curl; Croatian "otvorio/opremanje" queries return advertorials, so word Croatian searches around problems
    (unpaid bills, staff, closures). (run 19)
54. **Failure hunting has hit the limit of the indexed web; Bosnia and Croatian cleaning firms are the new seams** (run 20: 0 failures
    from 5 failure-worded searches, the fifth run with none; survivor-worded Croatian queries returned staff-shortage stories,
    S-129-S-131; one Bosnian query gave S-128 and S-133; Albanian inland-town searches gave 1 story from 5, after Korçë). Run 21:
    (a) spend at most 2 searches on failures, both harvests of known failure pages (Side Hustle School Failure Friday 'See also'
    links on wholesale, supplier or inventory, Failory list pages); do not write new open-ended closure queries in any language,
    and record the failure count in gap 20 as a known limit instead of adding searches; (b) up to 2 searches on Bosnian news
    (bljesak.info, klix.ba, n1info.ba) about apartment managers, hosts and the firms serving them, with the same buyer-evidence cap
    (rule 52(c)); (c) 1 search on Croatian regional news about cleaning or laundry firms serving apartment owners (L-048), logged at
    relevance 3; (d) Albanian inland-town owner searches are exhausted after Berat, Gjirokastër, Korçë and Voskopojë: at most 1 per
    run, and spend the other Albanian searches on new trade angles (cleaning firms, gap 45; couriers, gap 37); (e) facts seen only in a
    search summary (e.g. 'over 98% booked', '800 beds') may go into `gaps.md` marked "as reported in search results", never into a
    story; (f) Kallxo stays blocked: log its leads in `gaps.md` only. (run 20)
55. **Monitor's labour-shortage and service-trade features still hold unlogged named Albanian firms; snowball on interviewees' names**
    (run 21: a gap-45 query found Monitor's Dec 2024 cleaning-trade piece, S-134, S-135, and a search on the CEO's name found its
    Mar 2026 follow-up with two more firms, S-136, S-137, while 11 other searches gave 0 relevant stories; Bosnian, Croatian, courier,
    gap-1, Instagram-COD and failure-harvest queries are exhausted). Run 22: (a) up to 4 monitor.al searches on service trades that
    serve hotels and flats (cleaning, laundry, maintenance, hotel suppliers) using Monitor's series wording ("Në hall për",
    "mungesa e fuqisë punëtore", "tha për Monitor"), and for every named head in a hit, 1 follow-up search on that name (max 2 per
    run); grep names first (rule 41); (b) 1-2 searches on StartupCafe.ro for Romanian small hosts and their suppliers (new source; log
    large firms at relevance 2 only); (c) Bosnian and Croatian searches capped at 1 each (both seams gave 0 in run 21); Bljesak pages
    labelled "Promotivni tekst" are advertorials (rule 23); (d) cdm.me is Cloudflare-blocked: never fetch it, and try rtcg.me at most
    once (gap 48); (e) failures: keep the rule-54 limit (max 2 harvest searches) and record the count in gap 20; Side Hustle School and
    Failory lists are exhausted for import/wholesale failures, so use the 2 failure searches on new failure lists (e.g. Romanian or
    Serbian "firme închise"/"zatvorene firme" features naming owners) or skip them. Run 21 logged 5 stories (4 at relevance 4-5): not
    low yield, but below the 8-15 aim. (run 21)
56. **Low yield in run 22 (1 new story with relevance 4-5, S-140, buyer evidence from Montenegro; 2 stories in all; 0 failures for the seventh
    run).** Monitor's service-trade seam is exhausted (4 searches returned only the logged 2018, Dec 2024 and Mar 2026 cleaning pieces and
    S-046's interview); open-web name snowballs return registry pages (they work only inside monitor.al); Bosnian, Croatian (Reddit
    retellings, rule 35) and Macedonian news gave 0. Run 23: (a) at most 2 monitor.al searches, each on a buyer type not yet in
    `stories.jsonl` (small Tirana hotels, hostels), and no more service-trade or 'Në hall për' queries; (b) up to 2 searches harvesting
    StartupCafe.ro's 'Business CheckIn' founder-interview series for hospitality suppliers and managers (relevance 3 unless the firm is
    small and sells to hosts); (c) 1 rtcg.me search on recent (2025-2026) Montenegrin coastal owners, logged as buyer evidence under the
    rule-52(c) cap; (d) at least 3 searches on new countries or regions with English-language or readable news (Bulgaria via novinite.com,
    Kosovo mountain guesthouses via Balkan Insight/Prishtina Insight, Greek Epirus or Corfu via ekathimerini.com/keeptalkinggreece.com),
    since every Albanian and ex-Yugoslav seam has been worked; (e) failures: at most 2 searches, only on named failure lists in a new
    language (Bulgarian 'фалит', Greek 'έκλεισε η επιχείρηση' on a news domain), and if both give 0, stop; gaps 1, 20, 47 are now
    questions for the user's calls, not searches; (f) data found while searching (AirDNA monthly figures) goes into `gaps.md` and the
    plan, never into a story, and does not count toward yield. (run 22)
57. **Bulgarian and Kosovo news domains that load with curl give named owners; StartupCafe's 'Business CheckIn' is a bank-sponsored
    series** (run 23: a Bulgarian failure query on Mediapool gave three named small owners, S-143-S-145, and an indeksonline RTK repost gave
    a Bogë guesthouse voice, S-142, while Greek, Bansko, Brezovica and Monitor small-hotel searches gave 0; two searches were refused for
    ekathimerini.com and kathimerini.gr; 6 stories, 4 at relevance 4-5, still 0 failures for the eighth run). Run 24: (a) StartupCafe
    'Business CheckIn' profiles each promote Banca Transilvania loans: log them as self-reported at relevance 3 at most, note
    "bank-sponsored series", and spend at most 1 search on StartupCafe, on its news pieces rather than the series; (b) up to 3 searches on
    Bulgarian readable domains (mediapool.bg, dnevnik.bg, bnr.bg; not capital.bg, which Cloudflare blocks, nor 24chasa.bg, which is
    paywalled) for hotel and guesthouse owners on linen, laundry and staff costs, logged as buyer evidence under the rule-52(c) cap;
    (c) failures: 1 search on mediapool.bg small-owner closures, 1 on a new list, and stop there (rule 56(e)); (d) up to 2 searches on
    Kosovo mountain guesthouses through indeksonline.net and telegrafi.com (koha.net is Cloudflare-blocked; gap 50); (e) 1 rtcg.me search
    on another Montenegrin town's renters' association; (f) never put ekathimerini.com, kathimerini.gr, jutarnji.hr,
    slobodnadalmacija.hr, blic.rs, vijesti.me or poslovni.hr in allowed_domains; Greek news in English (keeptalkinggreece, greekreporter,
    tovima) gives rates and regulation, not owners: skip Greece unless a gap needs it; (g) a 2020 COVID article is one source however many
    owners it quotes: count it once when judging confidence (rule 22). (run 23)
58. **Radio Evropa e Lirë's Albanian human-interest profiles are a new seam; the Bulgarian, Montenegrin and Romanian seams are spent**
    (run 24: 4 evropaelire.org searches gave S-147, S-148, S-150 and a Telegrafi repost of a REL report gave S-149, while 4 Bulgarian,
    1 rtcg, 1 StartupCafe, 2 Rugova and the Albanian-TV laundry searches gave 0; 4 stories, 3 at relevance 4-5; 0 failures for the
    ninth run, but S-150 is a near-failure from REL's 'returnee disappointed' angle). Run 25: (a) up to 4 evropaelire.org searches on
    returnee hosts and small businesses in areas not yet in `stories.jsonl` (Shkodër, Pukë, Dibër, Përmet, Kelmend, Zadrima), read with
    curl | grep '<p>'; respect the buyer-evidence cap (rule 52(c)) and spend the rest on sellers; (b) 1 failure search on REL's
    returnee-disappointment angle and 1 on REL's Kosovo desk (small shops vs online/Temu), then stop failures (rule 56(e)); (c) no more
    Bulgarian, Montenegrin (rtcg) or StartupCafe searches unless a gap names them; (d) up to 2 Top Channel searches for Tirana/Durrës
    hosts and managers (data go to gaps, rule 56(f)); (e) never fetch old-news.bnr.bg (TLS fails; never bypass) or rtklive.com
    (Cloudflare); strip script/style before reading telegrafi.com; (f) if a founder page returns 404, do not log it, even when a search
    summary describes it (rule 2). (run 24)
59. **REL is now the best seam, but it is success-biased and its failure wording is spent** (run 25: 8 stories, 6 at relevance 4-5,
    from 9 REL searches on makers, returnees, Kosovo mountains and the Skopje and Montenegro desks, while 2 REL failure-worded searches,
    the Fishtë snowball, Theth supplies, Rugova and Top Channel gave 0; 0 failures for the tenth run). Run 26: (a) before searching,
    harvest the 'see also' links at the foot of REL pages already read (one fetch each, grep names first, rule 41), then up to 2
    searches on makers and small sellers who sell direct or online (S-155, S-156 pattern); (b) up to 3 searches on REL desks not yet
    worked (Montenegro's Albanian towns Ulcinj/Tuz, North Macedonia's Tetovë/Gostivar, Kosovo's Deçan/Junik/Dragash), buyer evidence
    under the rule-52(c) cap; (c) 1 search for gap 54 (a rule change that squeezed Albanian or Kosovo hosts); (d) failures: no REL
    failure wording; at most 1 failure search, and only on a new source type (court or bankruptcy notices reported in news, or a
    Kosovo/Albanian podcast with a named founder who closed), then stop (rule 56(e)); (e) no more Top Channel searches (data only;
    2 uses, 0 stories); (f) read REL pages with a <p>-paragraph extractor that strips script/style; the first datetime attribute is the
    publication date; (g) maker stories (shoes, bakery, ice cream) are relevance 3-4 at most: they test lessons on capital, grants,
    direct selling and labour, not host demand, so never let them push buyer-side gaps aside. (run 25)

60. **REL's off-target result lists find more stories than its targeted queries; its 'see also' blocks are thin, and the playbook now
    leans on one outlet** (run 26: 9 stories, 4 at relevance 4-5, all from evropaelire.org; 6 of the 9 came from articles that appeared in
    result lists of queries aimed elsewhere; the see-also harvest of 8 pages gave 4 links and 1 story; gap-54, Kosovo-guesthouse, hotel-labour,
    small-capital and court/bankruptcy failure queries gave 0; 0 failures for the eleventh run, 38 S / 22 F / 107 M). Run 27: (a) up to 4
    REL searches on textile makers, cleaning or laundry firms and fair reports that name several small sellers (S-160, S-165, S-162
    patterns), and read every named small owner in the result list, not only the target article (grep names first, rule 41); (b) 1 search
    for gap 56 (diaspora flat owners as remote buyers, L-051); (c) 1 search for gap 54 worded around Albania's accommodation VAT or tourist
    tax, since REL has no Albanian short-term-rental rule story; (d) failures: 1 search on monitor.al closure surveys from 2025-2026
    ("mbyllën aktivitetin", "çregjistruan", with a year), the only source that ever gave named Albanian closures (rules 22, 26), then stop;
    (e) at least 3 searches outside REL on sources not used since run 20 (Euronews Albania year-end reports, BIRN English, Citizens.al with a
    2025-2026 angle), so the playbook does not rest on one outlet; (f) no REL 'see also' harvest again (one per 10 runs at most); (g) a
    pre-2020 REL article is relevance 3 at most unless it answers an open gap. (run 26)
61. **Euronews Albania's regional tourism desk is the new seam; REL has thinned; the first failure in twelve runs came from rule
    enforcement, not a closure search** (run 27: 18 searches; 4 Euronews searches gave 4 stories at relevance 4, S-169-S-172, while 7 REL
    searches gave 1 relevance-3 story, S-168, and the monitor.al failure search, both gap-56 searches, the gap-54 VAT search, BIRN English,
    Citizens, a Moldova/Georgia COD search and an Instagram-COD search gave 0; the only failure, S-172, came from a Theth guesthouse query,
    not a failure-worded one; 40 S / 23 F / 109 M; gap 57 closed: 4 relevance-4 stories from a non-REL outlet). Run 28: (a) up to 4
    euronews.al searches on towns and regions not yet in `stories.jsonl` from that outlet (Vlorë/Sarandë/Ksamil, Berat/Përmet, Shëngjin/Lezhë,
    Velipojë), worded '<town> <bujtina|hotel|apartamente> pronari sezoni <year> rezervime', reading every named manager; read pages with the
    '<p>' extractor and take the date from the "datePublished" JSON (the page text has none); (b) 1 search for gap 58 (Paketa e Maleve
    legalisation and which guesthouses qualify) and 1 for gap 56 on Euronews or Shqiptarja; (c) failures: the one failure search goes to
    Euronews Albania worded as rule enforcement or a closure with a named owner (demolition, licence, fine, 'mbylli dyqanin'), since
    enforcement news is where the only recent Albanian host failure came from; (d) REL: at most 3 searches, only on topics REL alone
    covers (Kosovo and Macedonian desks); (e) Euronews buyer reports count toward the rule-52(c) cap (3 per run) unless they answer an open
    gap's exact question (S-172 answered gap 54); (f) facts about rules (law 83/2026, tax-office plans) go into `gaps.md` and the plan with
    their URLs, never into a story on their own. (run 27)
62. **Inland towns still yield on Euronews; the coast gives only data; add ABC News Albania; all-mixed runs are a warning** (run 28: 14
    searches; 5 stories, all relevance 4 and all mixed: the Berat/Përmet/Korçë query and a shared euronews/abcnews/tvklan Gjirokastër query gave
    2 each and the Euronews failure query 1, while 3 coastal Euronews queries, gap-56, gap-58, rules, Temu, English-entrepreneur, 2 REL and
    1 Serbian query gave 0; 40 S / 23 F / 114 M). Run 29: (a) up to 3 searches on ABC News Albania (abcnews.al) regional reports, alone or
    with euronews.al, naming an inland town or Golem; read every named administrator; (b) up to 2 Euronews searches, inland towns only (Korçë,
    Pogradec, Përmet, Berat, Gjirokastër, Shkodër), including /en/ pages; no more coastal Euronews queries (Sarandë, Vlorë, Velipojë, Himarë:
    0 from 4 in runs 27-28); (c) the one failure search goes to abcnews.al worded as a named owner closing; (d) gaps 56, 58 and 59 are now
    user's-call questions: no more searches on diaspora buyers, legalisation counts or restock timing; (e) at least 3 searches for
    seller-side stories (a small Albanian or Kosovo importer, wholesaler or B2B supplier to hotels) on outlets other than REL, because
    runs 27-28 logged 7 buyer/market stories and only 2 sellers (S-168, S-177); (f) when a run's new stories are all mixed, say so in the changelog
    and give the next run at least 4 seller- or failure-aimed searches; (g) a regional association head or tax official is market evidence
    (rule 23) and counts toward the rule-52(c) cap unless it answers an open gap's exact question (S-176 answered gap 58). (run 28)
63. **Seller stories now come from outside the region; Albanian outlets give only buyer evidence and data** (run 29: 13 searches; 8 stories,
    4 at relevance 4-5, 5 S / 0 F / 3 M; an open-web Spanish bedding query and an Infomercado 'quebró' query gave 2 Latin American seller
    stories each, a Tbilisi-importer query gave 2 Georgia Today owner blogs, and the Euronews /en/ administrator query gave 2 inland buyer
    reports, while 3 ABC News searches, the Albanian hotel-textile supplier, Kosovo Turkish-importer, Shkodër, Albanian Instagram-seller and
    Svaneti snowball queries gave 0; the 3 failure-aimed searches gave no outright failure). Run 30: (a) up to 3 searches on Infomercado
    (infomercado.pe) and other Latin American founder media for small importers and B2B suppliers to hotels, worded around a first import
    or an earlier business that failed ('importó', 'primer pedido', 'quebró', 'proveedor de hoteles'); log relevance 3 unless the seller is
    an importer, a home-textile seller or a hotel supplier (then 4); (b) up to 2 Georgia Today searches on mountain guesthouses and village
    shops (Svaneti, Kazbegi), relevance 4 only for guesthouse or supplier economics comparable to Theth/Valbonë; (c) 1-2 Euronews /en/
    inland searches; ABC News stops (0 from 3 in run 29; 1 story from 5 uses) unless a gap names it; (d) the 3 failure-aimed searches go to
    Latin American and Georgian sources, where founders name an earlier failure with a reason; a failure inside a recovery story is logged
    as mixed (or success when the later business is the subject) and its failure facts must still carry a stated reason (rule 26); (e) at
    most 2 searches on Albanian/Kosovo seller-side angles, each with a named trade not tried before (e.g. hotel-equipment shops in Korçë or
    Shkodër); 3 seller-side Albanian/Kosovo queries gave 0 in run 29; (f) Albanian buyer reports stay under the rule-52(c) cap (3 per run);
    (g) a blog by an owner on a news site (Georgia Today columns) is source_type "social", credibility "self-reported". (run 29)
64. **Infomercado is the seller seam; Georgia is spent; Albanian seller-side searches keep failing** (run 30: 14 searches; 8 stories, 7 at
    relevance 4-5, 4 S / 0 F / 4 M; Infomercado domain queries on import failures and representation gave 4 stories and an open-web Spanish
    home-textile query gave 2 more (one Infomercado); the two Euronews inland queries gave 1 buyer report each; Georgia Today (2), Albanian
    seller-side (2), Moroccan French linen, Colombian COD and the La Nación/La República failure query gave 0; still no outright failure for
    the third run). Run 31: (a) up to 4 infomercado.pe searches worded around a named cause of loss ('perdí el contenedor', 'proveedor me
    estafó', 'pocos clientes', 'clientes no pagaban') or a B2B importer/hotel supplier; grep names first (rule 41); 50+-shop chains such as
    Platanitos are relevance 2 and are not logged; (b) no more Georgia Today searches (0 from 2; its useful columns are one family's, S-179);
    (c) 1-2 Euronews searches: one for gap 66 (inland road closures) and one inland buyer search, under the rule-52(c) cap; (d) Albanian and
    Kosovo seller-side searches: 0 from 5 in runs 29-30, so at most 1 per run and only on a named firm, trade fair or association, never on
    generic trade words; (e) skip open-web Spanish COD-refusal queries (coach blogs, rule 3) and Moroccan linen queries (directories) unless
    a named founder is known; (f) a founder Q&A in a lifestyle slot (Caras Like) is source_type "interview", credibility "self-reported",
    and cannot raise a lesson's confidence on its own; (g) when a news piece retells a podcast (Tampodcast, Negocios & Franquicias), name
    the podcast in notes and count the pair as one source; (h) a failure inside a recovery story counts toward gap 20 only when the failure
    has its own stated cause (S-189 yes; S-186's container loss has no stated cause). (run 30)
65. **The Balkan failure seam is lobby testimony; Infomercado still carries the sellers; Albanian seller-side searches stay at 0** (run 31:
    18 searches; 11 stories, 3 at relevance 4 (S-197, S-203, S-204), 3 S / 2 F / 6 M; a Serbian/Croatian 'lost main buyer' search led to
    Glas Poduzetnika's 2020 inspector testimonies (Dnevnik.hr, Total Croatia News), which gave the first outright failures since run 27
    (S-197, S-199) and new L-054; 4 Infomercado searches and 2 open-web Spanish queries gave 6 Latin American stories; Euronews (2), HORECA
    Tirana and Artatex (2 Albanian/Kosovo seller-side, 0 from 7 over runs 29-31), Turkish, customs-retention, hotel-linen distributor and
    Croatian laundry queries gave 0). Run 32: (a) read the unread parts of the TCN 'Beware the Croatian Inspector' series once (one search
    plus page reads), log only cases with a closure or a loss and a stated cause, credibility 'anecdote', and treat the whole series as one
    source family when setting a lesson's confidence; (b) 1 search for gap 67 (an Albanian or Kosovo seller fined or with goods held over labels
    or fiscal invoices), then the question goes to the user's accountant; (c) up to 3 Infomercado/Latin American searches, one for gap 65;
    (d) no more Euronews inland-buyer searches unless a gap names a new town or event (0 from 2 in run 31; buyer evidence is ample, rule
    52(c)); gap 66 needs no more searches; (e) Albanian/Kosovo seller-side searches pause for 2 runs (0 from 7 in runs 29-31) unless a named
    firm turns up in another story; (f) when one article names two owners with separate businesses, log the more relevant one and name the
    other in notes, since IDs must not share a URL in new entries (S-201/Marco Sánchez); (g) a lobby's or association's collected
    testimonies are 'anecdote' even when a national outlet prints them. (run 31)
66. **Low yield in run 32 (1 new story with relevance 4-5, S-205; 8 stories in all, 3 S / 0 F / 5 M). Infomercado has thinned; the inspector series is
    spent; counterparty failures are the new failure seam** (run 32: 16 searches; 3 Infomercado domain searches gave 0 after 4 strong runs; the rest of
    the TCN series gave 2 anecdotes at relevance 2-3; the two best finds, S-205 and S-206, are stated-cause losses when a channel or a big buyer
    failed or left, and both came from result lists of queries aimed elsewhere (a Romanian closure query and a Polish linen query); 2 of 16
    searches resurfaced already-logged firms under other URLs (Promar = S-138, Limalinen = S-178)). Run 33: (a) Infomercado at most 1 search, and
    stop it if that gives 0; no more Glas Poduzetnika or TCN inspector searches; (b) the 3 failure-aimed searches are worded as counterparty or
    channel failures ('marketplace went bankrupt', 'client went bankrupt and did not pay', 'kupac bankrotirao', 'klient zbankrutował',
    'distribuidor quebró y no pagó') in Central/Eastern European and Balkan languages, and in English for founders' posts; (c) at least 4 searches
    for sellers to hotels, guesthouses or flat managers in the Balkans and Central/Eastern Europe through named business press (biznis.rs news
    interviews, Forbes Polska, Forbes Srbija/Hrvatska, Novi list), starting with the queued Liteks M lead; a home-textile or hotel-supply seller
    from those regions is relevance 4, a large mill relevance 2; (d) before logging, grep both the business name and the article's slug words in
    `stories.jsonl` (the same firm can sit under a www/non-www URL or another outlet's retelling); (e) a founder's LinkedIn post is logged only
    when its own activity URL loads with curl, as source_type 'social', credibility 'self-reported'; (f) Albanian/Kosovo seller-side searches stay
    paused in run 33 (second paused run, rule 65(e)), then at most 1 in run 34 on a named firm; (g) gap 67 and gap 68 are the user's calls, not
    searches; gap 69 gets 1 data search; (h) a story at relevance 4-5 is the run's target: if 8 searches pass with none, spend the rest on the
    named-business-press seams in (c), not on new open-web wording. (run 32)
67. **Serbian business news (biznis.rs sector analyses, Kurir Biznis) is the new seller seam; Forbes editions and Novi list gave nothing; English
    news carried the counterparty failures** (run 33: 24 searches; 6 stories, 2 at relevance 4 (S-213 Rijeka cleaner via Kurir Biznis, S-214 Ruma
    carpet shop via a biznis.rs sector analysis), 1 S / 1 F / 4 M; both relevance-4 finds came from result lists of Serbian queries aimed
    elsewhere; the English counterparty query gave S-215 and S-216 (both verified); Forbes Polska/Hrvatska/Srbija, Novi list (advertorials),
    Infomercado, ZF textile, Bulgarian, Montenegrin, and the Polish, Serbian and Spanish counterparty queries gave 0; the Liteks M lead was a
    filling maker with no hotel programme). Run 34: (a) at least 4 searches on biznis.rs multi-firm sector analyses (home textiles, curtains,
    cleaning, laundries, hotel supply; they quote named small owners next to CompanyWall data) and Kurir Biznis founder profiles of firms that
    serve hosts or hotels; read Kurir through the /amp/ URL with the '<p>' extractor; (b) no more Forbes Polska/Hrvatska/Srbija, Novi list,
    Infomercado or ZF searches unless a gap names a firm there (0 from 6 in run 33); (c) failures: 1 search for gap 70 (a small firm that lost a
    brand's dealership or distribution), 1 English search on a small importer or reseller that lost its supplier or channel, and 1 on Serbian or
    Croatian business news about a small seller that closed with a stated cause, then stop; (d) Albanian/Kosovo seller-side: 1 search on a named
    firm (Gjergji H. Tekstil or Florjan-V) per rule 66(f); (e) pages marked 'Native', 'Naročnik oglasnega sporočila', 'promo-sadrzaji',
    '(P)' or 'Conținut plătit' are paid content: skip them without fetching once the label shows in the URL or snippet (rule 51); (f) when one
    article quotes several small owners (biznis.rs analyses), log each owner with a stated outcome and cause only if their businesses differ,
    using the article URL once and naming the others in notes (rule 65(f)); (g) gaps 68 and 69 are answered as far as searches go; no more
    searches on foreign marketplace collapses or the Albanian draft tourism law until it passes. (run 33)
68. **Low yield in run 34 (0 new stories with relevance 4-5; 5 stories in all, 1 S / 3 F / 1 M). The biznis.rs/Kurir seam is spent for
    host-trade sellers; brand-loss failures are easy to find in English trade news, and L-055 is now high** (run 34: 16 searches; 9 biznis.rs
    and Kurir Biznis searches gave only S-219 and S-223 at relevance 3, the rest 'Firme u fokusu' profiles of unrelated trades, sector data
    and advertorials; the English and Serbian brand-loss searches gave 3 verified failures, S-220-S-222, at relevance 2-3; the Albanian
    named-firm search gave registry pages). Run 35: (a) at least 3 searches on 2025-2026 trade-fair reports (Belgrade, Podgorica, Tirana
    HORECA fairs) that quote several exhibitors selling textiles or equipment to hotels and apartments (rule 21), logging only pages with a
    date and a named person with an outcome; a fair stand write-up with no outcome is "Market evidence:" (rule 23) and goes to gaps if
    undated; (b) up to 2 searches on Bosnian and Macedonian business portals not used before (gap 71); (c) at most 2 biznis.rs/Kurir searches,
    and only on a named firm or a 2026 sector analysis of home textiles or hotel supply; skip 'Firme u fokusu' (u-fokusu) URLs unless the firm
    sells to hotels or flats (promotional, rule 23); (d) failures: no more brand-loss searches (L-055 high; gap 70 is the user's call); spend
    the 3 failure searches on a small seller to hotels or flats that closed or lost money in the Balkans or Central/Eastern Europe with a
    stated cause, worded around unpaid invoices, a lost season or stock left over ('ostala roba', 'neprodata roba', 'mallra të pashitura');
    (e) when 8 searches pass with no relevance-4 story, use the rest on gap-71 candidates, not on more wording of spent seams; (f) a
    relevance-2 large-firm case (S-221) may raise a lesson's confidence only alongside smaller-seller cases, never alone. (run 34)
69. **Thin run 35 (2 new stories with relevance 4-5, the minimum, both weak: S-224 a course-selling importer, S-225 a promotional local profile;
    4 stories in all, 1 S / 0 F / 3 M, from 23 searches). Fair reports are spent; the open web in six new languages gave nothing; a new founder
    outlet with named mistakes worked** (run 35: rule 68(a)'s three fair searches found only the Belgrade 2026 piece already logged as S-034/S-035
    and an undated Podgorica stand write-up; Bosnian (2), Macedonian, Moldovan, Turkish (3), Moroccan/Tunisian, Albanian chamber, Colombian
    business-press and Serbian unpaid-invoice and unsold-stock searches gave 0; one How We Made It In Africa query gave S-226 and S-227, and two
    Spanish open-web queries reached Gestión and Vanguardia for S-224 and S-225). Run 36: (a) up to 3 howwemadeitinafrica.com searches worded
    around a named mistake (minimum-order stock, unpaid clients, customs papers), with one aimed at North African importers, which can be
    relevance 4; Sub-Saharan stories are relevance 2-3; (b) up to 2 searches on Latin American regional and business-paper founder sections
    (Vanguardia 'Nuestro talento', Gestión 'tendencias', El Universo, Prensa Libre) for importers and home-textile sellers; skip pages labelled
    'contenido comercial' or 'informes comerciales' without fetching (paid, rule 67(e)); (c) no more fair, Bosnian, Macedonian, Moldovan or
    Turkish open-web searches unless a gap names a firm; (d) the playbook is near saturation for new seams (runs 32-35 gave 1, 2, 0 and 2 stories
    at relevance 4-5): spend at least 4 searches confirming low-confidence lessons that matter to the plan (L-037 VAT/accountant, L-054
    paperwork, L-034 deposits in Albania, L-052 permits) with stories from any small market, each search worded around that lesson's exact
    failure; (e) a story whose subject now sells courses or coaching (S-224) is logged only when the failure has a stated cause and a number,
    and it never raises a lesson's confidence on its own (rule 3); (f) when the run's new relevance-4-5 stories are all self-reported profiles
    with no numbers, say 'thin' in the changelog even if the count reaches 2. (run 35)
70. **Thin run 36 (2 new stories with relevance 4-5, S-228 and S-229; 3 stories in all, 0 S / 1 F / 2 M, from 16 searches). Founder outlets are
    spent; lesson-confirmation searches worded around a concrete event found every story** (run 36: How We Made It In Africa gave 0 from 4,
    its old-style URLs now redirect to a page-not-found and two useful /p/ pages 404 with curl; Vanguardia gave S-225 again and Gestión gave
    nothing of its own; the L-052 demolition query gave S-228 (verified Euronews report), a Serbian deposit query's result list gave S-229
    (Dnevnik.hr 2010, unpaid invoices) and a customs-permit query's result list gave S-230 (La Cámara, association claim); VAT-failure (2),
    deposit-refusal, proof-of-origin, Cyprus/Malta and the 2026 Theth/Valbonë season queries gave 0). Run 37: (a) at least 6 of about 12
    searches confirm plan lessons with stories, each worded around a concrete event that news reports (a demolition, a sealed shop, held
    containers, a buyer's bankruptcy, unpaid supplier invoices) and a place, not around advice words ('lesson', 'mistake', 'story'), which
    return guides and forums; (b) How We Made It In Africa, Vanguardia and Gestión stop unless a gap names a firm there; (c) up to 2 searches
    on the Dnevnik.hr gospodarstvo archive (2009-2013 crisis pieces name small owners with debts); (d) no more searches for VAT-registration
    or deposit-refusal stories (0 from 3 in run 36 and the indexed web holds guides, forums and rulings, not seller stories): L-037 and L-034
    go to the user's accountant (rule 20); (e) an association's or lobby's claim about members' losses is logged once per event as
    "Market evidence:", credibility 'anecdote', with other outlets' reports of the same event in notes (S-230); (f) a page that 404s with curl
    is not logged even if the search index shows its text (rule 12), and its follow-up search counts as a use; (g) when only one source family
    supports a plan lesson, a new family raises its count but not its confidence unless one of the stories is verified (L-054 stays low). (run 36)
71. **Run 37: 5 stories (0 S / 2 F / 3 M), 3 at relevance 4 (S-231, S-232, S-233), from 14 searches; not low yield, but only one is a seller (S-231) and
    3 of 5 are buyer or market evidence. Event-worded searches worked again (4 of 5 stories); news on a big channel's collapse names its small
    creditors** (run 37: the queued Dnevnik and IKMT rows gave S-231 and S-232, a Dnevnik query's result list gave S-233 on tportal, and one Greek
    query on unpaid hotel suppliers reached 2019 Thomas Cook coverage, S-234, and 2025 hotel foreclosures, S-235; Spanish customs, Croatian court
    notices, coastal demolition, Kosovo-ban, English hotel-bankruptcy, Albanian tax-closure, Durrës port, Croatian laundry and the Thomas Cook
    snowball gave 0). Run 38: (a) at least 4 of about 12 searches aim at seller-side stories (a small supplier, wholesaler or maker in the Balkans
    or a similar market that sold on credit to hotels, managers or shops), worded around an event (a buyer's bankruptcy, unpaid invoices, a
    switch to payment first), since runs 36-37 logged 5 buyer or market stories and 2 sellers; (b) up to 2 searches on recent (2023-2026)
    tour-operator, agency or platform collapses in the region that name small hotels or suppliers owed money (L-053, gap 68); a large
    federation figure goes to notes, not a story; (c) at most 1 Croatian host-exit search (S-233's tportal/RTL seam), under the buyer cap;
    (d) no more Valbonë/Theth demolition searches (four stories, one campaign: S-172, S-228, S-232 and the Tirana Times note) unless a 2026
    season report on rebuilt or legalised guesthouses appears (gap 58); (e) skip court-notice portals (e-oglasna.pravosudje.hr) and
    customs-procedure pages: they name firms with no story; (f) a service seller (travel agency, laundry) with a stated cause that matches a
    plan lesson may be logged at relevance 3 (S-234), but restaurants, cafés and bars stay out (rule 26); (g) when a run's relevance-4-5
    stories are mostly buyer or market evidence, the changelog says so and the next run's seller quota rises by 1. (run 37)
72. **Low yield in run 38 (1 new story with relevance 4-5, S-236; 1 story in all, 0 S / 0 F / 1 M, from 15 searches). Unpaid-supplier event
    searches have run dry outside one archive; tour-operator collapses name no small creditors** (run 38: the one story came from Dnevnik.hr's
    2009 'Novac' piece via a payment-first query's result list, the third Dnevnik seller in three runs (S-229, S-231, S-236); unpaid-supplier
    searches in Slovenian, Romanian, Albanian, Montenegrin, Portuguese, Croatian and English, two tour-operator collapse searches (regional,
    FTI 2024), a Greek island-supplier search, the Balkan wholesaler and Temu searches gave 0; a second Dnevnik search returned only logged
    pieces and a follow-up on S-231's owner). Run 39: (a) Dnevnik.hr is worked by harvest, not by wording: up to 2 domain searches naming a
    trade (tekstil, tiskara, pekara, veletrgovina) and the years 2009-2013, and for every Dnevnik page fetched, read its related-article
    links ('Pročitajte i ovo', '>>' lines) and fetch those with a small owner in the title before any new search; read the articleBody JSON;
    a later piece on an already-logged owner is a note on the lesson, never a new story (rule 10); (b) stop tour-operator and platform
    collapse searches (runs 37-38: 3 searches, federation and press totals only) and open-web unpaid-supplier searches in Slovenian,
    Romanian, Montenegrin, Portuguese and English (0 from 7); gaps 68 and 74 are answered as far as searches go; (c) runs 36-38 logged no
    success: spend at least 3 searches on small suppliers to apartment owners, guesthouses or hotels that grew, in Croatian regional dailies
    (Glas Istre, Zadarski list; S-121, S-129-S-131 came from there) and one Albanian seller-side success query, skipping promo URLs (rule 51);
    (d) keep at most 3 failure searches, all on the Dnevnik harvest in (a); (e) payment-terms lessons (L-029 n=11, L-053 high) need the
    user's calls (gaps 73-75), not more stories: a new unpaid-invoice story is logged only if it adds a new fact (a protection that worked,
    a cost of collecting, a buyer type), otherwise it is noted on L-029 in one line; (f) if run 39 is also low yield, its changelog proposes
    pausing the researcher's search rounds in favour of the user's primary research (gaps 12, 29, 39, 40, 44, 73-75), since five of the last
    seven runs (32, 34, 35, 36, 38) were thin or low yield. (run 38)
73. **Low yield in run 39 (0 new stories with relevance 4-5; 3 stories in all, 2 S / 0 F / 1 M, from 15 searches); search rounds should pause for the
    user's primary research** (run 39: both Dnevnik domain searches gave one relevance-2 factory (S-237), and the rule-72(a) harvest is impossible
    because old Dnevnik pages no longer carry related-article links, only today's trending links; the three rule-72(c) success searches on Croatian
    regional dailies and the Albanian success query gave 0; Istrian, Zlatibor, Montenegrin, Albanian seamstress, Albanian hotel-textile and Turkish
    peshtemal searches gave directories, listings or logged pieces; one Serbian query reached a biznis.rs maker interview (S-238) and one Romanian
    query a promotional rental page (S-239) and the ZF 'Afaceri de la zero' series). Six of the last eight runs (32, 34, 35, 36, 38, 39) were thin or
    low yield and the last two gave 1 and 0 stories at relevance 4-5: the indexed web is saturated for this plan. Rule 72(f) applies: (a) the
    changelog proposes pausing scheduled search rounds until the user has made the primary-research calls in gaps 12, 29, 39, 40, 44 and 73-75,
    whose answers would change the plan more than more stories; (b) if rounds continue anyway, run at most about 8 searches, put none on Dnevnik
    (harvest impossible, wording spent), Croatian regional dailies, Montenegrin portals, Albanian open-web success wording, Turkish peshtemal founders
    or Zlatibor/Arilje, and stop at the first 5 empty searches; (c) use those searches on the three run-40 queue rows (ZF 'Afaceri de la zero',
    biznis.rs textile makers, one English host-supply founder query) and on any lead the user brings back from calls; (d) a relevance-2 or relevance-3
    story is logged only when it adds a new fact to a plan lesson (S-237: a protection that worked; S-238: a channel; S-239: a competing model), and
    the changelog says "low yield" whenever no relevance-4-5 story appears, even if 3 stories are logged. (run 39)
