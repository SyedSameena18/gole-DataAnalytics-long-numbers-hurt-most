# Where Do Long Numbers Hurt Most? A Document Survey

**Prepared for:** eSetu Solutions Pvt. Ltd.
**Status:** Preliminary findings — DRAFT

## Objective
To identify Indian document domains where numeric information occupies
significant page space and where long numeric identifiers may create
reading and usability challenges.

## Findings

The current analysis covers 19 page-level measurement records across
six domains. The average numeric-only area was highest in bank statements
(3.5913%), followed by electricity documents (1.6659%), parcel labels
(1.1289%), railway documents (0.8464%), GST invoices (0.6165%), and
hospital material (0.0058%).

The audit identified 37 long-number occurrences: 30 in the bank-statement
sample, six in electricity bills, and one in a GST invoice. A long number
is defined here as a numeric sequence containing more than 10 digits.

## Recommended domains to test first

1. **Banking — highest initial priority.** The synthetic statement
   contained 30 long-number occurrences and had the highest numeric area.
   However, this result comes from one synthetic statement and its public
   source URL has not been verified. More independent samples are essential.

2. **Electricity — strongest next validation priority.** Six long-number
   occurrences were manually audited across three reviewed bill pages.
   The current area measurements cover ten pages from one source PDF.
   Test bills from additional electricity providers.

3. **GST invoicing — useful third test domain.** One 14-digit bank-account
   number was identified in a sample invoice. Test invoices from different
   industries and layouts before drawing broader conclusions.

## Method

PDF pages were rendered at 200 DPI. OCR bounding boxes containing
numeric-only tokens were used to estimate numeric area:

Numeric area (%) = numeric bounding-box area / page area × 100.

Long-number candidates were identified by digit length and reviewed
against available OCR text. Dates, amounts and separated number groups
require consistent treatment. The railway handbook ticket was measured
as a separate crop (2.8255%) and is not mixed into the whole-page ranking.

## Limitations

- The assignment target of 30 distinct qualifying public samples has not
  yet been met. The inventory contains 22 records, but not all are
  independent, complete or qualifying documents.
- Ten electricity measurements come from one PDF, not ten independent
  providers or necessarily ten independent customers.
- The bank statement is synthetic, has one sample record, and its source
  URL is unverified. Its 30 long-number occurrences must not be treated
  as evidence from 30 independent documents.
- The hospital measurement is from an instruction page, not an isolated
  OPD slip. The parcel measurement is from a page containing an SOP sample.
- OCR can miss or misread digits. Zero OCR candidates does not prove
  that a document contains no long numbers.
- Numeric area includes numeric-only OCR tokens, not exclusively
  identifiers longer than 10 digits.

## Conclusion

Banking, electricity and GST invoicing are the recommended domains for
the next round of testing. Banking has the strongest preliminary signal,
while electricity offers a more useful starting point for independent
source validation. These findings are exploratory and should not be
generalised until the sample reaches at least 30 distinct qualifying
documents.

## AI assistance and reproducibility

AI assistance was used to help structure the workflow, draft and debug
Python code, interpret OCR output, and prepare the analysis narrative.
Source documents, measurements and number classifications should be
independently checked. The analysis uses public or synthetic examples;
no real personal documents are intended for publication.