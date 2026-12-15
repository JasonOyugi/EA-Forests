# Site steward digest, 15 Dec 2026

One card added this run. Most of the 74 items were agency events, planting exercises and wildlife stories. The type check (`tsc -b --noEmit`) passes.

## Added to the hub

- **Finance & Markets**: "Verra's REDD deforestation module now covers projects that harvest trees, and counts reductions year by year". Source: [Verra, VMD0055 v1.2](https://verra.org/methodologies/vmd0055-estimation-of-emission-reductions-from-avoiding-unplanned-deforestation-v1-2/). I opened the page and checked the activation date (9 Dec 2026), the two changes and the ICVCM wording against it.
  - The card says ICVCM approval is not stated on Verra's page. I found no separate confirmation.
  - Image: Pius Talemwa, CC BY-SA 4.0, [Commons file page](https://commons.wikimedia.org/wiki/File:A_lumberjack_cutting_a_tree_log.jpg). I checked the file page: 3,872 × 2,592 px, pine plantation in Hoima, Uganda. I could not test the 1920px thumbnail URL because shell network access was refused. It follows the pattern of the existing entries, so please check it in the preview.

`updatedAt` for Finance & Markets is now "15 Dec 2026".

## Updated

None.

## Worth a look

- Kenya's dense forest cover fell by 308,341 ha (27%) between 2021 and 2025, from 1,142,176 ha to 833,835 ha, according to the KNBS Kenya Wildlife Accounts National Baseline Report, released 9 Dec 2026. Moderate cover rose 40.7%, so part of this is downgrading rather than clearance. I confirmed the figures only through [Kenyans.co.ke](https://kenyans.co.ke/news/130166-kenya-loses-308000-hectares-dense-forest-four-years-knbs-reports). I could not reach the KNBS document (knbs.or.ke gave a certificate error), so I did not make it a card.
- Verra also published an updated IFM methodology on 10 Dec ("Verra Releases Updated IFM Methodology"). I did not open it, so it is unverified. It is the most relevant follow-up to the card above.

## Suggestions outside the hub

- Articles: a short explainer on what "annualised accounting" in VMD0055 v1.2 means for plantation-based carbon projects. Source: the Verra page above.
- Articles: once the KNBS report is reachable, a piece on the Kenya forest cover figures: dense loss against stable total area (about 5.23M ha, 8.83% of land, per press coverage of the Economic Survey 2026, not checked against KNBS).
- Market Atlas and seedling catalogue: nothing verified this run.

## Site health

- **Medium**: `/models/site-species-analysis` scrolls sideways by 86px on a 390px phone. Likely an element with a fixed or minimum width, such as a table or chart, that needs `max-width: 100%` or its own scroll container. I did not touch components.
- No other problems were reported. 18 pages and 36 outbound links were checked.

## Could not verify

- "Uganda Channels Shs130bn Carbon Funding into Forest Restoration" (Nile Post, via Google News). I found no source for the Shs130bn figure. The closest match is the GCF/FAO USD 31M REDD+ payment, which the hub already covers (card `uganda-redd-results-payment-31m`) and which Nile Post reported as Shs107bn.
- "Uganda targets $10bn wood industry as forestry firms struggle to access finance" (PML Daily, also NewVision, 25–26 Nov). Only the Google News redirect was available. I did not find or open the original article, so I did not check the $10bn figure.
- "Ugandan Cabinet backs upgrading Mabira Forest to national park status" (5 Dec). I found no primary source and did not research it further. It deserves a check next run, because it would affect timber and land use around Mabira.
- Kenya's forest restoration policy launch (12 Dec, Facebook post by KNA). I could not open a primary source.

## Sources

- Failed: Google News "forest carbon in East Africa" (`gnews-ea-carbon`), HTTP 429. Carbon items may be under-represented this run.
- All other feeds returned items.
