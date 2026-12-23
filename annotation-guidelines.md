# PII Annotation Guidelines

## Task
Identify personal and selected sensitive information in each synthetic text record, label each span using the project's approved label set, redact the identified information, and add a brief annotator note.

## Labels used
- `PERSON_NAME`
- `EMAIL_ADDRESS`
- `PHONE_NUMBER`
- `POSTAL_ADDRESS`
- `DATE_OF_BIRTH`
- `DATE`
- `LOCATION`
- `CUSTOMER_IDENTIFIER`
- `EMPLOYEE_IDENTIFIER`
- `PATIENT_IDENTIFIER`
- `GOVERNMENT_ID_LIKE`
- `BANK_ACCOUNT_NUMBER`
- `HEALTH_INFORMATION`
- `USERNAME`
- `ORGANIZATION`

## Annotation rules
1. Select the complete relevant entity span, without including unrelated surrounding words.
2. Apply the most appropriate label from the approved list.
3. Separate multiple spans and their labels with semicolons, keeping their order aligned.
4. Replace each identified span in the redacted text with the corresponding placeholder.
5. Preserve the rest of the sentence so the redacted text remains readable.
6. If no PII is present, enter `NONE` for both spans and types and leave the original text unchanged in the redacted-text field.
7. Use only synthetic examples in this portfolio project.

## QA checks
- Every reference entity should be identified.
- Each entity should have the correct label.
- Span boundaries should match the reference convention.
- Redaction should cover every identified entity.
- Redacted sentences should remain readable.
- Annotator notes should describe the decision clearly.
