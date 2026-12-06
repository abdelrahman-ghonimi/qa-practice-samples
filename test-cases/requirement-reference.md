# Requirement reference (fictional)

PracticeShop is a made-up web shop used only for these exercises. The lines below are the requirement the test cases in this folder are derived from. They are not a real product's specification, and nothing here comes from an employer or a client.

## R1 Sign in

- **R1.1** A registered user signs in with an email address and a password.
- **R1.2** The email is case-insensitive. The password is case-sensitive.
- **R1.3** The email field must contain a valid address of at most 254 characters.
- **R1.4** The password field takes 8 to 64 characters.
- **R1.5** After 5 failed attempts for the same account within 15 minutes, further attempts are refused for 15 minutes, whatever password is entered. The message must not confirm that the account exists.
- **R1.6** Error messages must not reveal whether an email address has an account.
- **R1.7** A successful sign-in lands on the account page. With "Remember me" checked the session is kept for 30 days. Without it, the session ends when the browser closes.

## R2 Password reset

- **R2.1** The sign-in page has a "Forgot password?" link.
- **R2.2** The user enters an email address. The system shows the same confirmation message whether or not the address is registered.
- **R2.3** The reset link is valid for 60 minutes and can be used once.
- **R2.4** The new password follows the same rules as R1.4 and must differ from the current password.
- **R2.5** After a successful reset, all active sessions of that account are signed out.
- **R2.6** A newer reset request invalidates any older link.

## Test data used throughout

- Registered account: qa.tester@example.com, password Practice#2026.
- Unregistered address: no.account@example.com.
- Environment: PracticeShop test build, Chrome 131 on Windows 11, 1366x768.
