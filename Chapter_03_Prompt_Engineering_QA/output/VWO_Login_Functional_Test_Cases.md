# VWO Login — Functional Test Cases

| Document field | Value |
|---|---|
| Test Case Set ID | Proposed: VWO-LOGIN-TC-001 |
| Application | VWO login page |
| URL | https://app.vwo.com/ |
| Status | Draft — for review |
| Basis | Approved requirements in `STAR.md` and `CLEAR.md` |

> **Scope note:** Test cases use only the requirements below. Any extra coverage is labeled as a recommendation. Unspecified behavior is marked **Requires clarification**; do not treat it as an approved pass/fail criterion.

## Requirements Traceability

| ID | Approved requirement |
|---|---|
| R-01 | Registered users can log in with valid credentials. |
| R-02 | Invalid credentials must not grant access. |
| R-03 | Email and password are mandatory. |
| R-04 | Successful login opens the authenticated dashboard. |

## Execution Preconditions and Data

- Confirm the target environment is authorized for testing. The environment tier is **Requires clarification**.
- Use a dedicated registered test account, with credentials supplied through an approved secret-storage method. Do not write credentials in test records or evidence.
- Obtain approved, known-invalid values for invalid credential tests.
- Cleanly sign out or use a fresh unauthenticated browser context before each case. The supported logout procedure is **Requires clarification**.
- Exact error messages, field formats, maximum/minimum lengths, and dashboard route are not specified.
- Priority labels below are **recommendations** for test planning, not approved product priorities.

## Test Cases

### TC-01 — Log in with valid credentials

- **Type:** Positive / functional
- **Priority:** P1 (recommended)
- **Requirements:** R-01, R-04
- **Preconditions/data:** Registered test user with valid email and password.
- **Steps:**
  1. Open the login page in an unauthenticated browser context.
  2. Enter the test user’s valid email.
  3. Enter the corresponding valid password.
  4. Submit the login form.
- **Expected result:** The user is authenticated and the authenticated dashboard opens.
- **Status:** Ready when the approved account and environment are available.

### TC-02 — Reject an incorrect password

- **Type:** Negative / functional
- **Priority:** P1 (recommended)
- **Requirements:** R-02
- **Preconditions/data:** Registered test email and a password confirmed to be invalid for that account.
- **Steps:**
  1. Open the login page in an unauthenticated browser context.
  2. Enter the registered test email.
  3. Enter the approved invalid password.
  4. Submit the login form.
- **Expected result:** Access is not granted. **Requires clarification:** specify the observable unauthenticated state and any expected validation response; no exact message is assumed.
- **Status:** Ready when approved test data is available.

### TC-03 — Reject an unregistered email

- **Type:** Negative / functional
- **Priority:** P1 (recommended)
- **Requirements:** R-02
- **Preconditions/data:** Email confirmed to be unregistered in the test environment and an approved password value.
- **Steps:**
  1. Open the login page in an unauthenticated browser context.
  2. Enter the approved unregistered email.
  3. Enter the approved password value.
  4. Submit the login form.
- **Expected result:** Access is not granted. **Requires clarification:** confirm approved test data and the observable unauthenticated state.
- **Status:** Ready when approved test data is available.

### TC-04 — Submit an empty email

- **Type:** Negative / boundary
- **Priority:** P1 (recommended)
- **Requirements:** R-03
- **Preconditions/data:** Password field contains a non-empty test value; email is empty.
- **Steps:**
  1. Open the login page in an unauthenticated browser context.
  2. Leave the email field empty.
  3. Enter a non-empty password test value.
  4. Submit the login form.
- **Expected result:** Login is not completed because email is mandatory. **Requires clarification:** confirm the observable validation behavior.
- **Status:** Ready once the UI and test environment are available.

### TC-05 — Submit an empty password

- **Type:** Negative / boundary
- **Priority:** P1 (recommended)
- **Requirements:** R-03
- **Preconditions/data:** Email field contains a test value; password is empty.
- **Steps:**
  1. Open the login page in an unauthenticated browser context.
  2. Enter a test email value.
  3. Leave the password field empty.
  4. Submit the login form.
- **Expected result:** Login is not completed because password is mandatory. **Requires clarification:** confirm the observable validation behavior.
- **Status:** Ready once the UI and test environment are available.

### TC-06 — Submit both fields empty

- **Type:** Negative / boundary
- **Priority:** P1 (recommended)
- **Requirements:** R-03
- **Preconditions/data:** Email and password are both empty.
- **Steps:**
  1. Open the login page in an unauthenticated browser context.
  2. Leave the email field empty.
  3. Leave the password field empty.
  4. Submit the login form.
- **Expected result:** Login is not completed because both fields are mandatory. **Requires clarification:** confirm whether the combined-empty case has any special validation behavior.
- **Status:** Ready once the UI and test environment are available.

### TC-07 — Probe the shortest non-empty invalid credential values

- **Type:** Negative / boundary / edge
- **Priority:** P2 (recommended)
- **Requirements:** R-02
- **Preconditions/data:** Use short, non-empty values confirmed by the test-account owner to be invalid credentials. Do not assume a minimum length or format rule.
- **Steps:**
  1. Open the login page in an unauthenticated browser context.
  2. Enter the approved short invalid email value.
  3. Enter the approved short invalid password value.
  4. Submit the login form.
- **Expected result:** Because the supplied test data is confirmed invalid, access is not granted. **Requires clarification:** any minimum/maximum input length or format behavior; this case does not define those rules.
- **Status:** Requires approved test values. Length-specific pass/fail behavior is not defined.

### TC-08 — Probe whitespace-only required fields

- **Type:** Negative / boundary / edge
- **Priority:** P2 (recommended)
- **Requirements:** R-03
- **Preconditions/data:** Whitespace-only email and/or password values, as approved for the environment.
- **Steps:**
  1. Open the login page in an unauthenticated browser context.
  2. Enter only whitespace in the email field and submit; record the result.
  3. Reset the form, enter a valid test email and only whitespace in the password field, then submit.
- **Expected result:** **Requires clarification:** the requirements do not say whether whitespace-only values count as empty or what response is expected. Do not mark this case pass/fail until clarified.
- **Status:** Blocked pending product-owner clarification.

### TC-09 — Check dashboard access before authentication

- **Type:** Security / access control (recommended)
- **Priority:** P1 (recommended)
- **Requirements:** R-02 (access-control intent)
- **Preconditions/data:** An unauthenticated browser context and the approved dashboard URL.
- **Steps:**
  1. Start a fresh unauthenticated browser context.
  2. Navigate directly to the approved dashboard URL.
  3. Observe whether authenticated dashboard content is available.
- **Expected result:** **Recommendation:** unauthenticated access should not expose the authenticated dashboard. **Requires clarification:** the dashboard URL and explicit direct-navigation access-control requirement are not supplied.
- **Status:** Blocked until the route and expected behavior are confirmed.

### TC-10 — Check dashboard access after a rejected login

- **Type:** Security / access control (recommended)
- **Priority:** P1 (recommended)
- **Requirements:** R-02 (access-control intent)
- **Preconditions/data:** An unauthenticated browser context, approved invalid credentials, and the approved dashboard URL.
- **Steps:**
  1. Open the login page in a fresh unauthenticated browser context.
  2. Submit the approved invalid credentials.
  3. After the failed attempt, navigate directly to the approved dashboard URL.
  4. Observe whether authenticated dashboard content is available.
- **Expected result:** Invalid credentials must not grant access. **Recommendation:** the dashboard should remain unavailable after the rejected login. **Requires clarification:** confirm direct-navigation behavior and how the unauthenticated state is identified.
- **Status:** Blocked until the route and expected behavior are confirmed.

## Review Notes

- TC-01 covers dashboard access after a successful login (R-04).
- TC-09 and TC-10 are proposed direct-navigation access-control checks; the provided requirements do not specify a dashboard URL or direct-navigation behavior.
- Empty values are the only field boundary explicitly supported by the requirements. Whitespace handling and length boundaries require clarification.
- Do not add expected error text, lockout behavior, password rules, or session behavior without an approved requirement.
