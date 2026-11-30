# Verification: gold tariff value versus a retail discount

Status: **DRAFT — HOOK AND STORY NOT APPROVED**
Checked: 30 November 2026. Paired [English story](2026-11-30-gold-tariff-value-story-v1.md).

## Primary documents checked

1. [CBIC Notification 94/2026-Customs (N.T.), 19 November — Chennai Customs PDF](https://chennaicustoms.gov.in/wp-content/uploads/2026/11/English-versions-of-Notification-94-2026-CUS-NT-dt-19.11.2026.pdf): Table 2 fixes the relevant gold entries at US$1,245 per 10 grams; effective 20 November. This establishes the prior benchmark, not the retail price.
2. [CBIC Notification 96/2026, 23 November — Gazette text mirror](https://egazette.servantsofknowledge.in/details/in.gazette.central.e.2026-11-23.278152/): read the notification's English/Hindi tables and effective-date clause, not only commentary. It substitutes tariff-value tables under Customs Act section 14(2), with gold at US$1,149 per 10 grams from 24 November. It is a valuation instrument, not a change to a percentage duty rate. The mirror links the [official Gazette PDF](https://egazette.gov.in/WriteReadData/2026/278152.pdf), but repeated direct PDF fetches timed out. Do not claim the court/government-hosted original was retrieved for this instrument. A 'no change' marker on one English entry conflicts with its changed printed value and the prior table; the corresponding Hindi entry and the other gold entry show 1,149. No operational customs advice is offered on that drafting issue.
3. [CBIC Notification 97/2026, 26 November — official Gazette](https://egazette.gov.in/WriteReadData/2026/278190.pdf): effective 27 November; gold remains US$1,149 per 10 grams and is labelled unchanged. This independently confirms the subsequent level. The desk's older silver figure is no longer current in this later table, so no silver claim is made here. Do not describe the gold cut as announced on 30 November.
4. [Directorate General of Valuation, Brief on Valuation](https://dov.gov.in/brief-valuation): its section 14(2) explanation says ad-valorem duties use a notified tariff value where one is fixed, having regard to value trends. This supports the distinction between the benchmark and the duty rate. Other parts of this undated page cite old rules/product lists; they are not used as a complete current customs manual. The specific 2026 instruments above establish the relevant gold values.

## Arithmetic and illustration

Checked with Python Decimal:

- Actual benchmark change: `(1245 - 1149) / 1245 × 100 = 7.7108433735%`, rounded in the hook to 7.7%.
- Illustrative purchase amount only: `100000 × 0.077 = 7700`. This expresses the mistaken whole-bill expectation, not an actual saving.
- Separate assumed import-duty bill: `6000 × 0.077 = 462`; using the full benchmark ratio gives approximately ₹462.65. The story rounds to **about ₹460**. This example holds the ad-valorem duty rate and customs conversion rate fixed, and isolates that duty component. It does not infer any current statutory rate or say the ₹6,000 tax belongs to the illustrative ₹1 lakh purchase.

No actual importer tax computation, jewellery quote, exchange rate, GST, cess interaction, making charge or retail pass-through was calculated. The dollar benchmark cut alone cannot establish the percentage change in the full rupee retail bill. A lower base can lower the duty amount at a fixed rate; do not confuse unchanged rate with unchanged tax paid. Do not repeat the desk's stronger 'it follows price, it doesn't move it' wording: tax changes can affect costs, even though this one is not a mandated retail discount.

## Discovery and exclusions

[CorpLaw Updates](https://www.corplawupdates.in/updates/cbic-notification-96-2026-gold-tariff-value-cut) was the desk's discovery source and was opened, but the core benchmark comparison is checked against primary notification content above. Its copy predates the later 97/2026 revision and is not treated as a current all-metals table. The CA creator's reel is context supplied by the desk, not a video independently watched here; no claim that the creator lied or promised a specific jewellery discount. No creator footage/text is copied.

Live gold price sites, rebound figures and price forecasts are omitted. No inference that a shop must provide an exact discount or is cheating if prices do not match the tariff revision. This is a denominator explanation, not a trade call or customs filing recommendation.

## Review status

Research files remained read-only; incoming updates were fast-forwarded after checking that they did not overlap local human work. The actual English argument and worked example were checked against the sources and arithmetic above. No independent editorial review of a final Roman Hinglish manuscript or human voice review has occurred. Story approval remains the next human checkpoint. The weekly concern about unapproved drafts does not grant approval or permission to contact another person/chat. No spending, production or public publishing occurred.
