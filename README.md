# Closho — Product Case Study

A product-management case study for a multi-sided fashion commerce platform connecting customers, independent sellers and platform operations.

> **Product status:** Working prototype / product exploration. Closho is not currently a production marketplace. The live prototype is intended to demonstrate proposed customer, seller and admin journeys using a mixture of implemented functionality and clearly identified simulated flows.

## Prototype

- **Customer experience:** https://closho.vercel.app
- **Admin experience:** https://closho-admin.vercel.app

Use the **Continue as a Tester** entry point where available to explore the prototype without creating a real customer or administrator account. Tester access is a demonstration environment; it does not grant production permissions or expose live customer, order, seller or payment records. Some actions and records are simulated with sample data.

## Product at a glance

Closho explores a multi-store fashion commerce experience with three primary actors:

| Actor | Intended role |
|---|---|
| Customer | Discover products, browse the shopping experience, register and manage their account |
| Seller | Apply to join the marketplace, verify contact details and await platform approval |
| Platform administrator | Review marketplace operations and manage platform workflows |

## Core journeys

### Customer
1. Enter the customer app as a tester to explore, or register with full name, email and password.
2. Verify the email using a one-time password (OTP).
3. After successful verification, return to login and authenticate with the registered email and password.
4. Use the forgot-password flow to request an email OTP and set a replacement password.
5. View the signed-in customer's own name and email in the profile.

Email OTP is part of the intended account lifecycle. Guest/tester access is separate from registered customer authentication.

### Seller
1. Open the seller registration journey from the admin-facing entry page.
2. Submit personal and business details, including email, password and GST information.
3. Complete the email-verification step in the proposed journey.
4. See the application status as **Pending Approval**.
5. After a future platform review and approval, use the seller account for the seller-scoped experience.

The current seller application, OTP step and approval/rejection interactions are prototype demonstrations; they do not create a production seller account or perform a live approval.

### Administrator and tester
- The administrator login remains separate from seller registration.
- Tester mode is a safe demonstration path and must not grant administrator credentials, API tokens or access to live operational data.
- The tester workspace uses fictional sample data and local-only demonstration interactions.

## Product documentation

- [Product Requirements Document](PRD.md)
- [Prototype flows and implementation boundaries](PROTOTYPE_FLOWS.md)

## Product principles

- Separate customer, seller and administrator roles.
- Keep guest/tester exploration separate from real account authentication.
- Make email verification and account recovery explicit in the customer journey.
- Keep seller onboarding and platform approval distinct from administrator login.
- Clearly label simulated prototype behavior and avoid implying production readiness.
- Protect live operational data from tester access.

## Scope and status

This repository documents the product concept and prototype journeys. It is not a statement that every described capability is production implemented. The PRD and flow documentation identify intended behavior, prototype demonstrations and outstanding production requirements separately.

## Project ownership

Product case study maintained by Himanshu Rana.
