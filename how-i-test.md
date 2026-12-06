# How I test

A short note on how I work: how I get from a requirement to test cases, what I check around a form, and how I report a bug. The examples are the PracticeShop samples in this repository.

## From a requirement to test cases

I read the requirement three times for three different things: once for the path a user takes when everything works, once for the rules (lengths, formats, limits, lifetimes), and once for what it does not say.

Then I break it into testable statements and number them (R1.1, R1.2 ... in `test-cases/requirement-reference.md`). Every test case cites the statement it proves, so nothing is covered twice and nothing is quietly missed. When a case fails I can point at the line of the requirement it broke.

For each statement I pick the technique that fits it:

- **Valid and invalid data:** equivalence partitioning. One case from the accepted set, one from each kind of rejection.
- **Lengths, counts, times, amounts:** boundary values. Just below, at, and just above the limit, because that is where the code usually gets it wrong.
- **Rules that interact:** a decision table, one row per combination that can change the outcome (field rules plus lockout plus link lifetime).
- **Something that changes over time:** state checks. A session, a reset link or a lockout is tested before the change, during it, and after it.
- **Messages:** the wording is a requirement of its own when it must not leak information, so I test the wording, not only that an error appears.

Expected results come from the requirement, not from what the app happens to do. If the two disagree I say so, and I say whether I think it is a defect or a gap in the requirement, because that is a different conversation.

I end a set with a short note on what it does not cover. A test set that pretends to cover everything is not useful to the next person.

## What I check around a form

**Field level:** required, format, minimum and maximum length at the boundaries, spaces at the start and end, paste, autofill, characters the field should not accept, very long input, submit with everything empty.

**Behaviour:** Tab order, Enter to submit, double-clicking submit, where the error message appears (next to the field, not only at the top), whether it stays readable while the user fixes the field, whether the form keeps what was typed after an error, the back button after submitting, and a refresh in the middle of the flow.

**Account and security:** what the error messages reveal, lockout and its unlock, what happens to other sessions after a password change, link expiry and reuse, and whether a link can be used by someone who did not request it.

**Around the flow:** the same steps in a second browser and at a phone-sized viewport, keyboard only, zoom at 200%, and a slow or dropped connection during submit.

## How I report a bug

One defect per report. If I find three problems, that is three reports, each one retestable on its own.

The title is the condition plus what is wrong ("Password field accepts 65 characters on sign-in"), so the title alone tells a developer where to look.

The body has the environment (build, browser, OS, screen), the preconditions, numbered steps that reproduce it from a fresh state, the expected result quoted from the requirement, and the actual result with the exact wording of any message.

Severity and priority are separate and I state both: severity is the impact on the product, priority is how soon it should be fixed. A crash in a rarely used screen can be high severity and low priority; a wrong message on the sign-in page is low severity and high priority if it leaks whether an account exists.

I write steps so the report can be reproduced without a screenshot. A screenshot supports a report, it does not carry it. When the fix lands I retest the exact steps, then the cases around them, and I say what I retested.
