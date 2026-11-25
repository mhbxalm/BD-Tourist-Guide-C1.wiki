<div align="center">

# Source Code Documentation Tool

### BD Tourist Guide

</div>

**Author:** Md. Mahbub Alam (ID: 2221100)

This section describes how the BD Tourist Guide project uses **Sphinx** to turn its reStructuredText pages and Python docstrings into browsable HTML documentation. It records the installation steps, authoring conventions, a representative documented function, and screenshots of the generated output.

---

## Contents

1. [Tool and project setup](#1-tool-and-project-setup)
2. [Documentation format and conventions](#2-documentation-format-and-conventions)
3. [Sample source code and docstring](#3-sample-source-code-and-docstring)
4. [Generated documentation output](#4-generated-documentation-output)

---

## 1. Tool and project setup

Sphinx is the documentation generator used by the project. Sphinx Autodoc imports selected Django modules and includes their docstrings in the API reference. Napoleon formats Google-style docstrings, and Viewcode adds links from API entries to their source code. The Sphinx configuration sets the Django settings module and initializes Django so that model and application modules can be imported while the documentation is built.

Sphinx is listed in `requirements.txt` so teammates install the same documentation dependency with the project packages:

```text
Sphinx>=9.0,<10.0
```

### Installation and build steps

**1.** Open a terminal in the project root directory.

**2.** Create and activate a virtual environment, if one is not already active.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
sphinx-build -b html docs/source docs/build/html
```

**3.** Open `docs/build/html/index.html` in a web browser. Rebuild after changing an `.rst` page or a documented Python API.

---

## 2. Documentation format and conventions

**Narrative documentation.** Project guides are written as reStructuredText files (`.rst`) in `docs/source/`. Headings, paragraphs, lists, and code-block directives organize the content.

**Python docstrings.** Documented functions and classes use Google-style docstrings. `Args` describes parameters and `Returns` describes the result when applicable.

**Generated API reference.** The `.. autofunction::` and `.. autoclass::` directives in `api.rst` select the project APIs to include. Autodoc reads their docstrings from the source code.

**Keeping docs current.** When behavior changes, update the source docstring or `.rst` page and rebuild the HTML site. The `docs/build/` directory contains generated output and is excluded from Git.

---

## 3. Sample source code and docstring

The following excerpt is from `accounts/services.py`. It documents the booking expiry service, including its purpose, optional timestamp argument, and return value.

```python
def expire_pending_booking_requests(now=None):
    """Expire overdue pending bookings and notify each affected traveler once.

    The service rechecks every candidate under a database lock so a request that
    was answered concurrently is not overwritten. Email delivery happens after
    the database transactions complete.

    Args:
        now: Optional timezone-aware timestamp to use as the current time. The
            current Django time is used when this value is omitted.

    Returns:
        The number of booking requests changed to the expired state.
    """
    ...
```

The ellipsis marks the implementation omitted from this excerpt. When Sphinx builds `api.rst`, the generated API entry renders the docstring text as a summary, explanatory paragraph, parameter description, and return description.

### Sphinx directives used for the API entry

```rst
.. autofunction:: accounts.services.expire_pending_booking_requests
```

---

## 4. Generated documentation output

The screenshots below show the built Sphinx site. The home page links to the project guides and API reference. The API page demonstrates Sphinx rendering a Python docstring into readable reference documentation.

<div align="center">

<img src="images/sphinx-home-page.png" alt="Screenshot of the Sphinx documentation home page showing the BD Tourist Guide project guide and navigation." width="640">

*Figure 6.1. Sphinx-generated home page for the BD Tourist Guide documentation.*

</div>

### Generated API documentation

This API reference entry is generated from the source docstring shown in Section 6.3. It presents the callable signature, service summary, behavior notes, argument details, and return value.

<div align="center">

<img src="images/sphinx-api-reference.png" alt="Screenshot of the Sphinx Python API reference showing the booking expiry service and formatted parameter and return descriptions." width="640">

*Figure 6.2. Autodoc output for `expire_pending_booking_requests`.*

</div>
