# Verification: Razorpay Payments' regulatory net-worth assessment

Status: **DRAFT — HOOK AND STORY NOT APPROVED**
Checked: 4 December 2026. Paired [English story](2026-12-04-razorpay-regulatory-capital-story-v1.md).

## Primary filing retrieved and read

[Razorpay Software Limited, UDRHP-I dated 2 December 2026, SEBI-hosted PDF](https://www.sebi.gov.in/sebi_data/attachdocs/dec-2026/1796278878898.PDF). The [SEBI filing entry](https://www.sebi.gov.in/filings/public-issues/dec-2026/razorpay-software-limited-udrhp-i_83084.html) was located in fresh search, showing 3 December, but browser fetches failed. The full PDF URL was obtained from the actual document link on [Rupeezy's issuer page](https://rupeezy.in/ipo/razorpay-software-ipo), not guessed. A direct urllib download succeeded: 16,193,680 bytes, valid PDF header. Extracted with pdftotext outside the repository; the file contains 707 PDF pages, plus a trailing empty text split.

Local verification copy: `/var/folders/jg/67z1z1vx5cdgkzf1v86vtgnc0000gn/T/doordhan-razorpay-verify-32kq2ebc/razorpay-udrhp.pdf` and adjacent `.txt`. No large filing was committed. The browser tool could not parse this URL; do not mistake that parser failure for failure to retrieve/read the document. Razorpay's investor-relations page also identifies the UDRHP-I, but its download button did not expose a usable PDF link in the static text examined.

Risk factor 2, printed pp. 34–37 (PDF pp. 39–42), addresses regulation/inspection. Printed p. 35 identifies the inspected subsidiary and dates: Razorpay Payments, 18–27 May 2026, operations from September 2025 to March 2026. Printed p. 37 records the year-end net-worth certificate, RBI assessment, company response and pending status. These are issuer disclosures of regulatory observations, not a separately retrieved RBI inspection letter.

## Actual figures and responses

- Certified net worth for year ended 31 March 2026: ₹7,365.30 million = **₹736.53 crore**.
- RBI assessment reported in filing: ₹1,900.60 million = **₹190.06 crore**.
- Minimum cited there: ₹250.00 million = **₹25 crore**.
- Difference: **₹546.47 crore**. Hook rounds the assessments to ₹737 crore and ₹190 crore, without labelling the gap missing money.
- The filing attributes the assessment variation to CCPS and deferred tax assets; it records an RBI finding that the calculation violated its framework. Razorpay Payments disputes the CCPS treatment, accepts a ₹16 million (**₹1.6 crore**) DTA adjustment and says it awaits an RBI response. The 'possible impact on issuer: nil' column is the issuer's position, not a conclusive regulatory adjudication.

Conversions and subtraction checked with Python Decimal. The lower assessed amount exceeds the specific minimum; this does not resolve the contested calculation, other inspection findings or all continuing obligations. Do not imply the issuer has been cleared, falls below the minimum, is insolvent, or has a currently missing cash amount of ₹546.47 crore.

## Current primary regulatory context

[RBI Master Direction on Regulation of Payment Aggregators, updated 11 November 2026](https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=12896), section 6, opened/read today: the application minimum is ₹15 crore, rising to ₹25 crore by the prescribed third-year deadline and maintained on an ongoing basis. Eligible compulsorily convertible preference shares can count, subject to conversion and non-withdrawal conditions; included deferred tax assets are deducted. These rules support a dispute about eligibility/calculation, not a statement that preference-share funding is categorically excluded. No determination of the inspected instruments' specific contractual compliance is made here, nor is the November-updated rule retrospectively adjudicated against May facts.

## Editorial exclusions

The desk's net-worth-as-IPO-valuation framing is not adopted. Razorpay Software's proposed share price/valuation is different from the payments subsidiary's regulatory net worth. The separate disclosed cyber incidents in October/November are not used to explain a May inspection; no stolen-cash graphic or causal connection between the two is supported. Recovery, responsibility and customer exposure for those incidents would need their own actual-version review if added later.

[MediaNama's research lead](https://www.medianama.com/2026/12/223-razorpay-files-updated-drhp-sebi/) failed to open; derivative articles sharing its figures do not substitute for primary verification. The primary filing above now supports the chosen argument. The Morning Context's paywalled story text was not read or reproduced; this proposal makes no claim based on its undisclosed analysis. No public-offer date, price band, GMP, subscription forecast or trade recommendation is included.

## Review status

Current research/tracker, collaboration checkpoint, writing guidance and approved Jio–Starlink reference were consulted. The safe fast-forward pull did not overlap local human work; research files remained read-only. Consequential claims in the English proposal were checked against the actual filing and RBI section above. No independent editorial review of a final Roman Hinglish manuscript, paid preview, human voice review or measured runtime exists. Explicit hook/story approval remains the next human checkpoint; no production or public publishing occurred.
