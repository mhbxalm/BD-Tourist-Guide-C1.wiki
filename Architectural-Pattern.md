<div align="center">

# Architectural Pattern

### BD Tourist Guide

</div>

BD Tourist Guide uses Django’s **Model–Template–View (MTV)** architecture, which is Django’s implementation of an MVC-style web pattern. This architecture separates persistent data, request handling, and page presentation while keeping the workflow within one Django application. It fits the project’s server-rendered interface and supports the main visitor, traveler, guide, and administrator journeys without requiring a separate frontend API.

---

## Contents

1. [Pattern applied](#1-pattern-applied)
2. [Architecture at a glance](#2-architecture-at-a-glance)
3. [Rationale for this choice](#3-rationale-for-this-choice)
4. [Implementation in the project](#4-implementation-in-the-project)
   - [Routing and request handling](#routing-and-request-handling) · [Models and data ownership](#models-and-data-ownership) · [Forms and validation](#forms-and-validation) · [Views, authorization, and workflow](#views-authorization-and-workflow) · [Templates and presentation](#templates-and-presentation) · [Reusable service logic](#reusable-service-logic)
5. [Example request lifecycle](#5-example-request-lifecycle)
6. [Benefits and trade-offs](#6-benefits-and-trade-offs)
7. [Conclusion](#7-conclusion)

---

## 1. Pattern applied

In a conventional MVC description, the model owns data and domain state, the view coordinates application behavior, and the controller handles incoming requests. Django names its request-handling component a view: URL configuration routes the request to a view function, which may validate a Django form, query or update models, and return a rendered template or redirect. For this reason, the project is accurately described as Django MTV, with the same separation goal as MVC but Django-specific terminology.

| Django component | MVC-style role | BD Tourist Guide implementation |
|:---|:---|:---|
| **Model** | Model | `accounts/models.py` defines `User`, `GuideApplication`, `GuideAvailability`, `BookingRequest`, `GuideReview`, and `GuideDecisionLog`, including fields, relationships, status choices, and constraints. |
| **Template** | Presentation / View | `templates/` contains the shared page shell, homepage, dashboard, registration, search, booking, guide review, and administrator pages. |
| **View function** | Controller / application logic | `accounts/views.py` coordinates requests, authorization, forms, database operations, messages, and responses. |
| **URL dispatcher** | Request routing | `config/urls.py` and `accounts/urls.py` map paths to named views and Django auth views. |
| **Form and service** | Validation / reusable operation | `accounts/forms.py` validates user input; `accounts/services.py` contains booking-expiry logic reused by views and a management command. |

---

## 2. Architecture at a glance

| Layer | Flow and responsibility |
|:---|:---|
| **Browser** | User requests a public or account page, submits a form, or follows a link. |
| **URL routing** | Django resolves the URL and HTTP method to the matching view or built-in authentication view. |
| **View / form** | The view checks login and role or ownership rules, binds and validates forms, and runs workflow decisions. |
| **Model / service** | The view queries or changes relational records through Django’s ORM and calls reusable service logic when needed. |
| **Database** | SQLite is used by default during development; settings also support MySQL through environment variables. |
| **Template / response** | The view passes context to a Django template to produce HTML, or returns a redirect/file response. |

**Request cycle:**

```text
Browser → URL dispatcher → view → form/model/service → database → view → template or redirect → browser
```

---

## 3. Rationale for this choice

- The application is already built with Django, whose MTV structure provides routing, authentication, templates, ORM, forms, CSRF protection, sessions, messages, and administrative screens in one framework.
- The feature set is workflow-oriented and relational: guide applications, availability dates, booking requests, reviews, and approval decisions have clear entities and transitions that fit Django models and the ORM.
- Server-rendered Django templates support the current Bootstrap interface directly, reduce deployment complexity, and make forms and validation straightforward for a course project.
- Separating models, forms, views, services, URLs, and templates makes responsibilities easier to locate and review as features are added.
- Django’s authentication and permission foundation supports public browsing alongside authenticated traveler, verified-guide, and administrator actions.

---

## 4. Implementation in the project

### Routing and request handling

The root URL configuration exposes the home page, Django admin, and the namespaced accounts routes. The accounts URL module maps workflow paths such as registration, email verification, dashboard, profile editing, guide application, booking, availability, and reviews. Named routes are used in templates and redirects so links remain tied to URL configuration.

**`config/urls.py`**

```python
urlpatterns = [
    path("admin/", admin.site.urls),
    path("accounts/", include("accounts.urls")),
    path("", home, name="home"),
]
```

### Models and data ownership

The accounts app contains the domain schema. For example, `BookingRequest` relates a traveler to a guide application and stores requested dates, group size, status, and a price snapshot. `GuideReview` has a one-to-one relationship with a booking, which structurally limits each booking to one review. `GuideAvailability` enforces one record per guide and date. These relationships make ownership and lifecycle rules explicit in the database layer.

### Forms and validation

Django forms isolate submitted input from workflow code. `TravelerRegistrationForm` normalizes email and validates names and passwords; `GuideApplicationForm` checks fields and uploaded files; `GuideSearchForm` validates filters; `GuideBookingRequestForm` validates dates and group size; review and availability forms apply their own constraints. Views only proceed with valid form data.

### Views, authorization, and workflow

The views coordinate the user journey. Public pages use shared search context. The dashboard is login-protected and combines guide search with the current traveler’s recent bookings and any verified guide’s pending requests. Guide application review checks administrator access. Booking and guide-operation views verify the current user’s role, verification state, guide ownership, and booking state before changing records.

**Dashboard view, simplified from `accounts/views.py`**

```python
@login_required
def dashboard(request):
    context = guide_search_context(request)
    context["my_bookings"] = BookingRequest.objects.filter(
        traveler=request.user
    ).select_related("guide_application")[:5]
    return render(request, "accounts/dashboard.html", context)
```

### Templates and presentation

Templates render the HTML response using context prepared by views. The shared base template contains common navigation and site structure; feature templates extend it and display form fields, status messages, guide cards, and booking details. Bootstrap and static CSS handle responsive layout and styling. The template layer is kept focused on presentation rather than direct database access.

### Reusable service logic

Booking expiry is implemented in `accounts/services.py` rather than duplicated in individual pages. The service finds overdue pending requests, rechecks each candidate inside a transaction, changes status, and sends traveler notifications. Dashboard and booking pages can invoke the service, while a Django management command supports scheduled processing.

---

## 5. Example request lifecycle

A traveler submits a booking request through the guide page. The browser posts to a named accounts route with a CSRF token. Django resolves the URL to the booking view. The login check confirms an authenticated user; the view checks email verification and guide approval. `GuideBookingRequestForm` validates dates, group size, meeting place, and notes. The view checks availability and conflicting requests, calculates the price, and saves a `BookingRequest` through the ORM. Django then redirects to the booking detail page or displays validation errors in the booking template. The guide later accepts or declines through a protected POST action; the traveler receives a status notification.

---

## 6. Benefits and trade-offs

| Benefits | Trade-offs and design limits |
|:---|:---|
| Clear separation between data, request workflows, and HTML presentation. | As the application grows, a large `views.py` can become difficult to navigate; feature modules or class-based views may be introduced if responsibilities expand. |
| Django supplies security and web foundations such as authentication, sessions, CSRF protection, ORM, and form validation. | Server-rendered requests reload pages; highly interactive behavior may later require progressive JavaScript or a dedicated API. |
| Relational ORM models express ownership, uniqueness, and status relationships. | Comma-separated languages, destinations, and specialties are compact for the current scale but may need normalization for richer filtering. |
| A single Django application is easy to run and demonstrate locally. | The development console email backend, local SQLite database, and development settings need production configuration before public deployment. |

---

## 7. Conclusion

The project applies Django MTV consistently: models represent accounts and travel workflows; URL patterns route requests; views and forms enforce workflow rules; services hold reusable booking-expiry behavior; and templates render the user interface. This is a practical MVC-style architecture for the project’s current feature set, with a clear path to split modules further if the system grows.
