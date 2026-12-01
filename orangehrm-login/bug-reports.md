# Bug Reports & UX Observations

## Bugs

### BUG_01: Old "Invalid credentials" alert stays visible on next submit
- Module: Login
- Severity: Low
- Steps: Enter wrong username/password and click Login, then change username, leave password blank, and click Login again.
- Expected: Old banner should clear.
- Actual: Old red banner stays on top along with the new "Required" error.

### BUG_02: Inconsistent space handling in Username field
- Module: Login
- Severity: Low
- Steps: Log in with "Admin " (trailing space) -> works; log out and try " Admin" (leading space) -> fails.
- Expected: Leading and trailing spaces should be handled consistently.
- Actual: Trailing space logs in, leading space fails with "Invalid credentials".

### BUG_03: Password field allows login with trailing space
- Module: Login
- Severity: Medium
- Steps: Enter valid username (Admin) and valid password with an extra space at the end ("admin123 "), then click Login.
- Expected: Login should fail because passwords must match exactly.
- Actual: User logs in successfully with the trailing space.

## UX Observations / Improvements

### UX_01: Misleading confirmation wording for non-existent username
- Module: Forgot Password
- Details: Submitting a non-existent username (`sdfsfudhd`) shows "Reset Password link sent successfully". Not revealing if a username exists is good for security, but wording should be neutral like "If an account exists for this username, a reset link has been sent."

### UX_02: No "Back to Login" button or link on confirmation screen
- Module: Forgot Password
- Details: No "Back to Login" button or link on the Reset Password confirmation screen; user has to use the browser Back button.
