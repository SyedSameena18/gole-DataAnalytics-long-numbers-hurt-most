# gole-DataAnalytics-long-numbers-hurt-most
## Google Colab Notebook

[Open the Gole Long Numbers Analysis Notebook](PASTE_YOUR_COLAB_NOTEBOOK_LINK)

# Where Do Long Numbers Hurt Most?
### A Document Survey for the Gole Number System

**Project by:** Syed Sameena Tasleem  
**Organization:** eSetu Solutions Pvt. Ltd.  
**Status:** Preliminary Analysis – DRAFT

## 1. Project Overview

This project investigates where long numbers appear in common Indian documents and how much page space numeric information occupies.

The objective is to identify document domains where the Gole Number System could be useful in making long numbers easier to read and process.

## 2. Domains Studied

- Electricity bills
- Railway tickets
- GST invoices
- Bank statements
- Parcel labels
- Hospital documents

## 3. Work Completed

- Collected publicly available document samples, templates and examples.
- Used Python, Tesseract OCR and image processing to identify numeric text.
- Extracted numeric bounding boxes from document pages.
- Calculated the percentage of page area occupied by numeric content.
- Audited number sequences containing more than 10 digits.
- Compared preliminary results across document domains.
- Prepared a domain ranking chart and recommendations.

## 4. Measurement Method

**Numeric Area (%) = (Total area of numeric text bounding boxes / Total page area) × 100**

Long numbers are defined as numeric sequences containing more than 10 digits.

OCR results were reviewed and audited. Measurements and number counts are preliminary and subject to further visual verification.

## 5. Preliminary Findings

The initial analysis suggests that:

1. Banking documents deserve further investigation.
2. Electricity bills are a promising domain for additional testing.
3. GST invoices are another potential testing domain.

These are preliminary findings, not universal conclusions. The sample set contains repeated pages from some source documents and does not yet meet the target of 30 distinct qualifying public samples.

See the `docs/` folder for the ranking chart, CSV and recommendation report.

## 6. Dataset Sources

Publicly accessible sample documents and templates were collected from:

| Domain | Source |
|---|---|
| Electricity | [DPSRU sample electricity bill](https://dpsru.edu.in/wp-content/uploads/2022/12/7.1.2_2.pdf) |
| Electricity | [DERC Bulletin 12](https://derc.gov.in/consumerscorner/public-awareness-bulletin-12-sample-electricity-bill-group-housing-society) |
| Electricity | [DERC Bulletin 11](https://www.derc.gov.in/consumerscorner/public-awareness-bulletin-11-sample-electricity-bill-group-housing-society-voltage) |
| Electricity | [Adani sample bill](https://www.deutsche.bank.in/dam/india/pdf/adani-electricity.pdf) |
| Electricity | [BSES sample bill](https://www.deutsche.bank.in/dam/india/pdf/bses-rajdhani.pdf) |
| GST Invoice | [Kyndryl invoice samples](https://www.kyndryl.com/content/dam/kyndrylprogram/corporate/invoice-samples/india-qr-coded-invoice-layout-samples.pdf) |
| GST Invoice | [Basic GST invoice template](https://wealthview.co.in/wp-content/uploads/2026/08/Basic_GST_Invoice_Format.pdf) |
| Railway | [NCERT railway ticket worksheet](https://www.ncert.nic.in/cncl/resources/worksheets/english_cncl/numeracy/worksheet_99.pdf) |
| Railway | [NCERT learning material](https://www.ncert.nic.in/cncl/resources/concise_primer/from_states/arunachal_pradesh/ullas_english.pdf) |
| Railway | [Kendriya Vidyalaya learning material](https://cdnbbsr.s3waas.gov.in/s3kv03f69717dc2e4bfded60bab3aab2d9/uploads/2024/05/2024053191.pdf) |
| Railway | [Teachers' handbook](https://pietsanskritinfl.com/wp-content/uploads/2022/01/Teachers_handbook-Reading.pdf) |
| Parcel | [India Post bag barcode SOP](https://utilities.cept.gov.in/csi/CSI-SOP/Bag_Barcode_Generation_SOP_16092022.pdf) |
| Hospital | [Hospital patient registration sample](https://ehospital.tripura.gov.in/ehospitalsso/resources/pdf/Patient%20Registration%20UM.pdf) |

**Data note:** Some sources contain instructional pages or embedded examples rather than standalone documents. A synthetic bank statement was also explored, but its original source URL remains unverified and is not treated as a verified public source.

## 7. Repository Structure

- `data/` – sample inventory
