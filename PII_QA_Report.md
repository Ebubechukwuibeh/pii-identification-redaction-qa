# PII Annotation and Redaction — QA Report

## Project overview
This project contains 20 synthetic text records annotated for personally identifiable information (PII) and selected sensitive information. The task includes identifying entity spans, assigning labels, redacting the identified spans, and documenting annotation decisions.

## QA method
The final annotations were compared against the supplied reference answer key using exact entity-span and label matching. Harmless whitespace around semicolon-separated entries was trimmed during comparison. Entity punctuation was matched to the supplied reference key.

## Entity-level results

| Metric | Result |
|---|---:|
| Reference entities | 35 |
| Annotated entities | 35 |
| Exact span-and-label matches | 35 |
| Precision | 100.0% |
| Recall | 100.0% |
| F1 score | 100.0% |

**Final reference agreement: 35/35 entity-and-label pairs (100.0%).**

## Corrections made during final QA
- Aligned the date-of-birth redaction placeholder with the reference key (`[DATE]`).
- Standardised the bank account, government-ID, and patient-ID redaction placeholders to `[BANK_ACCOUNT]`, `[GOV_ID]`, and `[PATIENT_ID]`.
- Corrected the PII_009 organization span to match the reference key's punctuation boundary.
- Corrected PII_018 from `LOCATION` to `POSTAL_ADDRESS`, following the supplied reference key, and updated its redaction placeholder to `[ADDRESS]`.
- Preserved the possessive form in PII_011 redaction (`[PERSON]'s records`).
- Corrected the PII_020 annotator note.

## Scope and limitations
- The dataset is synthetic and is intended for portfolio demonstration and practice.
- The reported precision, recall, and F1 measure agreement with this project's supplied reference key; they are not a certification, legal-compliance finding, or independent assessment of real-world production accuracy.
- Redaction placeholder consistency and sentence readability were reviewed as a separate quality check from entity-level matching.
- The reference key is a project-specific answer key and may encode conventions (including punctuation boundaries and label choices) that differ from other annotation projects.

## Files
- `../PII_Annotated_Final.csv` — final annotated dataset.
- `PII_QA_Entity_Comparison.csv` — entity-by-entity comparison.
- `PII_Reference_Answer_Key.csv` — supplied synthetic reference key.
