# Closho — Product Requirements Document

**Document type:** Product Requirements Document  
**Product stage:** Working prototype / product exploration  
**Status:** Draft for product validation  
**Owner:** Product — Himanshu Rana

---

## 1. Product overview

Closho is a proposed multi-sided fashion commerce platform. The product concept brings customers, marketplace sellers and platform administrators into connected but role-separated experiences.

The current application is a working prototype used to demonstrate product flows and interface concepts. It is **not a production marketplace**. Tester mode is provided so reviewers can explore the intended experience without being granted real administrator access or access to live operational records.

## 2. Problem and opportunity

Fashion commerce involving multiple sellers and stores requires distinct experiences for shoppers, sellers and platform operators. The product opportunity is to define a coherent journey for each actor while keeping identity, permissions and operational responsibilities separate.

This PRD defines the target journeys and distinguishes prototype simulations from capabilities that still require production implementation.

## 3. Product goals

1. Demonstrate a clear customer discovery and account lifecycle.
2. Define a seller application journey with verification and an approval gate.
3. Preserve a separate, protected administrator sign-in.
4. Provide a safe tester entry point for product walkthroughs.
5. Make prototype limitations explicit so users do not mistake sample interactions for live marketplace operations.

### Non-goals for the current prototype

- Operating a live marketplace or processing real customer payments.
- Granting tester users administrator permissions.
- Exposing real customer, seller, order, store or payment records in tester mode.
- Treating simulated seller approval as a real account approval.
- Claiming production readiness, production security certification or live operational reliability.

## 4. Personas and roles

| Role | Primary need | Access boundary |
|---|---|---|
| Customer | Explore the storefront and manage a personal account | Customer-owned account and customer-facing features |
| Guest / tester customer | Explore the customer prototype without registration | Limited prototype access; no registered identity |
| Seller applicant | Submit business details and request marketplace participation | Application journey; no seller operations before approval |
| Approved seller | Use the seller experience after platform approval | Seller-scoped access only |
| Platform administrator | Operate and review platform workflows | Separate authorized administrator account |
| Admin-panel tester | Explore the admin interface | Fictional sample data only; no admin API token |

## 5. Customer journey requirements

### 5.1 Prototype entry

- Provide a distinct **Continue as a Guest / Tester** option.
- Guest access must not be confused with registered customer authentication.
- The prototype must communicate that guest access is for exploration and may not support authenticated actions.

### 5.2 Registration

Required inputs:
- Full name
- Email address
- Password

Expected journey:
1. Customer submits registration details.
2. System initiates email OTP verification.
3. Customer enters the OTP sent to the submitted email address.
4. On successful verification, show: **“Registration successful. You can now log in with your email and password.”**
5. Customer returns to the login screen and signs in using the same email and password.

### 5.3 Login

- Use email and password for normal customer login.
- Do not require an OTP during every normal login.
- A verified registered customer must see their actual name and email in the profile, not a guest label.

### 5.4 Forgot password

1. Customer submits their registered email address.
2. System sends a password-reset OTP to that email.
3. Customer verifies the OTP.
4. Customer sets a new password.
5. Customer can log in with the new password.

## 6. Seller onboarding journey

### 6.1 Application

Seller registration is a separate flow from administrator login. The application collects:
- Full name
- Email address
- Password
- Phone number
- Business name
- GST number

### 6.2 Verification and review

Target journey:
1. Seller submits the application.
2. Seller completes email verification.
3. Application enters **Pending Approval**.
4. An authorized platform reviewer reviews the application and chooses approve or reject.
5. The seller receives an application-status notification.
6. An approved seller can later sign in with the same credentials and receives seller-scoped access.

**Prototype boundary:** The current UI demonstrates the verification and pending-approval journey. OTP verification, application persistence, GST validation, reviewer workflow, approval notification email and production seller provisioning are not established as live capabilities by this prototype. Any approve/reject controls shown in the demo are simulated.

## 7. Administrator and tester access

### 7.1 Administrator

- Keep the real administrator login separate from seller registration.
- Do not turn tester access into administrator access.
- Preserve existing administrator authentication and authorization boundaries.

### 7.2 Admin-panel tester

- Provide a separate **Continue as a Tester** entry.
- Show a navigable admin-workspace prototype with clearly labelled fictional metrics and records.
- Tester mode must not receive an administrator API token or refresh token.
- Tester mode must not access real customer, order, store, seller, payment or production settings data.
- Demo edits, where present, must remain local to the prototype session and must not mutate production records.
- Provide an obvious way to exit tester mode.

## 8. Prototype links and walkthrough

- Customer prototype: https://closho.vercel.app
- Admin prototype: https://closho-admin.vercel.app

To explore:
1. Open the customer or admin prototype.
2. Choose the guest/tester entry point when it is available.
3. Explore the visible customer journey or admin workspace.
4. Treat sample records and simulated actions as illustrative only.

The tester entry point is intended for product exploration. It is not a production customer account, seller account or administrator account.

## 9. Functional requirements summary

| ID | Requirement | Stage / qualification |
|---|---|---|
| CUS-01 | Customer registration with full name, email and password | Existing backend flow; verify in end-to-end testing |
| CUS-02 | Email OTP verification after registration | Existing backend flow; email delivery depends on configured provider |
| CUS-03 | Login using verified email and password | Existing backend flow |
| CUS-04 | Forgot-password OTP and password reset | Existing backend flow |
| CUS-05 | Display authenticated customer's own name and email | Frontend mapping/profile behavior; validate end-to-end |
| CUS-06 | Guest/tester entry for exploration | Prototype-only; authenticated APIs may be unavailable |
| SEL-01 | Seller application form and GST detail capture | Prototype UI |
| SEL-02 | Seller email verification | Demonstrated/simulated in prototype |
| SEL-03 | Pending approval state | Prototype UI |
| SEL-04 | Reviewer approval/rejection and notification | Future production workflow; not implemented as a live flow |
| SEL-05 | Seller-scoped account after approval | Future backend/authorization requirement |
| ADM-01 | Separate administrator login | Existing admin login; preserve |
| TST-01 | Admin tester workspace with fictional data | Prototype-only |
| TST-02 | No live admin API token or operational data in tester mode | Security boundary to validate |

## 10. Non-functional and safety requirements

- Role and permission boundaries must be enforced by the backend in production, not only hidden in the UI.
- Tester routes must not initialize privileged sockets or fetch protected operational data.
- Sample data must be visibly labelled as illustrative.
- Secrets, API keys, passwords and OTP values must never be committed to the repository.
- Email OTP delivery and reset flows require rate limiting, expiry and secure verification.
- Seller approval must be auditable before production launch.
- Production deployment requires security review, automated tests, monitoring and end-to-end validation.

## 11. Open questions and future decisions

- What evidence and business checks are required for seller approval?
- Which administrator role is authorized to approve or reject seller applications?
- What notification channel and email template should communicate application status?
- What seller permissions and store-scoping rules apply after approval?
- Which customer actions should remain available in guest mode?
- Which prototype interactions should be retained, redesigned or removed before production?

These decisions should be resolved before the corresponding production capabilities are implemented.

## 12. Release and validation criteria

Before describing the prototype as verified:
- Test customer registration, OTP verification, login and password reset end-to-end.
- Confirm the signed-in customer profile displays the correct identity.
- Confirm guest mode cannot access protected customer APIs.
- Confirm admin tester mode opens the full intended demo workspace.
- Confirm tester mode cannot obtain admin tokens or read/write live records.
- Confirm seller application steps are clearly marked as simulated where they are not backed by a live service.
- Test the deployed customer and admin URLs after the corresponding changes are merged and deployed.

**Current release classification: Prototype. Not production-ready.**
