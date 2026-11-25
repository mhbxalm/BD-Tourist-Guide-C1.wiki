<div align="center">

# Coding Standards and Guidelines

### BD Tourist Guide

</div>

This section defines the conventions used to keep the BD Tourist Guide code readable, consistent, and maintainable across its Python/Django backend and browser-facing templates, CSS, and JavaScript. The project identifies PEP 8, Black, and Ruff as its Python style and quality baseline. The linked coding-standard example provides a useful structure for naming, layout, comments, and tooling; its JavaScript-specific rules are adapted where appropriate rather than applied to Python.

---

## Contents

1. [Languages and enforcement approach](#1-languages-and-enforcement-approach)
2. [Python naming and structure](#2-python-naming-and-structure)
3. [Formatting and readable code](#3-formatting-and-readable-code)
4. [Imports, linting, and unused code](#4-imports-linting-and-unused-code)
5. [Functions, validation, and error handling](#5-functions-validation-and-error-handling)
6. [Documentation and comments](#6-documentation-and-comments)
7. [Django and data conventions](#7-django-and-data-conventions)
8. [HTML, templates, CSS, and JavaScript](#8-html-templates-css-and-javascript)
9. [Security and sensitive data](#9-security-and-sensitive-data)
10. [Review and quality workflow](#10-review-and-quality-workflow)

---

## 1. Languages and enforcement approach

| Area | Standard for this project | Tooling and current status |
|:---|:---|:---|
| **Python / Django** | PEP 8 conventions; Black formatting; Ruff linting; Django conventions for models, forms, views, URLs, and templates. | `requirements.txt` lists Black and Ruff. A repository-level `pyproject.toml` / Ruff configuration is not currently present, so limits and lint rules should be agreed and enforced consistently. |
| **JavaScript** | Use camelCase for variables and functions, PascalCase for constructor/class names, UPPER_SNAKE_CASE for constants, braces for control blocks, and semicolons. | Apply to small scripts in Django templates and any future static JavaScript. ESLint is not currently listed as a project dependency. |
| **HTML / Django templates** | Use semantic HTML, accessible labels, Django template escaping, CSRF tokens on forms, and keep presentation markup separate from view logic. | Django template engine and Bootstrap are used. Review templates manually or add an HTML/template linter if desired. |
| **CSS** | Use lowercase kebab-case for class names and custom properties; group related declarations and keep reusable design values in CSS custom properties. | Styles live in `static/css/site.css`; no CSS linter is currently configured. |

> **Tooling accuracy.** The dependencies confirm the intended Python formatter and linter are installed as project requirements, but their presence alone does not prove every file has been formatted or linted. Until configuration and routine checks are added, describe these as the team’s adopted standards and workflow rather than claiming automatic enforcement.

---

## 2. Python naming and structure

Follow PEP 8 naming conventions in Python. Use `snake_case` for functions, methods, variables, and module names; `PascalCase` for classes; and `UPPER_SNAKE_CASE` for module-level constants. Give functions action-oriented names and booleans clear predicates such as `is_verified` or `has_availability`. Keep Django responsibilities in their conventional modules: models for data, forms for validation, views for request coordination, and templates for rendering.

**✅ Preferred**

```python
def expire_pending_booking_requests(now=None):
    expiry_cutoff = now - timedelta(hours=24)


class GuideApplicationForm(forms.ModelForm):
    MAX_UPLOAD_SIZE = 5 * 1024 * 1024
```

**❌ Avoid**

```python
def ExpirePendingRequests(N):
  ExpiryCutoff = N - timedelta(hours=24)


class guideApplicationForm(forms.ModelForm):
    maxUploadSize = 5242880
```

> **Why it matters.** Consistent names make the role of a symbol easier to infer and match normal Python and Django code. The linked example uses camelCase for JavaScript; Python deliberately uses snake_case under PEP 8.

---

## 3. Formatting and readable code

- Use four spaces per indentation level in Python. Do not use tabs for Python indentation.
- Let Black apply a consistent Python layout. Black’s default target line length is 88 characters; wrap longer expressions with parentheses instead of manual backslash continuation.
- Use blank lines to separate imports, top-level definitions, and logical steps. End source files with a newline.
- Use spaces around operators and after commas. Use trailing commas in multiline collections and call arguments where they improve clean diffs.

**✅ Preferred**

```python
booking = BookingRequest.objects.filter(
    guide_application=guide,
    status=BookingRequest.Status.PENDING,
    created_at__lte=expiry_cutoff,
).first()
```

**❌ Avoid**

```python
booking=BookingRequest.objects.filter(guide_application=guide,status=BookingRequest.Status.PENDING,created_at__lte=expiry_cutoff).first()
```

---

## 4. Imports, linting, and unused code

- Group imports in this order: Python standard library, third-party packages, Django imports, then local project imports. Separate groups with a blank line.
- Remove unused imports, unreachable code, accidental debug output, and variables that are assigned but never used.
- Use Ruff to identify lint issues and keep its rules consistent with the supported Python version. Avoid suppressing a rule unless a short comment explains the specific reason.

**✅ Preferred**

```python
from datetime import timedelta

from django.db import transaction
from django.utils import timezone

from .models import BookingRequest
```

---

## 5. Functions, validation, and error handling

- Keep functions focused. Extract repeated business rules into a named helper or service rather than duplicating them across views.
- Validate untrusted input on the server with Django forms and model validators; browser-side checks may improve usability but do not replace server-side validation.
- Handle expected failures explicitly and show useful user-facing form errors. Do not expose stack traces, secrets, or private document paths to users.
- Use transactions when a workflow updates related records or relies on a consistent status transition. Use row locking where concurrent requests could conflict.

**Project example**

```python
def clean_first_name(self):
    first_name = self.cleaned_data["first_name"].strip()
    if not first_name:
        raise forms.ValidationError("Enter your first name.")
    return first_name
```

---

## 6. Documentation and comments

- Write docstrings for public functions, classes, and non-obvious business rules. State purpose, important inputs/outputs, and side effects where useful.
- Use comments to explain why a decision or workaround exists, not to restate what the next line already says. Keep comments accurate when behavior changes.
- For Python docstrings, use triple double quotes and concise imperative or descriptive phrasing. Use Django/PEP 257 conventions.

**✅ Preferred**

```python
def expire_pending_booking_requests(now=None):
    """Expire unanswered requests after 24 hours and notify travelers."""
    now = now or timezone.now()
    ...
```

---

## 7. Django and data conventions

- Use descriptive model and field names; represent status values with explicit choices rather than unexplained strings.
- Keep form validation in forms and reusable domain operations in service functions. Views should coordinate the request and response without becoming a second data layer.
- Create and commit migrations whenever model changes require schema changes. Do not edit an already-applied migration to change deployed data history.
- Use ORM querysets and parameterized ORM operations instead of constructing SQL from user input.
- Use named URL routes and Django’s `url` template tag/`reverse` functions instead of duplicating route strings in templates and Python.

---

## 8. HTML, templates, CSS, and JavaScript

- Use semantic HTML elements and connect each form label to its input. Preserve keyboard navigation and clear focus behavior.
- Keep Django autoescaping enabled for user-generated values. Do not mark user text safe unless it has been safely sanitized for the exact context.
- Include a CSRF token in each internal POST form. State-changing actions must not be triggered by a plain GET link.
- Use kebab-case for CSS classes and custom properties, as in `.destination-card` and `--forest`. Keep shared colors and repeated values centralized in `:root` when practical.
- In JavaScript, use camelCase for local variables/functions, `const` by default and `let` only when reassignment is needed, strict equality, braces for all conditional blocks, and semicolons.

**Template example**

```django
<form method="post">
  {% csrf_token %}
  <label for="{{ form.first_name.id_for_label }}">First name</label>
  {{ form.first_name }}
</form>
```

**JavaScript example**

```javascript
const searchButton = document.querySelector("[data-search]");

if (searchButton) {
  searchButton.addEventListener("click", () => {
    searchButton.classList.add("is-loading");
  });
}
```

---

## 9. Security and sensitive data

- Never commit passwords, private keys, secret keys, API credentials, or real user identity documents. Read deployment secrets from environment variables or a secret manager.
- Use Django’s password hashing and validation; never log submitted passwords or reset/verification tokens.
- Limit access to guide identity documents. Keep private uploads outside the public static directory and serve them only through permission-checked views.
- Use Django’s built-in CSRF protections and ORM parameterization. Escape output according to the destination context.

---

## 10. Review and quality workflow

Before committing a change, the developer should format and lint Python changes, check that forms and authorization rules are present for new workflows, review changed templates for accessibility and CSRF protection, and inspect the final diff for accidental data or debug code.

**Recommended commands**

```bash
black .
ruff check .
python manage.py check
python manage.py makemigrations --check --dry-run
```

> **Adoption note.** To make this workflow repeatable, add a `pyproject.toml` that sets the Python target, Black line length, Ruff lint rules, and excluded generated files; then run these checks before each merge or submission. The repository currently lists Black and Ruff in `requirements.txt` but does not yet contain that configuration.
