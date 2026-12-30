# Online Marketplace: Security Assessment

**Type:** Manual web application assessment under an authorized program
**Date:** December 2026
**Researcher:** [Artenis Alija](https://github.com/artenisalija)

> The company is not named. This page lists the procedures used and the checks that held. It is not a full account of the assessment: anything reportable goes only to the company, through its program.

---

## Overview

The business is an online marketplace where people both buy and sell. Accounts hold addresses, messages and seller settings. The question was whether one member could reach another member's private data.

---

## Ground Rules

- Scope and rules read before any request
- No automated vulnerability scanners, brute force or denial of service
- Two member accounts with a public test address
- No purchases, bids or sales
- No queries about other members

---

## Procedures and Results

| Procedure | What was checked | Result |
|---|---|---|
| Cross-account read | Requesting another member's address by ID | No data returned; the owner could read it |
| Cross-account modification | Updating and deleting another member's address | Refused; the address was unchanged |
| Seller data access control | Requesting another member's account status and seller settings | No data returned |
| Excessive data exposure | Asking for email, phone and address on a public profile | Not available on public profiles |
| Unauthenticated access | Repeating the read requests without logging in | No data returned |
| Session handling | Using older sessions after a password change | Sessions ended |

**Not covered:** Orders, payments, live features, message access by a third member, and file uploads.

---

## How Results Were Confirmed

- **Control first.** Where possible, the action was shown to work for its rightful owner before it was tried from elsewhere.
- **Content over status codes.** The check was whose data came back and whether anything changed.
- **Inconclusive is not secure.** Tests that proved nothing either way are left out of the table.

---

## Lessons for Similar Systems

1. Keep public and private profiles as separate types, so private fields cannot be requested by mistake.
2. Return the same empty answer for foreign and nonexistent records.
3. An empty answer proves nothing until the owner has received a full one.

---

A short assessment cannot prove that a platform has no vulnerabilities.

*Only test systems you own or have explicit permission to test.*
