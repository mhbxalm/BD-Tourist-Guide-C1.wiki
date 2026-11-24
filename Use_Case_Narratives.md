<div align="center">

# BD Tourist Guide

### Use Case Narratives

*A web platform that connects travelers with local guides in Bangladesh*

</div>

<br>

**Prepared By**

| Name | Student ID |
|:---|:---:|
| Md. Mahbub Alam | 2221100 |
| Sabbir Ahmmed | 2220580 |
| Rehnuma Afrin Rose | 2330033 |
| Farhana Chowdhury Jenin | 2330911 |

---

## Contents

1. [Introduction](#1-introduction)
   - [1.1 Purpose](#11-purpose) · [1.2 How to Read a Narrative](#12-how-to-read-a-narrative)
2. [Actors](#2-actors)
3. [Use Case Summary](#3-use-case-summary)
4. [Use Case Narratives](#4-use-case-narratives)
   - [UC-01 · Register as a Traveler](#uc-01--register-as-a-traveler)
   - [UC-02 · Log In](#uc-02--log-in)
   - [UC-03 · Log Out](#uc-03--log-out)
   - [UC-04 · Reset Forgotten Password](#uc-04--reset-forgotten-password)
   - [UC-05 · Apply as a Guide](#uc-05--apply-as-a-guide)
   - [UC-06 · Verify Guide Application](#uc-06--verify-guide-application)
   - [UC-07 · Search and Filter Guides](#uc-07--search-and-filter-guides)
   - [UC-08 · Send Booking Request](#uc-08--send-booking-request)
   - [UC-09 · Accept or Decline Booking Request](#uc-09--accept-or-decline-booking-request)
   - [UC-10 · Rate and Review a Guide](#uc-10--rate-and-review-a-guide)
   - [UC-11 · Reply to a Review](#uc-11--reply-to-a-review)
   - [UC-12 · View Role-Based Dashboard](#uc-12--view-role-based-dashboard)
5. [Traceability Matrix](#5-traceability-matrix)

---

## 1. Introduction

### 1.1 Purpose

This document describes the use cases of the BD Tourist Guide platform in narrative form. Each narrative explains how an actor interacts with the system to reach a goal, step by step, including the alternative and exception flows. It turns the user stories in Section 3.1 of the SRS into detailed behavior that designers can model and testers can verify.

### 1.2 How to Read a Narrative

| Field | Meaning |
|:---|:---|
| **Related Requirements** | The functional and non-functional requirements from the SRS that the use case satisfies. |
| **Primary / Secondary Actors** | The primary actor starts the use case to reach a goal; secondary actors support it or are affected by it. |
| **Trigger** | The event that starts the use case. |
| **Preconditions / Postconditions** | What must be true before it starts, and what is true after it ends successfully or fails. |
| **Main Flow** | The normal, successful sequence of steps. |
| **Alternative Flows (A#)** | Valid variations of the normal path. |
| **Exception Flows (E#)** | Error or failure situations and how the system responds. |
| **Business Rules / Notes** | Rules taken from the SRS that govern the use case. |

---

## 2. Actors

| Actor | Description |
|:---|:---|
| **Traveler** | A local or foreign tourist who registers, searches for guides, sends booking requests, and writes reviews. An unverified traveler can browse but cannot send booking requests. |
| **Local Guide** | A local resident who applies to join, is verified by an administrator, receives and answers booking requests, and may reply to reviews. |
| **Administrator** | Platform staff who review guide applications and approve or reject them. |
| **Registered User** | Generalization of Traveler, Local Guide, and Administrator for functions they all share, such as logging in and resetting a password. |
| **Email / SMS Service (external)** | Delivers verification links, OTP codes, password reset links, and booking notifications. |
| **System Timer** | Internal trigger that expires booking requests when the guide does not respond within 24 hours. |

---

## 3. Use Case Summary

| ID | Use Case | Primary Actor | SRS Requirement |
|:---:|:---|:---|:---|
| **UC-01 | Register as a Traveler | Traveler | FR-01 |
| **UC-02 | Log In | Registered User | FR-02 |
| **UC-03 | Log Out | Registered User | FR-02 |
| **UC-04 | Reset Forgotten Password | Registered User | FR-02 |
| **UC-05 | Apply as a Guide | Local Guide (applicant) | FR-03 |
| **UC-06 | Verify Guide Application | Administrator | FR-04 |
| **UC-07 | Search and Filter Guides | Traveler | FR-05 |
| **UC-08 | Send Booking Request | Traveler | FR-06 |
| **UC-09 | Accept or Decline Booking Request | Local Guide | FR-07 |
| **UC-10 | Rate and Review a Guide | Traveler | FR-08 |
| **UC-11 | Reply to a Review | Local Guide | FR-08 |
| **UC-12 | View Role-Based Dashboard | Authenticated User (Traveler, Guide, or Administrator) | FR-09 |

---

## 4. Use Case Narratives

### UC-01 · Register as a Traveler

| | |
|:---|:---|
| **Related Requirements** | FR-01; NFR-SEC-01, NFR-SEC-02, NFR-Q-03, NFR-Q-04, NFR-Q-08 |
| **Primary Actor** | Traveler |
| **Secondary Actors** | Email / SMS service (external) |
| **Description** | A new visitor creates a traveler account using an email address or phone number and a password, and then verifies that email or phone number. |
| **Trigger** | The visitor selectsRegister” (Sign up) on the platform. |
| **Preconditions** | <ul><li>The visitor is not logged in.</li><li>The visitor has internet access and a supported web browser.</li></ul> |
| **Postconditions** | <strong>On success:</strong><ul><li>A traveler account exists with a valid, unique email/phone and password.</li><li>A verification link or OTP has been sent to the email/phone.</li><li>After successful verification, the traveler can send booking requests.</li></ul><strong>On failure:</strong><ul><li>No account is created, and no duplicate account exists for the same email/phone.</li></ul> |
| **Main Flow** | <ol><li>The traveler selects “Register”.</li><li>The system displays the registration form (email or phone number, and password).</li><li>The traveler enters a valid email or phone number and a password, then submits the form.</li><li>The system validates the input: the email/phone is correctly formatted and unused, and the password has at least 8 characters with at least one letter and one number.</li><li>The system creates the account in an unverified state and stores the password securely.</li><li>The system sends a verification link or OTP to the email/phone through the external SMS/email service.</li><li>The system confirms that registration succeeded and asks the traveler to verify the email/phone.</li><li>The traveler opens the verification link or enters the OTP.</li><li>The system marks the email/phone as verified and informs the traveler that booking requests can now be sent.</li></ol> |
| **Alternative Flows** | <strong>A1 – Email/phone is already in use (at step 4):</strong> System shows an error message and does not create an account. The traveler may enter a different email/phone or log in instead (UC-02).<br><br><strong>A2 – Password does not meet the rules (at step 4):</strong> System highlights the password rule that failed and does not submit. The traveler corrects the password; the flow resumes at step 3.<br><br><strong>A3 – Traveler has not yet verified (any time after step 7):</strong> The traveler may log in and browse guides, but when trying to send a booking request (UC-08) the system blocks it and asks the traveler to verify the email/phone first. |
| **Exception Flows** | <strong>E1 – Verification link/OTP is invalid or expired (at step 8):</strong> System shows an error message and the account stays unverified. The traveler must use a valid link/OTP to complete verification.<br><br><strong>E2 – SMS/email service is unavailable (at step 6):</strong> System informs the traveler that the verification message could not be sent. The account stays unverified until verification is completed. |
| **Business Rules / Notes** | <ul><li>Email/phone must be unique across all accounts.</li><li>Password: minimum 8 characters, at least one letter and one number.</li><li>Unverified travelers can browse but cannot send booking requests.</li></ul> |

<div align="right"><a href="#contents">↑ Back to contents</a></div>

---

### UC-02 · Log In

| | |
|:---|:---|
| **Related Requirements** | FR-02; NFR-SEC-01, NFR-SEC-02, NFR-SEC-03, NFR-SEC-05, NFR-SEC-06 |
| **Primary Actor** | Registered User (Traveler, Local Guide, Administrator) |
| **Secondary Actors** | None |
| **Description** | A registered user logs in with their credentials and is taken to the dashboard that matches their role. |
| **Trigger** | The user selectsLog in”. |
| **Preconditions** | <ul><li>The user has a registered account.</li><li>The user is not already logged in.</li><li>The account is not currently locked.</li></ul> |
| **Postconditions** | <strong>On success:</strong><ul><li>The user is authenticated and a session is started.</li><li>The user is on the dashboard for their role (traveler, guide, or administrator).</li></ul><strong>On failure:</strong><ul><li>The user is not logged in. The failed-attempt count is updated; after 5 consecutive failures the account is locked for 15 minutes.</li></ul> |
| **Main Flow** | <ol><li>The user selects “Log in”.</li><li>The system displays the login form.</li><li>The user enters email/phone and password and submits.</li><li>The system checks that the account is not locked and that the credentials are correct.</li><li>The system resets the failed-attempt count, starts a session, and identifies the user’s role.</li><li>The system redirects the user to the dashboard for that role (traveler, guide, or admin).</li></ol> |
| **Alternative Flows** | <strong>A1 – Incorrect credentials (at step 4):</strong> System shows a login-failed message, increases the failed-attempt count by one, and returns to step 2.<br><br><strong>A2 – 5th consecutive failed attempt (at step 4):</strong> System locks the account for 15 minutes and tells the user. The lock is recorded as a security-relevant event.<br><br><strong>A3 – User forgot the password (at step 3):</strong> User selects “Forgot password” and the Reset Password use case (UC-04) begins. |
| **Exception Flows** | System rejects the login attempt, tells the user that the account is temporarily locked, and shows when they can try again (after the 15-minute period). |
| **Business Rules / Notes** | <ul><li>5 consecutive failed attempts cause a 15-minute temporary lock.</li><li>The landing dashboard depends on the user’s role (NFR-SEC-03).</li><li>Passwords are never displayed or stored in plain text.</li></ul> |

<div align="right"><a href="#contents">↑ Back to contents</a></div>

---

### UC-03 · Log Out

| | |
|:---|:---|
| **Related Requirements** | FR-02; NFR-SEC-03, NFR-SEC-06 |
| **Primary Actor** | Registered User (Traveler, Local Guide, Administrator) |
| **Secondary Actors** | None |
| **Description** | A logged-in user ends their session so that the account cannot be used by others on the same device. |
| **Trigger** | The user selectsLog out”. |
| **Preconditions** | <ul><li>The user is logged in.</li></ul> |
| **Postconditions** | <strong>On success:</strong><ul><li>The session is ended.</li><li>Protected pages are no longer accessible until the user logs in again.</li></ul><strong>On failure:</strong><ul><li>If logout fails, the user remains logged in and is shown an error message.</li></ul> |
| **Main Flow** | <ol><li>The user selects “Log out”.</li><li>The system ends the user’s session.</li><li>The system redirects the user to the public home page or login page and confirms the logout.</li></ol> |
| **Alternative Flows** | System treats the user as logged out and redirects to the login page. |
| **Exception Flows** | System shows an error message and asks the user to try again. |
| **Business Rules / Notes** | <ul><li>After logout, using the browser’s back button must not show protected data.</li></ul> |

<div align="right"><a href="#contents">↑ Back to contents</a></div>

---

### UC-04 · Reset Forgotten Password

| | |
|:---|:---|
| **Related Requirements** | FR-02; NFR-SEC-01, NFR-SEC-02, NFR-SEC-05, NFR-SEC-06 |
| **Primary Actor** | Registered User (Traveler, Local Guide, Administrator) |
| **Secondary Actors** | Email / SMS service (external) |
| **Description** | A user who forgot their password requests a single-use reset link and sets a new password. |
| **Trigger** | The user selectsForgot password” on the login page. |
| **Preconditions** | <ul><li>The user has a registered account with a verified email/phone.</li><li>The user has access to that email/phone.</li></ul> |
| **Postconditions** | <strong>On success:</strong><ul><li>The user’s password is changed to the new password.</li><li>The reset link can no longer be used.</li><li>The user can log in with the new password.</li></ul><strong>On failure:</strong><ul><li>The password is unchanged.</li></ul> |
| **Main Flow** | <ol><li>The user selects “Forgot password”.</li><li>The system asks for the registered email/phone.</li><li>The user enters the registered email/phone and submits.</li><li>The system generates a single-use reset link valid for 30 minutes and sends it to the verified email/phone through the external service.</li><li>The system tells the user to check their email/phone.</li><li>The user opens the reset link within 30 minutes.</li><li>The system verifies that the link is valid, unused, and unexpired, and shows the new-password form.</li><li>The user enters a new password and submits.</li><li>The system checks the password rules, saves the new password securely, and marks the link as used.</li><li>The system confirms the password change and directs the user to log in (UC-02).</li></ol> |
| **Alternative Flows** | <strong>A1 – Email/phone is not registered or not verified (at step 4):</strong> System shows the same neutral message as in step 5 (so that account existence is not revealed) and sends no link.<br><br><strong>A2 – New password does not meet the rules (at step 9):</strong> System shows the failed rule and keeps the form open. The user enters a new password; the flow resumes at step 8. |
| **Exception Flows** | <strong>E1 – Link is expired (older than 30 minutes) or already used (at step 7):</strong> System shows an error message and does not allow a password change. The user may request a new link from step 1.<br><br><strong>E2 – SMS/email service is unavailable (at step 4):</strong> System informs the user that the message could not be sent and asks them to try again later. |
| **Business Rules / Notes** | <ul><li>Reset link is single-use and valid for 30 minutes.</li><li>The link is sent only to a verified email/phone.</li><li>Password rules are the same as in registration (UC-01).</li></ul> |

<div align="right"><a href="#contents">↑ Back to contents</a></div>

---

### UC-05 · Apply as a Guide

| | |
|:---|:---|
| **Related Requirements** | FR-03; NFR-SEC-01, NFR-SEC-04, NFR-Q-03, NFR-Q-04, NFR-Q-08 |
| **Primary Actor** | Local Guide (applicant) |
| **Secondary Actors** | None |
| **Description** | A local guide submits a profile, ID document, photo, languages, and covered areas to apply for verification and listing on the platform. |
| **Trigger** | The applicant selectsBecome a guide” (apply as a guide). |
| **Preconditions** | <ul><li>The applicant has internet access and a supported web browser.</li><li>The applicant holds a valid National ID or passport and can upload it (A-02).</li><li>The applicant has no application currently in “Pending Review” or “Verified” status.</li></ul> |
| **Postconditions** | <strong>On success:</strong><ul><li>The application is saved with the status “Pending Review” and appears in the administrator’s review list.</li><li>The guide’s profile is not visible in public search.</li></ul><strong>On failure:</strong><ul><li>No application is submitted; the form shows what must be fixed.</li></ul> |
| **Main Flow** | <ol><li>The applicant selects “Become a guide”.</li><li>The system displays the guide application form.</li><li>The applicant fills in the mandatory fields: profile details, languages spoken, and areas covered.</li><li>The applicant uploads a profile photo and an ID document (JPG, PNG, or PDF, up to 5 MB). May also upload an optional tourism license or certificate.</li><li>The applicant submits the application.</li><li>The system validates that all mandatory fields are complete and valid, and that the uploaded files are of an allowed type and size.</li><li>The system stores the data and files securely and sets the application status to “Pending Review”.</li><li>The system confirms submission and tells the applicant that the application is waiting for review.</li></ol> |
| **Alternative Flows** | <strong>A1 – Mandatory fields are missing or invalid (at step 6):</strong> System highlights each error and does not submit. The applicant corrects the fields; the flow resumes at step 3.<br><br><strong>A2 – File type is not JPG/PNG/PDF or size is over 5 MB (at step 6):</strong> System shows a file-specific error. The applicant uploads a valid file; the flow resumes at step 4.<br><br><strong>A3 – Reapplication after rejection (at step 1):</strong> An applicant whose earlier application was rejected (UC-06, A1) may start a new application. The flow continues from step 2. |
| **Exception Flows** | System shows an error message, does not set the status toPending Review”, and asks the applicant to try again. |
| **Business Rules / Notes** | <ul><li>Allowed documents: JPG, PNG, or PDF, maximum 5 MB.</li><li>A tourism license or certificate is optional but increases trust (A-02).</li><li>While pending or rejected, the guide’s profile is hidden from public search.</li><li>Verification documents must be protected (NFR-SEC-04).</li></ul> |

<div align="right"><a href="#contents">↑ Back to contents</a></div>

---

### UC-06 · Verify Guide Application

| | |
|:---|:---|
| **Related Requirements** | FR-04; NFR-SAF-01, NFR-SEC-03, NFR-SEC-04, NFR-SEC-06 |
| **Primary Actor** | Administrator |
| **Secondary Actors** | Guide applicant (receives the decision) |
| **Description** | An administrator reviews a guides application and documents and then approves or rejects it, so that only genuine guides appear on the platform. |
| **Trigger** | The administrator opens the list of pending guide applications. |
| **Preconditions** | <ul><li>The administrator is logged in with the admin role.</li><li>At least one application has the status “Pending Review”.</li></ul> |
| **Postconditions** | <strong>On success:</strong><ul><li>The application status is “Verified” (approved) or “Rejected”.</li><li>The decision is logged with the administrator’s name and time.</li><li>If approved, the guide has a “Verified” badge and is publicly visible.</li><li>If rejected, the reason is recorded and sent to the applicant.</li></ul><strong>On failure:</strong><ul><li>The application remains “Pending Review”.</li></ul> |
| **Main Flow** | <ol><li>The administrator opens the list of pending guide applications.</li><li>The system displays the pending applications.</li><li>The administrator selects an application.</li><li>The system displays the applicant’s profile details and the uploaded documents.</li><li>The administrator reviews the profile and documents and chooses “Approve”.</li><li>The system changes the status to “Verified”, adds the “Verified” badge, and makes the guide publicly visible in search.</li><li>The system records the decision with the administrator’s name and time, and tells the applicant the application was approved.</li></ol> |
| **Alternative Flows** | <strong>A1 – Administrator rejects the application (at step 5):</strong> Administrator chooses “Reject” and enters a reason. System sets the status to “Rejected”, keeps the profile hidden, records the reason, logs the decision (administrator name and time), and sends the reason to the applicant. The applicant may reapply (UC-05, A3).<br><br><strong>A2 – Administrator leaves without deciding (at step 5):</strong> The application stays “Pending Review” and no notification is sent. |
| **Exception Flows** | <strong>E1 – Rejection reason is empty (A1):</strong> System requires a reason and does not complete the rejection until one is entered.<br><br><strong>E2 – Document cannot be opened or displayed (at step 4):</strong> System shows an error. The administrator may retry, or leave the application pending. |
| **Business Rules / Notes** | <ul><li>Only guides approved by an administrator may be listed and booked (NFR-SAF-01).</li><li>Every decision is logged with the administrator’s name and time.</li><li>A rejection requires a recorded reason.</li><li>Documents are visible only to authorized administrators (NFR-SEC-03, NFR-SEC-04).</li></ul> |

<div align="right"><a href="#contents">↑ Back to contents</a></div>

---

### UC-07 · Search and Filter Guides

| | |
|:---|:---|
| **Related Requirements** | FR-05; NFR-P-01, NFR-P-02, NFR-P-03, NFR-Q-04, NFR-Q-08 |
| **Primary Actor** | Traveler |
| **Secondary Actors** | None |
| **Description** | A traveler searches for verified guides by destination and narrows the results using date, language, specialty, price range, and rating. |
| **Trigger** | The traveler opens the guide search page or enters a destination. |
| **Preconditions** | <ul><li>The platform is available.</li><li>At least one verified guide exists (otherwise A1 applies).</li></ul> |
| **Postconditions** | <strong>On success:</strong><ul><li>A list of matching verified guides is displayed, sorted as chosen by the traveler.</li></ul><strong>On failure:</strong><ul><li>If nothing matches, a “no results” message is displayed with suggestions.</li></ul> |
| **Main Flow** | <ol><li>The traveler opens the guide search page.</li><li>The system displays the search form with a destination field and filters for date, language, specialty, price range, and rating.</li><li>The traveler chooses a destination and, optionally, applies one or more filters.</li><li>The system searches verified guides that match the destination and filters (typically in under 3 seconds).</li><li>The system displays the matching verified guides.</li><li>The traveler optionally sorts the results by rating, price, or number of completed tours.</li><li>The system reorders the results according to the selected sort option.</li><li>The traveler selects a guide from the results to arrange a tour (continues with UC-08).</li></ol> |
| **Alternative Flows** | <strong>A1 – No guide matches (at step 5):</strong> System shows a “no results” message with suggestions to relax filters. The traveler changes the filters; the flow resumes at step 3.<br><br><strong>A2 – Traveler changes filters or sort after viewing results:</strong> System runs the search again with the new criteria and updates the list. |
| **Exception Flows** | System shows an error message and lets the traveler retry the search. |
| **Business Rules / Notes** | <ul><li>Only guides who are “Verified” appear in results.</li><li>Sorting options: rating, price, number of completed tours.</li><li>Prices are shown in BDT (A-06).</li><li>Browsing and searching do not require a verified email/phone (see UC-01, A3).</li></ul> |

<div align="right"><a href="#contents">↑ Back to contents</a></div>

---

### UC-08 · Send Booking Request

| | |
|:---|:---|
| **Related Requirements** | FR-06; NFR-SAF-01, NFR-SAF-02, NFR-P-03, NFR-Q-03, NFR-Q-04 |
| **Primary Actor** | Traveler |
| **Secondary Actors** | Local Guide (notified); SMS / email service (external) |
| **Description** | A traveler selects dates, group size, meeting place, and notes and sends a booking request to a guide. |
| **Trigger** | The traveler chooses to book a guide from the search results. |
| **Preconditions** | <ul><li>The traveler is logged in and the email/phone is verified.</li><li>The selected guide is Verified.</li><li>Availability, rates, and maximum group size for the guide are recorded on the platform (A-07).</li></ul> |
| **Postconditions** | <strong>On success:</strong><ul><li>A booking is created with the status “Pending”.</li><li>The guide has been notified of the request.</li></ul><strong>On failure:</strong><ul><li>No booking is created.</li></ul> |
| **Main Flow** | <ol><li>The traveler selects a guide and chooses “Book”.</li><li>The system displays the booking form.</li><li>The traveler enters the dates, group size, meeting place, and notes.</li><li>The system checks that the guide is available on the dates and that the group size is within the guide’s limit.</li><li>The system displays a booking summary that includes the total price.</li><li>The traveler reviews the summary and confirms the request.</li><li>The system creates the booking with the status “Pending”.</li><li>The system notifies the guide of the new request and confirms to the traveler that the request was sent.</li></ol> |
| **Alternative Flows** | <strong>A1 – Dates unavailable or group too large (at step 4):</strong> System blocks the request and explains why. The traveler changes the dates or group size; the flow resumes at step 3.<br><br><strong>A2 – Traveler’s email/phone is not verified (at step 1):</strong> System blocks the request and asks the traveler to verify the email/phone first (UC-01, A3).<br><br><strong>A3 – First booking for this traveler (before step 2):</strong> System first displays safety guidance, which the traveler must view before proceeding (NFR-SAF-02).<br><br><strong>A4 – Traveler cancels before confirming (at step 6):</strong> No booking is created and the traveler returns to the search results. |
| **Exception Flows** | <strong>E1 – Notification cannot be sent to the guide (at step 8):</strong> The booking remains “Pending”; the failure is logged. The booking is still subject to the 24-hour expiry in UC-09.<br><br><strong>E2 – System error while saving the booking (at step 7):</strong> System shows an error message and creates no booking. The traveler may try again. |
| **Business Rules / Notes** | <ul><li>Booking requests can only be sent by verified travelers to verified guides.</li><li>The total price must be shown before the traveler confirms.</li><li>The group size must not exceed the guide’s maximum group size.</li><li>Prices are shown in BDT (A-06).</li></ul> |

<div align="right"><a href="#contents">↑ Back to contents</a></div>

---

### UC-09 · Accept or Decline Booking Request

| | |
|:---|:---|
| **Related Requirements** | FR-07; NFR-P-03, NFR-Q-03, NFR-Q-04, NFR-Q-08 |
| **Primary Actor** | Local Guide |
| **Secondary Actors** | Traveler (notified); SMS / email service (external) |
| **Description** | A guide responds to a pending booking request by accepting or declining it, which lets the guide control their schedule. If the guide does not respond in time, the request expires. |
| **Trigger** | The guide opens a pending booking request (for example, from the notification). |
| **Preconditions** | <ul><li>The guide is logged in and Verified.</li><li>A booking request with the status “Pending” exists for the guide.</li><li>The request is less than 24 hours old.</li></ul> |
| **Postconditions** | <strong>On success:</strong><ul><li>If accepted: the booking is “Confirmed”, and the traveler is notified and asked to pay.</li><li>If declined: the booking is “Declined”, the traveler is notified, and the dates stay open.</li><li>If not answered in 24 hours: the booking is “Expired” and the traveler is notified.</li></ul><strong>On failure:</strong><ul><li>The booking remains “Pending” until it is answered or expires.</li></ul> |
| **Main Flow** | <ol><li>The guide opens the list of pending booking requests.</li><li>The system displays the requests with dates, group size, meeting place, notes, and total price.</li><li>The guide selects a request and reviews its details.</li><li>The guide chooses “Accept”.</li><li>The system checks that the request is still pending and the dates are still free.</li><li>The system changes the booking status to “Confirmed”.</li><li>The system notifies the traveler of the acceptance and asks the traveler to pay.</li></ol> |
| **Alternative Flows** | <strong>A1 – Guide declines the request (at step 4):</strong> Guide chooses “Decline”. System sets the status to “Declined”, notifies the traveler, and keeps the dates open.<br><br><strong>A2 – No response within 24 hours (system-initiated):</strong> System sets the status to “Expired” automatically and notifies the traveler. The dates stay open. |
| **Exception Flows** | <strong>E1 – Request already expired or changed (at step 5):</strong> System tells the guide that the request can no longer be accepted and refreshes the list.<br><br><strong>E2 – Dates are no longer available, for example because they were confirmed for another booking (at step 5):</strong> System blocks the acceptance and tells the guide, to prevent double-booking (R-04).<br><br><strong>E3 – Notification cannot be sent to the traveler (at step 7):</strong> The status change is kept and the failure is logged. |
| **Business Rules / Notes** | <ul><li>A request must be answered within 24 hours or it expires automatically.</li><li>Declined and expired requests do not block the guide’s dates.</li><li>Payment collection is outside the scope of Version 1.0 (see Section 1.4 and 2.4 of the SRS); this use case only requests payment from the traveler.</li></ul> |

<div align="right"><a href="#contents">↑ Back to contents</a></div>

---

### UC-10 · Rate and Review a Guide

| | |
|:---|:---|
| **Related Requirements** | FR-08; NFR-SEC-03, NFR-Q-03, NFR-Q-04, NFR-Q-08 |
| **Primary Actor** | Traveler |
| **Secondary Actors** | None |
| **Description** | After a completed tour, a traveler gives the guide a 1–5 star rating and writes a review so that other travelers can make informed decisions. |
| **Trigger** | The traveler selectsWrite a review” for a completed booking. |
| **Preconditions** | <ul><li>The traveler is logged in.</li><li>The traveler has a booking with the status “Completed” with the guide.</li><li>The traveler has not yet reviewed this booking.</li></ul> |
| **Postconditions** | <strong>On success:</strong><ul><li>The rating and review are saved and linked to the booking and guide.</li><li>The review is shown on the guide’s reviews and is included in the guide’s average rating.</li></ul><strong>On failure:</strong><ul><li>No review is saved.</li></ul> |
| **Main Flow** | <ol><li>The traveler opens a completed booking and selects “Write a review”.</li><li>The system checks that the booking is “Completed” and has no review yet, then displays the review form.</li><li>The traveler selects a star rating from 1 to 5 and writes a review.</li><li>The traveler submits the review.</li><li>The system validates the rating and review text.</li><li>The system saves the review (one per booking) and recalculates the guide’s average rating.</li><li>The system confirms to the traveler that the review was published.</li></ol> |
| **Alternative Flows** | <strong>A1 – No completed booking with the guide (at step 2):</strong> System does not allow the review and explains that only travelers with a completed booking can review a guide.<br><br><strong>A2 – Booking already reviewed (at step 2):</strong> System does not allow another review, because only one review per booking is allowed.<br><br><strong>A3 – Rating or review text is missing (at step 5):</strong> System highlights the missing field and does not submit. The traveler completes the form; the flow resumes at step 3. |
| **Exception Flows** | System shows an error message and does not save the review. The traveler may try again. |
| **Business Rules / Notes** | <ul><li>Rating is 1–5 stars, with a written review.</li><li>One review per completed booking.</li><li>Only travelers with a completed booking can review (reduces fake reviews, R-05).</li><li>Reviews count towards the guide’s average rating.</li></ul> |

<div align="right"><a href="#contents">↑ Back to contents</a></div>

---

### UC-11 · Reply to a Review

| | |
|:---|:---|
| **Related Requirements** | FR-08; NFR-SEC-03, NFR-Q-03, NFR-Q-04, NFR-Q-08 |
| **Primary Actor** | Local Guide |
| **Secondary Actors** | None |
| **Description** | A guide posts one public reply to a review that a traveler left for them. |
| **Trigger** | The guide selectsReply” on a review. |
| **Preconditions** | <ul><li>The guide is logged in and Verified.</li><li>A review exists for one of the guide’s bookings.</li><li>The guide has not yet replied to that review.</li></ul> |
| **Postconditions** | <strong>On success:</strong><ul><li>The reply is saved and shown publicly with the review.</li><li>The review and rating are unchanged, and the guide’s average rating is unaffected by the reply.</li></ul><strong>On failure:</strong><ul><li>No reply is saved.</li></ul> |
| **Main Flow** | <ol><li>The guide opens the list of reviews received.</li><li>The system displays the reviews, indicating which have no reply.</li><li>The guide selects a review and chooses “Reply”.</li><li>The system displays the reply form.</li><li>The guide writes the reply and submits it.</li><li>The system validates that the reply is not empty and that no reply exists yet.</li><li>The system saves the reply and displays it publicly beneath the review.</li></ol> |
| **Alternative Flows** | <strong>A1 – Reply already exists (at step 3):</strong> System does not allow a second reply; the existing reply is shown.<br><br><strong>A2 – Reply text is empty (at step 6):</strong> System shows an error and does not submit. The guide enters text; the flow resumes at step 5. |
| **Exception Flows** | System shows an error message and does not save the reply. The guide may try again. |
| **Business Rules / Notes** | <ul><li>Only one public reply per review.</li><li>Only the guide who received the review may reply.</li><li>A reply does not change the rating.</li></ul> |

<div align="right"><a href="#contents">↑ Back to contents</a></div>

---

### UC-12 · View Role-Based Dashboard

| | |
|:---|:---|
| **Related Requirements** | FR-09: Role-Based Access Control |
| **Primary Actor** | Authenticated User |
| **Secondary Actors** | None |
| **Description** | The system displays a shared dashboard and conditionally shows actions and information based on the users role, staff status, and verified guide profile. |
| **Trigger** | The user opens. |
| **Preconditions** | <ul><li>The user has an account and is logged in.</li><li>The user has a role recorded by the system: Traveler, Guide, or Administrator.</li></ul> |
| **Postconditions** | <strong>On success:</strong> The dashboard is displayed with shared guide search and the options available to the user.<br><br><strong>On failure:</strong> An unauthenticated user is redirected to log in. |
| **Main Flow** | 1. The user opens <strong>Dashboard</strong>.<br>2. The system checks that the user is logged in.<br>3. The system displays the guide search panel and the user’s recent booking requests, if any.<br>4. The system checks whether the user has a verified guide profile.<br>5. If a verified guide profile exists, the system displays guide workspace options and relevant booking or review information.<br>6. If the user is staff or has the Administrator role, the system displays <strong>Review guide applications</strong>.<br>7. The user selects an available dashboard option. |
| **Alternative Flows** | <strong>A1 – Traveler account (at step 5):</strong> The dashboard shows <strong>Become a guide</strong> and the traveler’s recent booking requests, if any.<br><br><strong>A2 – Guide account without a verified profile (at step 5):</strong> Guide workspace options are not shown. The user can see the guide application option and status where applicable.<br><br><strong>A3 – Verified guide profile (at step 5):</strong> The dashboard shows <strong>Incoming requests</strong>, <strong>Manage tours</strong>, <strong>Manage availability</strong>, and <strong>Reviews</strong>, along with relevant pending request or unanswered review counts.<br><br><strong>A4 – Administrator or staff account (at step 6):</strong> The dashboard shows <strong>Review guide applications</strong>. |
| **Exception Flows** | <strong>E1 – User is not logged in (at step 2):</strong> The system redirects the user to the login page.<br><br><strong>E2 – Non-administrator tries to open the guide application review page:</strong> The system denies access and returns a not-found response. |
| **Business Rules / Notes** | • The dashboard is shared; it does not redirect users to separate role-specific dashboards.<br>• Guide workspace options require a verified guide profile.<br>• Administrator review access is checked by the server, not only hidden from the dashboard.<br>• Users whose email is unverified can explore guides, but booking requires email verification. |

<div align="right"><a href="#contents">↑ Back to contents</a></div>

---

## 5. Traceability Matrix

This table links each use case to the requirement it implements and to the risks from Section 1.5 of the SRS that it helps to reduce.

| Use Case | FR | Related NFRs | Risks Reduced |
|:---|:---|:---|:---|
| **UC-01 Register as a Traveler** | FR-01 | NFR-SEC-01, NFR-SEC-02, NFR-Q-03, NFR-Q-04, NFR-Q-08 | R-03 |
| **UC-02 Log In** | FR-02 | NFR-SEC-01, NFR-SEC-02, NFR-SEC-03, NFR-SEC-05, NFR-SEC-06 | R-02 |
| **UC-03 Log Out** | FR-02 | NFR-SEC-03, NFR-SEC-06 | R-02 |
| **UC-04 Reset Forgotten Password** | FR-02 | NFR-SEC-01, NFR-SEC-02, NFR-SEC-05, NFR-SEC-06 | R-02 |
| **UC-05 Apply as a Guide** | FR-03 | NFR-SEC-01, NFR-SEC-04, NFR-Q-03, NFR-Q-04, NFR-Q-08 | R-01, R-03 |
| **UC-06 Verify Guide Application** | FR-04 | NFR-SAF-01, NFR-SEC-03, NFR-SEC-04, NFR-SEC-06 | R-01, R-03 |
| **UC-07 Search and Filter Guides** | FR-05 | NFR-P-01, NFR-P-02, NFR-P-03, NFR-Q-04, NFR-Q-08 | R-06, R-07 |
| **UC-08 Send Booking Request** | FR-06 | NFR-SAF-01, NFR-SAF-02, NFR-P-03, NFR-Q-03, NFR-Q-04 | R-04, R-06, R-07 |
| **UC-09 Accept or Decline Booking Request** | FR-07 | NFR-P-03, NFR-Q-03, NFR-Q-04, NFR-Q-08 | R-04 |
| **UC-10 Rate and Review a Guide** | FR-08 | NFR-SEC-03, NFR-Q-03, NFR-Q-04, NFR-Q-08 | R-05 |
| **UC-11 Reply to a Review** | FR-08 | NFR-SEC-03, NFR-Q-03, NFR-Q-04, NFR-Q-08 | R-05 |
| **UC-12 View Role-Based Dashboard** | FR-09 | NFR-SEC-03 | R-02 |
