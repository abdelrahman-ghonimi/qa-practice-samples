# Bug reports

Six practice bug reports written the way I file them, against the fictional PracticeShop build described in `../test-cases/requirement-reference.md`. **These are practice samples.** The app does not exist and these defects were not found in a real product; each report is written to show the shape and the level of detail I would give a developer.

No screenshots are attached, because there is no real app to screenshot. Each report is written so it can be reproduced from the text alone.

---

## BUG-01: Password field accepts 65 characters on sign-in

**Environment:** PracticeShop test build, Chrome 131 on Windows 11, 1366x768. Account qa.tester@example.com.
**Preconditions:** User is signed out.
**Steps to reproduce:**
1. Open the sign-in page.
2. Enter qa.tester@example.com in Email.
3. Enter a 65-character password.
4. Click Sign in.

**Expected:** The field-level message for the 8 to 64 character rule appears and no sign-in attempt is made (R1.4).
**Actual:** The form submits the 65-character password and the generic "Email or password is incorrect" message appears. A 66-character password behaves the same way, so the upper limit is not enforced at all rather than off by one.
**Severity:** Minor. **Priority:** Medium.

---

## BUG-02: Lockout message reveals that an account exists

**Environment:** PracticeShop test build, Chrome 131 on Windows 11.
**Preconditions:** One registered address (qa.tester@example.com) and one unregistered address (no.account@example.com).
**Steps to reproduce:**
1. Submit a wrong password for qa.tester@example.com five times.
2. Read the message on the fifth attempt.
3. Clear the fields, enter no.account@example.com, and submit a wrong password five times.
4. Read the message on the fifth attempt.

**Expected:** The same wording in both cases, with no hint about whether the address is registered (R1.5, R1.6).
**Actual:** Step 2 shows "This account is locked for 15 minutes. Try again later." Step 4 keeps showing "Email or password is incorrect". The lockout message appears only for registered addresses, so the form can be used to test whether an address has an account, five attempts at a time.
**Severity:** Major (information disclosure). **Priority:** High.

---

## BUG-03: Remember me session ends after about 24 hours

**Environment:** PracticeShop test build, Chrome 131 on Windows 11, cookies not cleared between sessions.
**Preconditions:** User is signed out.
**Steps to reproduce:**
1. Sign in with Remember me checked.
2. Close the browser and reopen it after 23 hours 50 minutes. The user is still signed in.
3. Close the browser and reopen it after 24 hours 10 minutes.

**Expected:** The user is still signed in for up to 30 days (R1.7).
**Actual:** At step 3 the user is signed out and sent to the sign-in page. Reproduced twice, at 23h50m (signed in) and 24h10m (signed out), so the session appears to last 24 hours regardless of the setting.
**Severity:** Minor. **Priority:** Medium.

---

## BUG-04: An older reset link still works after a newer reset request

**Environment:** PracticeShop test build, Chrome 131 on Windows 11. Test mailbox for qa.tester@example.com.
**Preconditions:** User is signed out.
**Steps to reproduce:**
1. At 10:00 request a reset for qa.tester@example.com and keep the received link (link 1).
2. At 10:02 request a reset again and keep the new link (link 2).
3. At 10:05 open link 1 and set a new password.
4. Open link 2.

**Expected:** Link 1 is refused as no longer valid (R2.6), and link 2 is the only usable link.
**Actual:** Link 1 opens the reset form and the password is changed. Link 2 then shows "This link is no longer valid". The newest link is the one that gets invalidated, which is the opposite of the requirement.
**Severity:** Major. **Priority:** High.

---

## BUG-05: Existing sessions stay signed in after a password reset

**Environment:** PracticeShop test build, Chrome 131 on Windows 11 (browser A) and Firefox 132 on Windows 11 (browser B).
**Preconditions:** The account is signed in on browser A. A reset link was received in browser B.
**Steps to reproduce:**
1. In browser B, complete the password reset and confirm success.
2. In browser A, open the account page.

**Expected:** Browser A is signed out and sent to the sign-in page (R2.5).
**Actual:** Browser A stays signed in and the account page loads normally. It stays signed in until the session ends on its own, so a reset does not remove access from a session that may be the reason for the reset.
**Severity:** Major. **Priority:** High.

---

## BUG-06: Sign-in error message disappears on the first keystroke

**Environment:** PracticeShop test build, Chrome 131 on Windows 11, 1366x768 and a 390x844 phone-sized viewport.
**Preconditions:** User is signed out.
**Steps to reproduce:**
1. Enter qa.tester@example.com and a wrong password.
2. Click Sign in. The message "Email or password is incorrect" appears above the form.
3. Click into the Password field and type one character.

**Expected:** The message stays visible until the next submit, so the user can read it while correcting the field.
**Actual:** The message disappears on the first keystroke. A user who looks at the field while retyping loses the message, and on the phone-sized viewport the form jumps up by one line as it goes, which moves the field under the finger.
**Severity:** Minor. **Priority:** Low.
