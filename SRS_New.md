<div align="center">

# BD Tourist Guide

### Software Requirements Specification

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
   - [1.1 Purpose](#11-purpose) · [1.2 Intended Audience](#12-intended-audience) · [1.3 Intended Use](#13-intended-use) · [1.4 Product Scope](#14-product-scope) · [1.5 Risk Definitions](#15-risk-definitions)
2. [Overall Description](#2-overall-description)
   - [2.1 User Classes and Characteristics](#21-user-classes-and-characteristics) · [2.2 User Needs](#22-user-needs) · [2.3 Operating Environment](#23-operating-environment) · [2.4 Constraints](#24-constraints) · [2.5 Assumptions](#25-assumptions)
3. [Requirements](#3-requirements)
   - [3.1 Functional Requirements](#31-functional-requirements) · [3.2 Non-Functional Requirements](#32-non-functional-requirements)
4. [Appendix A: Definitions, Acronyms and Abbreviations](#appendix-a)

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) explains what the BD Tourist Guide platform will do and how it should work. It describes the functional and non-functional requirements of Version 1.0. This helps the development, testing, and maintenance teams follow the same plan while working on the system.

Tourism is an important and growing part of Bangladesh. However, both local and foreign tourists often face problems when looking for trusted and experienced guides in places like Cox’s Bazar, Sylhet, Bandarban, the Sundarbans, and Old Dhaka. On the other hand, guides also find it difficult to reach tourists. The BD Tourist Guide platform aims to solve these problems by connecting tourists with reliable guides through one platform.

This version of the SRS specifies eight core user-facing features: traveler registration; login, logout, and password reset; guide application and verification; guide search and filtering; booking requests and guide responses; and reviews and ratings. It also specifies role-based access control for travelers, guides, and administrators.

### 1.2 Intended Audience

| Audience | How they relate to this document |
|:---|:---|
| **Developers** | Implement the features described in Section 3 and respect the constraints in Section 2.4. |
| **QA / Testers** | Derive test cases directly from the Confirmation (acceptance) criteria of each user story and from the non-functional requirements. |
| **Project Manager** | Plan scope, schedule, and review progress against the listed requirements. |
| **Operations / DevOps** | Use the operating environment, availability, backup, and security requirements to plan deployment and monitoring. |
| **Maintenance Team** | Understand system intent before fixing defects or retiring and adding features. |
| **Business Stakeholders** (Management, Sales, Marketing) | Understand product scope, benefits, and goals without needing technical detail. |

### 1.3 Intended Use

This document serves as the main guide for the entire project. It will be used in the following ways:

- It will be the main reference for making decisions about system design, development, and testing.
- It will help the development team and stakeholders stay on the same page. Any changes to the requirements must follow the change process, and the SRS must be updated with a new version.
- It will be used as a reference when deciding whether a feature should be added, changed, or removed from the platform.

### 1.4 Product Scope

**Product Description:** BD Tourist Guide is a web platform where tourists can find, compare, book, and pay verified local guides from different parts of Bangladesh. Local guides can create their own profiles, manage their available time, and earn money by providing their services.

**Why It Is Being Built:** At present, tourists often find guides through personal recommendations, social media groups, or hotels. These methods do not always ensure that the guides are trustworthy. Tourists may also face problems with unclear prices and have no proper support if something goes wrong. This platform aims to make finding and booking guides easier and safer.

**Who It Is For:** The platform is mainly designed for local and foreign tourists, local tour guides, and the administrators who manage the system.

**Benefits, objectives, and goals:**

| Stakeholder | Goal |
|:---|:---|
| **Travelers** | Find trusted, verified guides quickly; see transparent prices and genuine reviews; send booking requests easily. |
| **Local guides** | Gain visibility and steady bookings; control which booking requests to accept; build a reputation through reviews. |
| **Platform owner / business** | Grow a trusted marketplace; earn a commission on completed bookings; promote tourism and local employment in Bangladesh. |

**In Scope (Version 1.0):** user accounts (registration, login, logout, and password reset); role-based access for travelers, guides, and administrators; role-appropriate dashboards; guide application and verification; searching and filtering guides; booking requests and the guide’s response; and reviews and ratings.

**Out of Scope (Version 1.0):** The first version will not include mobile apps, hotel or flight booking, online payments with held funds and payouts to guides, in-platform messaging, transport booking, live GPS tracking of guides, reporting and emergency help features, or an AI trip planner. It will also not support multi-currency payments for foreign cards beyond the features provided by the selected payment gateway. Destination pages, guide profile pages, booking cancellation and refunds, notification preferences, and general administrator tools for managing users and site content beyond guide-application review are not specified in this version of the document.

### 1.5 Risk Definitions

The platform brings strangers together and handles personal documents, so the main risks are defined here. Each risk is linked to the requirements that reduce it.

| ID | Risk | Potential impact | Mitigating requirements |
|:---:|:---|:---|:---|
| **R-01** | A fake or unqualified guide is listed on the platform. | Travelers are scammed or receive poor service; the platform loses trust. | FR-03, FR-04, FR-08, NFR-SAF-01 |
| **R-02** | An account is taken over or attacked by repeated password guessing. | Stolen accounts; misuse of bookings and reviews. | FR-02, NFR-SEC-02, NFR-SEC-03, NFR-SEC-05 |
| **R-03** | Personal data, especially ID documents, is leaked. | Identity theft; privacy violation; legal penalty. | FR-01, FR-03, NFR-SEC-01, NFR-SEC-04 |
| **R-04** | A booking request is double-booked or left unanswered. | Guide and traveler plans clash; travelers are left waiting. | FR-06, FR-07 |
| **R-05** | Fake or abusive reviews are posted. | Misleading ratings; unfair harm to guides. | FR-08 |
| **R-06** | The platform is slow or unavailable in peak travel seasons. | Lost bookings; poor user experience. | FR-05, NFR-P-01, NFR-P-03, NFR-Q-01 |
| **R-07** | Slow networks or low-end phones make the site hard to use. | Users cannot finish registering, searching, or booking. | NFR-P-01, NFR-Q-04 |

---

## 2. Overall Description

### 2.1 User Classes and Characteristics

| User class | Characteristics | Typical use |
|:---|:---|:---|
| **Traveler** (primary) | Domestic or international tourist; varied technical skill; usually on a smartphone; may speak Bangla, English, or both; may be in a group or travelling with family. | Registers, logs in, searches for guides, sends booking requests, writes reviews. |
| **Local Guide** (primary) | A local resident with knowledge of a tourist area. A guide applicant must be approved before using verified-guide management functions. | Applies to join, logs in, and, after verification, manages availability, responds to booking requests, manages tours, and replies to reviews. |
| **Administrator** (secondary) | Trusted platform staff with administrator access. | Reviews guide applications and supporting documents and approves or rejects applications. |

### 2.2 User Needs

#### Traveler needs

- Confidence that a guide is real, verified, and experienced in the specific destination.
- Clear pricing, language options, and tour specialties (history, nature, food, adventure, photography).
- A simple way to request a booking and a clear answer from the guide.
- Honest reviews from past travelers.

#### Guide needs

- A simple way to apply and be verified so that the profile can be listed.
- Control over which booking requests to accept.
- A fair way to build a reputation and to reply to reviews.
- A simple interface that works well on a phone and in Bangla.

#### Administrator and business needs

- Tools to check guide documents and verify guides quickly.
- A trusted marketplace that attracts both travelers and guides.

### 2.3 Operating Environment

| Aspect | Description |
|:---|:---|
| **Client** | Modern web browsers: current and previous major versions of Chrome, Edge, Firefox, and Safari; responsive from 360 px wide mobile screens up to desktop. |
| **Server** | Cloud-hosted Linux server environment with a relational database. The technology stack (a JavaScript or Python web framework with MySQL) is indicative and will be finalized in the design phase. |
| **SMS / Email services (external)** | Third-party providers for OTP codes, password reset links, and booking notifications. |
| **File storage** | Secure object storage for profile photos and verification documents. |
| **Network** | Must remain usable on 3G/4G mobile connections typical in tourist regions. |

### 2.4 Constraints

- **Regulatory:** The system must follow the relevant laws of Bangladesh related to e-commerce, digital payments, data protection, and tourism. It must also follow any rules for guide licenses.
- **Payments:** The platform can only use payment gateways that are allowed to operate in Bangladesh. This version will not implement the payment gateway.
- **Language:** The platform must support both English and Bangla, including Bangla Unicode text.
- **Budget and Schedule:** A small team will develop the project within one academic term. So, the team must focus on the most important features first.
- **Device and Network:** The platform must work on low-end smartphones and remain usable even when the mobile network is slow or unstable.
- **Third-Party Services:** SMS and email features will depend on external services. Their availability and costs may affect the platform.
- **Browser-Only:** Version 1.0 will be a web application. It will not include a separate mobile app.

### 2.5 Assumptions

The requirements in this SRS rely on the following assumptions. If any proves false, the affected requirements must be reviewed.

| Serial | Assumption |
|:---:|:---|
| **A-01** | Travelers and guides have internet access and a smartphone or computer with a modern browser. |
| **A-02** | Guides hold a valid National ID (or passport) and can supply it for verification; a tourism license or certificate is optional but increases trust. |
| **A-03** | Enough guides will join in launch destinations to make the marketplace useful. |
| **A-04** | The platform administrators are available to review guide applications within 48 hours. |
| **A-05** | Third-party SMS and email services deliver messages reliably. |
| **A-06** | Bangladeshi Taka (BDT) is the primary currency for all prices shown. |
| **A-07** | Each verified guide’s availability, rates, and maximum group size are recorded on the platform so that booking requests can be checked against them. |

---

## 3. Requirements

### 3.1 Functional Requirements

#### FR-01 · Traveler Registration

| | |
|:---|:---|
| **User Story** | As a **traveler**, I want to register with my email or phone number and a password, so that I can book guides and manage my trips. |
| **Confirmation** | <ul><li>Given a valid, unused email/phone and a password of at least 8 characters with a letter and a number, when I submit the form, then an account is created and a verification link or OTP is sent.</li><li>Given an email/phone already in use, when I submit, then I see an error and no duplicate account is created.</li><li>Until my email/phone is verified, I can browse but cannot send a booking request.</li></ul> |

#### FR-02 · Login, Logout and Password Reset

| | |
|:---|:---|
| **User Story** | As a **registered user**, I want to log in, log out, and reset a forgotten password, so that I can securely access my account at any time. |
| **Confirmation** | <ul><li>Given correct credentials, when I log in, then I am taken to my dashboard according to my role (traveler, guide, or admin).</li><li>Given 5 consecutive failed attempts, then the account is temporarily locked for 15 minutes.</li><li>Given I request a password reset, then a single-use link valid for 30 minutes is sent to my verified email/phone.</li></ul> |

#### FR-03 · Guide Application

| | |
|:---|:---|
| **User Story** | As a **local guide**, I want to apply to join by submitting my profile, ID document, photo, languages, and areas I cover, so that I can be verified and listed on the platform. |
| **Confirmation** | <ul><li>Given all mandatory fields and a document (JPG, PNG, or PDF up to 5 MB), when I submit, then my application status becomes “Pending Review”.</li><li>Given missing or invalid fields, then the form highlights each error and does not submit.</li><li>While pending or rejected, my profile is not visible in public search.</li></ul> |

#### FR-04 · Verify Guides

| | |
|:---|:---|
| **User Story** | As a **administrator**, I want to review guide applications and documents and approve or reject them, so that only genuine guides appear on the platform. |
| **Confirmation** | <ul><li>Given a pending application, when I approve it, then the guide receives a “Verified” badge and becomes publicly visible.</li><li>When I reject it, then a reason is recorded and sent to the applicant, who may reapply.</li><li>Every decision is logged with the administrator’s name and time.</li></ul> |

#### FR-05 · Search and Filter Guides

| | |
|:---|:---|
| **User Story** | As a **traveler**, I want to search guides by destination, date, language, specialty, price range, and rating, so that I can quickly find a guide that fits my trip. |
| **Confirmation** | <ul><li>Given I choose a destination and apply filters, then only matching verified guides are listed.</li><li>Results can be sorted by rating, price, or number of completed tours.</li><li>Given no guide matches, then a “no results” message with suggestions to relax filters is shown.</li><li>Typical searches return results in under 3 seconds.</li></ul> |

#### FR-06 · Send Booking Request

| | |
|:---|:---|
| **User Story** | As a **traveler**, I want to select dates, group size, meeting place, and notes and send a booking request to a guide, so that I can arrange a tour. |
| **Confirmation** | <ul><li>Given the guide is available on the selected dates and my group size is within the guide’s limit, when I submit, then a booking is created with status “Pending” and the guide is notified.</li><li>Given the dates are unavailable or the group is too large, then the system blocks the request and explains why.</li><li>The booking summary displays the total price before I confirm.</li></ul> |

#### FR-07 · Accept or Decline Booking

| | |
|:---|:---|
| **User Story** | As a **guide**, I want to accept or decline a booking request, so that I control my schedule. |
| **Confirmation** | <ul><li>Given a pending request, when I accept, then the traveler is notified and asked to pay.</li><li>Given I decline, then the traveler is notified and the dates stay open.</li><li>Given no response within 24 hours, then the request expires automatically and the traveler is notified.</li></ul> |

#### FR-08 · Reviews and Ratings

| | |
|:---|:---|
| **User Story** | As a **traveler**, I want to rate and review a guide after a completed tour, so that other travelers can make informed decisions. |
| **Confirmation** | <ul><li>Given a completed booking, then I can submit a 1–5 star rating and a written review, once per booking.</li><li>Given no completed booking, then I cannot review that guide.</li><li>The guide can post one public reply; reviews are included in the guide’s average rating.</li></ul> |

#### FR-09 · Role-Based Access Control

| | |
|:---|:---|
| **User Story** | As a platform user, I want access to depend on my account role and guide-verification status, so that I can use the functions intended for me and protected functions remain restricted. |
| **Confirmation** | <ul><li>Given a new traveler registers, then the system assigns the Traveler role by default.</li><li>Given an authenticated user submits a guide application, then the account is assigned the Guide role and the application is marked Pending Review; verified-guide management functions remain unavailable until approval.</li><li>Given a user opens the dashboard, then the system displays actions appropriate to the user’s role and guide-verification status.</li><li>Given a user requests a protected guide or administrator page directly, then the system allows access only if the user has the required verified-guide or administrator permissions.</li></ul> |

### 3.2 Non-Functional Requirements

Non-functional requirements describe how well the system must perform and how it must be protected.

#### 3.2.1 Performance

| ID | Requirement |
|:---|:---|
| **NFR-P-01** | Pages shall load quickly on typical mobile connections. |
| **NFR-P-02** | Search results shall be returned promptly. |
| **NFR-P-03** | The system shall support peak-season traffic (e.g., holidays and Eid). |

#### 3.2.2 Safety

| ID | Requirement |
|:---|:---|
| **NFR-SAF-01** | Only guides approved by an administrator shall be bookable. |
| **NFR-SAF-02** | The platform shall display safety guidance to travelers before the first booking. |

#### 3.2.3 Security

| ID | Requirement |
|:---|:---|
| **NFR-SEC-01** | All traffic shall be encrypted in transit. |
| **NFR-SEC-02** | Passwords shall be stored securely. |
| **NFR-SEC-03** | The system shall enforce permissions according to the user’s role and guide-verification status. |
| **NFR-SEC-04** | Verification documents shall be protected. |
| **NFR-SEC-05** | The system shall resist common web attacks. |
| **NFR-SEC-06** | Security-relevant actions shall be auditable. |

#### 3.2.4 Quality

| ID | Requirement |
|:---|:---|
| **NFR-Q-01** | Availability: the platform shall be reliably accessible. |
| **NFR-Q-02** | Reliability and recovery: data shall not be lost. |
| **NFR-Q-03** | Usability: new users shall be able to complete core tasks without training. |
| **NFR-Q-04** | Compatibility and responsiveness: the platform shall work across devices. |
| **NFR-Q-05** | Accessibility: content shall be readable and operable by all users. |
| **NFR-Q-06** | Maintainability: the code shall be easy to modify and test. |
| **NFR-Q-07** | Scalability: the system shall grow with demand. |
| **NFR-Q-08** | Localization: the platform shall fully support English and Bangla. |

---

<a id="appendix-a"></a>

## Appendix A

### Definitions, Acronyms and Abbreviations

| Term | Definition |
|:---|:---|
| **SRS** | Software Requirements Specification. |
| **Traveler** | A registered user who searches for and books guides. |
| **Guide** | A local resident who offers guiding services on the platform; “verified” means approved by an administrator. |
| **Administrator** | Platform staff who review guide applications and manage the platform. |
| **Guide application** | A guide’s request to join the platform, which has the status Pending Review, Verified, or Rejected. |
| **Booking** | A request by a traveler for a guide’s service on specific dates, which moves through Pending, Confirmed, Declined, Expired, or Completed. |
| **Commission** | Percentage of each completed booking retained by the platform. |
| **User story** | A short requirement in the form “As a &lt;role&gt;, I want &lt;goal&gt;, so that &lt;benefit&gt;.” |
| **Confirmation** | The acceptance criteria that confirm a user story is correctly implemented. |
| **OTP** | One-Time Password sent by SMS or email. |
| **NID** | National ID card issued in Bangladesh. |
| **BDT** | Bangladeshi Taka. |
| **TLS / HTTPS** | Protocols that encrypt communication between browser and server. |
| **OWASP Top 10** | A list of the most critical web application security risks. |
| **WCAG** | Web Content Accessibility Guidelines. |
| **Role** | An account category (Traveler, Guide, or Administrator) used to determine which system functions a user may access. |
| **Role-based access control (RBAC)** | A method of restricting system functions according to a user’s assigned role and, for guide functions, verification status. |
