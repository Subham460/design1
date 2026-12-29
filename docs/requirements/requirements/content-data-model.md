# Content and data model

Use this as the field dictionary and copy contract. Visual presentation may change; the data and labels below must survive.

## 1. Licence / identity block (R2)

| Field | Required | Demo value | Notes |
|-------|----------|------------|-------|
| Pharmacy name (as on licence) | Yes | Awadh Hospital Pharmacy | Use the licence wording, not a marketing name. |
| Licence holder | Yes | Smt. Meera Srivastava | Name of the licence holder. |
| Licensed premises | Yes | Shop No. G-04, Ground Floor, Awadh Multispeciality Hospital, Sector 14, Gomti Nagar, Lucknow, Uttar Pradesh 226010 | Full address including unit, building, area, city, state, PIN. |
| Licence number(s) | Yes | Form 20 `LKO/20/2026/01847` · Form 21 `LKO/21/2026/01848` · Form 20F `LKO/20F/2026/01849` | One row per applicable licence, labelled with its form. Never truncate the number. |
| Local area / city (short) | Optional | Gomti Nagar, Lucknow 226010 | Used in footer and poster; not a replacement for the full address. |

## 2. Pharmacists (R3)

| Field | Required | Demo value | Notes |
|-------|----------|------------|-------|
| Full name | Yes | Dr. Ananya Tripathi; Rohan Srivastava | Every appointed pharmacist, not only the in-charge. |
| Role | Recommended | Pharmacist-in-charge; Hospital Pharmacist | Keep wording simple. |
| State Pharmacy Council registration number | Yes | `UP/SPC/2014/04821`; `UP/SPC/2018/11276` | Full number, shown as a separate field. |
| Photograph | Yes | `assets/img/pharmacist-ananya.webp`, `assets/img/pharmacist-rohan.webp` | Alt text = name + role. Use a licensed stock image only in demo mode. |
| Recorded consent date | Yes (internal/public note) | 14 Aug 2026; 02 Sep 2026 | Publish photo/details only with recorded consent. |

## 3. Weekly stock (R4)

| Field | Required | Notes |
|-------|----------|-------|
| Last updated | Yes | ISO date in data (`2026-12-28`) + human label (`Monday, 28 December 2026`) + short label (`28 Dec 2026`). |
| Next refresh | Yes | `2027-01-04` / `Monday, 4 January 2027` / `04 Jan 2027`. Weekly cadence stated. |
| Item name | Yes | Medicine name with strength, e.g. `Paracetamol 650 mg`. |
| Form / pack | Yes | e.g. `Tablet · strip of 15`. |
| Category | Optional | e.g. Pain & fever; hidden on small screens to save width. |
| Status | Yes | Exactly one of `in` → **In stock**, `low` → **Low stock**, `out` → **Out of stock**. Text must appear; colour is additional. |
| Indicative notice | Yes | **"indicative — please call to confirm"** plus the corrections/confirmation phone number. Must be near the stock table, not only in the footer. |

**Demo data:** 28 items — 20 in stock, 6 low stock, 2 out of stock.

## 4. Hospital price list (R6)

### Required columns (exact labels)

| Column | Full required label |
|--------|---------------------|
| 1 | Manufacturer name |
| 2 | Brand name |
| 3 | Generic drug name |
| 4 | **PTR:** Price to Retail (Hospital) |
| 5 | **PTC:** Price to Consumer |

If a layout abbreviates the headers to PTR/PTC on small screens, the full names must still be shown with the definitions and with each card value.

### Row fields

| Field | Type | Notes |
|-------|------|-------|
| Manufacturer name | string | e.g. `Arogya Labs Pvt. Ltd.` |
| Brand name | string | e.g. `Arogya-P 650` |
| Generic drug name | string | e.g. `Paracetamol 650 mg tablet` |
| PTR | number (INR) | Rate the hospital pharmacy purchases at (from manufacturer/marketer). |
| PTC | number (INR) | Price fixed by the hospital pharmacy for sale to the patient. |

### Definitions (must appear on the page, in substance)

- **PTR — Price to Retail (Hospital):** the rate at which the hospital pharmacy purchases medicines from the manufacturer/marketer.
- **PTC — Price to Consumer:** the price fixed by the hospital pharmacy for sale to the patient.

### Dates and money

- Effective date: human label such as `Monday, 28 December 2026` + ISO `2026-12-28` in data. Demo effective date is **Monday, 28 December 2026** (keep data and markup in sync).
- Currency: Indian Rupees, 2 decimal places, Indian digit grouping (`₹1,23,456.00`), per pack. `Intl.NumberFormat('en-IN', { style: 'currency', currency: 'INR', minimumFractionDigits: 2, maximumFractionDigits: 2 })` is the reference.
- Demo data: 20 fictional medicines with fictional manufacturers. State clearly that prices are sample data and not an offer.

## 5. Counter poster (R7)

Required on the printed A4 portrait poster:

- Pharmacy name + short location line.
- Headline explaining what the public record contains.
- **Large, typeable URL** of the live public record. In the reference demo the URL is wrapped across 3 lines but kept complete:
  `https://subham460.github.io` / `/up-pharmacy-design0` / `/pharmacy/`
- **QR code** resolving to the same URL, with a "Scan with your phone camera" caption.
- What visitors can check: licence holder/premises/Forms 20, 21, 20F; pharmacists and registrations; weekly stock; hospital price list columns.
- **Corrections / stock confirmation phone** with hours.
- Full licensed premises address and all licence numbers.
- Demo legal line (until real data is used): fictional demonstration pharmacy, sample data.
- Effective date/version marker is optional but useful when the URL or data changes.

Production format: **A4 portrait, 210 × 297 mm**, one page, print at 100%. Deliver both a print view and a prebuilt PDF. The print view's screen toolbar must not print.

## 6. Corrections block (R8)

| Field | Demo value |
|-------|------------|
| Phone display | `+91 90000 00000` |
| Phone link | `tel:+919000000000` |
| Hours | Monday–Saturday · 9:00 am – 6:00 pm |
| Escalation text | Call to report a wrong licence number, pharmacist detail, stock status or price; call to confirm stock before travelling. |
| Demo disclaimer near block | The number is a placeholder; replace with the pharmacy's own corrections line before going live. |

## 7. Order reference page (optional but part of v1)

If the redesign keeps an order page:

- Reproduce the [order transcript](../order/up-fda-order-01-10-2026.md) without changing its wording; formatting may be adapted.
- Include a visible note: convenience transcript, not a facsimile, signed original prevails, no government affiliation.
- Include a print button/CSS that prints a clean A4 reading copy.
- Map each direction to where it lives on the public record.
- Anchor targets used by navigation/footer must exist (e.g. `#dpco-25`).

## 8. Hindi / bilingual content (R10)

The public record must be fully available in Hindi (Devanagari) alongside English. Keep every required label in both languages; the Hindi version is not a partial summary.

### Required Hindi coverage

- Licence/identity labels and headings; pharmacist section labels and roles.
- Stock headings, dates/refresh wording, status labels and the indicative-call notice.
- Price-list headings, the five column labels and the PTR/PTC definitions.
- Corrections block, poster scan/URL/instructions, demo/sample-data disclaimers, navigation and footer.
- Order page (if kept): surrounding labels/notes in Hindi; the order wording itself stays verbatim in English and is clearly not an official Hindi translation.

### Suggested Hindi labels (have a fluent Hindi reviewer approve final copy)

| English | Hindi (suggested) |
|---------|-------------------|
| Public record | सार्वजनिक रिकॉर्ड |
| No login required | लॉगिन की आवश्यकता नहीं |
| Licence | लाइसेंस |
| Licence holder | लाइसेंस धारक |
| Name as on licence | लाइसेंस पर अंकित नाम |
| Licensed premises | लाइसेंस प्राप्त परिसर |
| Licence numbers | लाइसेंस नंबर |
| Pharmacists | फार्मासिस्ट |
| Pharmacist-in-charge | प्रभारी फार्मासिस्ट |
| Hospital Pharmacist | अस्पताल फार्मासिस्ट |
| Registration number | पंजीकरण संख्या |
| Weekly stock | साप्ताहिक स्टॉक |
| Last updated | अंतिम बार अपडेट |
| Next refresh | अगला अपडेट |
| In stock | स्टॉक में उपलब्ध |
| Low stock | सीमित स्टॉक |
| Out of stock | स्टॉक में नहीं |
| indicative — please call to confirm | यह जानकारी सांकेतिक है — पुष्टि के लिए कृपया फोन करें |
| Hospital price list | अस्पताल मूल्य सूची |
| Manufacturer name | निर्माता का नाम |
| Brand name | ब्रांड का नाम |
| Generic drug name | जेनेरिक दवा का नाम |
| PTR: Price to Retail (Hospital) | PTR: खुदरा विक्रेता मूल्य (अस्पताल) |
| PTC: Price to Consumer | PTC: उपभोक्ता मूल्य |
| Effective date | प्रभावी तिथि |
| Corrections | सुधार |
| Call corrections | सुधार के लिए कॉल करें |
| Counter poster | काउंटर पोस्टर |
| Scan with your phone camera | फोन के कैमरे से स्कैन करें |
| Demonstration record / sample data | प्रदर्शन रिकॉर्ड / नमूना डेटा |

**Suggested definitions**

- **PTR (Price to Retail — Hospital):** वह दर जिस पर अस्पताल फार्मेसी निर्माता/विपणक से दवाइयाँ खरीदती है।
- **PTC (Price to Consumer):** वह मूल्य जो अस्पताल फार्मेसी रोगी को बिक्री के लिए तय करती है।

Keep **PTR** and **PTC** acronyms alongside the Hindi label (and the English term if clarity needs it). The exact legal column names must remain intact on the English version.

### Do not translate

- Pharmacy name/address, licence holder name, licence numbers, pharmacist names and registration numbers.
- Manufacturer, brand and generic drug names as printed on packs; URLs, emails and phone numbers.
- The official order wording where quoted as the transcript (English verbatim).

### Technical copy rules

- One translation source per string (dictionary/JSON, static localized pages, or template data) — avoid duplicating Hindi/English strings in many places.
- Shareable language URLs: e.g. `/hi/...` paths or `?lang=hi`, with the equivalent page/section and `hreflang` alternates if using separate URLs. Preserve the current page and anchor when switching.
- `lang="hi"` on Hindi page/container; `lang="en-IN"` on English; do not leave Devanagari content marked as English.
- Use a self-hosted Devanagari font (OFL). Verify matras/conjuncts, ₹ and digits at 320–1440px and in poster/PDF output.
- Hindi dates: either Hindi month names or unambiguous numeric dates, consistently. Prices: INR, 2 decimals, same digit system throughout a table.
- Poster: bilingual or a Hindi variant; QR, URL, licence numbers, phone identical across variants.

---

## 9. Sample-copy phrases that must not be dropped

- "Public record" / "Public pharmacy record"
- "No login required" / login-free
- "indicative — please call to confirm"
- "Last updated" / "Next refresh" (or exact equivalent with dates)
- "Manufacturer name", "Brand name", "Generic drug name", "PTR: Price to Retail (Hospital)", "PTC: Price to Consumer"
- "Demonstration record" / "sample data" / "fictional" (while in demo mode)
- "Verify against the signed original" (on the order page)
