# Before you send a security questionnaire

Use this checklist when a SaaS buyer asks for a completed spreadsheet. Sales engineering owns the handoff. The team responsible for each control verifies the facts.

**Practice first.** [Run the RowHarbor demo](https://rowharbor.ronnyshen.chatgpt.site/?ref=github#sample) or [download the fictional examples](./samples/). Check question 11 before approving anything.

## 1. Set up the review

- [ ] The **sales engineer** confirms the buyer, product, plan, hosting region, due date and recipient, then saves an untouched copy of the buyer’s workbook.
- [ ] The **sales engineer** uses the buyer’s format or the [blank questionnaire](./blank/questionnaire-blank.xlsx). In the template, start on row 2. Enter one question per row in B and leave C blank for the response. Keep the buyer’s ID in A and the category in D.
- [ ] The **security lead** prepares a separate [answer library](./blank/library-blank.xlsx) for each client. Enter verified questions and answers in A and B, the responsible team in C and the review date in D.

## 2. Check the evidence

- [ ] The **sales engineer** selects both files in [RowHarbor](https://rowharbor.ronnyshen.chatgpt.site/?ref=github), confirms the sheet, header row and columns, then selects **Find matches**.
- [ ] Each **control owner** checks current evidence, including numbers, units, exceptions and whether a feature is optional or required. Record the evidence location privately.
- [ ] The **security lead** assigns unresolved rows to an owner with a due date and routes new commitments to privacy or legal reviewers.

### A 90-day answer to a 365-day question

The buyer asks if you retain audit logs for **at least 365 days**. The library says “Yes” to a **90-day** question. Leave the row open while security operations checks the customer’s actual configuration. If the confirmed limit is 90 days, an accurate reply is “No. This plan retains audit logs for 90 days.” Only mention a longer retention option if the owner verifies it for this buyer.

## 3. Release the file

- [ ] The **security lead** approves verified answers and resolves any skipped or unanswered rows with the sales engineer.
- [ ] The **sales engineer** exports a copy, reopens it in Excel and checks the first and last responses, flagged rows, other tabs and required dropdowns.
- [ ] The **account owner** confirms the recipient and delivery channel, then sends only the approved customer copy. Keep the library, evidence notes and review log internal.
