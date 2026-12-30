# RowHarbor security questionnaire kit

[Try the sample in RowHarbor](https://rowharbor.ronnyshen.chatgpt.site/?ref=github#sample)

A customer asks whether you keep audit logs for **365 days**. A previous answer says yes, but it covers only **90 days**. Would your review catch the difference?

Use this sample to practice answering a vendor security questionnaire in Excel or to test a matching tool. It includes 12 customer questions and 35 reusable answer examples. All answers, owners and review dates are fictional. Replace the examples with your own verified information before preparing a customer response.

## Start with your own data

Download the [blank Excel questionnaire](./blank/questionnaire-blank.xlsx) and [blank answer library](./blank/library-blank.xlsx). Both already have column headers. Start on row 2 and follow the [pre-submission checklist](./review-checklist.md) to assign owners and verify scope.

## Practice files

| File | Excel | CSV |
| --- | --- | --- |
| Customer questionnaire with an empty Answer column | [questionnaire.xlsx](./samples/questionnaire.xlsx) | [questionnaire.csv](./samples/questionnaire.csv) |
| Sample answer library with an owner and review date for each entry | [library.xlsx](./samples/library.xlsx) | [library.csv](./samples/library.csv) |

The Excel and CSV files contain the same records in the same order. Choose one format and download both files.

## Run a review

1. Open [RowHarbor](https://rowharbor.ronnyshen.chatgpt.site/?ref=github) and select the questionnaire and the answer library. RowHarbor compares the questions in your browser.
2. In the questionnaire, use column B for questions and column C for answers. In the library, use columns A and B.
3. Review the proposed answers against the original questions. Check the scope, time period and product plan before accepting a suggestion.
4. Export a copy and check the Answer column. Keep Q11 and Q12 blank until someone supplies evidence.

## What to check

| Questions | What the library contains | Review decision |
| --- | --- | --- |
| Q01–Q06 | Six identical questions about administrator MFA, access reviews, encryption, TLS, backup retention and code changes | Verify that each answer still applies. |
| Q07–Q10 | Four questions with different wording | Compare the terms. For instance, Q07 asks about SAML single sign-on and the example answer limits it to the Enterprise plan. |
| Q11 | A 90-day audit log policy | A 90-day policy does not satisfy a 365-day requirement. Ask the security team whether another retention option exists. |
| Q12 | No entry about laboratory certification of hardware tokens | Request the certificate from the hardware owner or verify that the question is out of scope. |

## Working without a network connection

The free web tool processes files in your browser. For a self-hosted copy, [view the offline licenses](https://rowharbor.ronnyshen.chatgpt.site/?ref=github#plans). The offline packages are optional. You can use these spreadsheets on their own.

## Reuse the templates

Keep one question per row and leave the first row for headers. Give each answer an owner who can confirm the underlying evidence and record the date of that review. Keep customer workbooks and private answers out of public repositories and issue reports.

The four sample spreadsheets, two blank spreadsheets and their fictional records are dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). You can adapt and redistribute them. The CC0 dedication covers only the sample files and their contents. RowHarbor application code and branding are excluded.
