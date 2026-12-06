# QA practice samples

**Who I am.** Manual QA tester, ISTQB CTFL certified, based in Cairo, about 1.5 years of testing web applications.

**What this repo is.** A set of practice samples I wrote to show how I work: how I turn a requirement into test cases, what I check around a form, and how I write a bug report. Everything here is written against a short made-up requirement for a made-up app called PracticeShop. **These are practice samples, not work done for an employer or a client.** No company data, no production code and no real defect is in this repository.

## What is in here

| Path | What it is |
| --- | --- |
| `test-cases/requirement-reference.md` | The short fictional requirement the test cases are derived from. Read this first. |
| `test-cases/login-and-password-reset-test-cases.md` | 15 manual test cases for the sign-in and password-reset flow, in a table: ID, title, preconditions, steps, expected result, priority. |
| `test-cases/login-and-password-reset-test-cases.csv` | The same 15 cases as CSV, for import into a test management tool. |
| `bug-reports/bug-reports.md` | 6 practice bug reports written the way I file them: title, environment, steps to reproduce, expected, actual, severity, priority. |
| `how-i-test.md` | One page on how I derive cases from a requirement, what I check around a form, and how I report a bug. |

## How to read it

1. Read `test-cases/requirement-reference.md` (two minutes). It is short on purpose: every test case traces back to one of its numbered requirements.
2. Skim the test-case table and look at how the cases cover that requirement: the valid path, field validation, boundaries, error messages, account lockout, reset-link lifetime.
3. Read the bug reports. Each one is a single defect, with steps that reproduce it without a screenshot, expected versus actual, and a severity I can justify.
4. `how-i-test.md` is the reasoning behind both.

## Notes

- The app, the accounts and the defects are fictional. The bug reports describe what a defect would look like if it existed; they were not found in a real product.
- No screenshots are attached to the bug reports, because the app they describe does not exist. The steps are written to be reproducible from text alone.
- No metrics, clients or employers are claimed anywhere in this repository.
