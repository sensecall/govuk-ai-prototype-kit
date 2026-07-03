# Error messages

All error messages in the prototype, so they stay consistent and follow the [GOV.UK error message pattern](https://design-system.service.gov.uk/components/error-message/).

## Rules

- Be specific: say what went wrong and how to fix it.
- No "invalid", "error occurred", blame, or technical language.
- Start with a verb where natural: "Enter…", "Select…", "Date of birth must be…".
- Error summary title is always "There is a problem".
- The message in the error summary matches the message next to the field.

## Messages

| Page | Field | Condition | Message |
| --- | --- | --- | --- |
| _/full-name_ | _full-name_ | _Empty_ | _Enter your full name_ |
| _/date-of-birth_ | _date-of-birth_ | _In the future_ | _Date of birth must be in the past_ |
