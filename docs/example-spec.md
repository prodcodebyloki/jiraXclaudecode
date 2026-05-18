# Example Product Spec — User Authentication

## Overview
Users must be able to log in securely and manage their sessions.

## Requirements

### REQ-1: Email/Password Login
As a registered user, I want to log in with email and password, so that I can access my account.

Acceptance Criteria:
- Given valid credentials, when I submit the login form, then I am redirected to the dashboard.
- Given invalid credentials, when I submit, then I see an error message without revealing which field is wrong.
- Given 5 failed attempts, when I try again, then my account is locked for 15 minutes.

### REQ-2: Password Reset
As a user who forgot their password, I want to receive a reset link by email, so that I can regain access.

Acceptance Criteria:
- Given a valid registered email, when I request reset, then a link is sent within 60 seconds.
- Given an expired link (>1 hour), when I click it, then I see an expiry message and can request a new one.

### REQ-3: Session Timeout
The system shall expire inactive sessions after 30 minutes.

<!-- Ambiguous: no actor, no AC — extract-requirements should flag this -->

### REQ-4: Performance
Login must be fast.

<!-- Ambiguous: "fast" undefined — extract-requirements should flag this -->
