# PII Identification, Classification & Redaction QA

## Project summary
A small, end-to-end text annotation project using 20 synthetic records. The work demonstrates identification and classification of personal and sensitive information, redaction, and quality assurance against a reference answer key.

## Skills demonstrated
- PII identification and entity-span selection
- Classification of names, email addresses, phone numbers, addresses, dates, identifiers, usernames, locations, organizations, and health information
- Consistent redaction while retaining sentence readability
- Annotation review and reference-key comparison
- Error checking for missed entities, incorrect labels, and span-boundary differences
- QA documentation and basic precision, recall, and F1 calculation

## Dataset and privacy
All examples are synthetic. The email addresses use the reserved `.test` domain and the identifiers are fictional. No real customer, employee, or patient records are included.

## Workflow
1. Reviewed the annotation guidelines and label set.
2. Annotated 20 synthetic text records with entity spans and PII labels.
3. Replaced identified sensitive spans with redaction placeholders.
4. Reviewed the annotations for consistency and sentence readability.
5. Compared entity spans and labels against the supplied reference answer key.
6. Corrected discrepancies and documented the final QA results.

## QA result
The final dataset achieved **100.0% entity-level agreement** with the supplied reference answer key (35 of 35 reference entity-and-label pairs matched). See [`qa/PII_QA_Report.md`](qa/PII_QA_Report.md) for the methodology, metrics, and limitations.

## Repository contents
- `PII_Annotated_Final.csv` — final annotated dataset.
- `annotation-guidelines.md` — task instructions and label guidance.
- `qa/PII_QA_Report.md` — QA methodology and results.
- `qa/PII_QA_Entity_Comparison.csv` — row-level comparison against the reference.
- `qa/PII_Reference_Answer_Key.csv` — synthetic reference key used for this exercise.

## Important note
This is an independent portfolio exercise using synthetic data. The QA score represents agreement with the supplied answer key for this dataset only; it should not be presented as a formal certification or proof of production-level accuracy.
