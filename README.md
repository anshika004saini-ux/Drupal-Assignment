# Assignment 4 – Drupal Webform and Security

A secure multi-step news tip submission system developed using Drupal 11 Webform, with conditional logic, private file uploads, computed elements, email notifications, submission management, and spam protection.

## 1. Project Overview

The objective of Assignment 4 was to implement a news tip submission workflow for the Drupal News Website.

The form allows website visitors to share news stories and supporting evidence with the editorial team.

The implementation uses Drupal Webform and contributed security modules, along with Lando Mailpit for local email testing.

## 2. Technology Stack

| Technology / Module | Purpose |
|---|---|
| Drupal 11 | Content management system |
| PHP 8.4 | Application runtime |
| MySQL 8.0 | Database |
| Lando | Local development environment |
| Composer 2 | Dependency management |
| Drush 13 | Drupal command-line administration |
| Webform 6.3.2 | Form creation and submission management |
| Webform UI | Webform administration |
| Webform Image Select | Image-based selection elements |
| Webform Submission Export/Import | Submission export and import |
| Honeypot 2.2.2 | Automated spam protection |
| CAPTCHA 2.0.12 | CAPTCHA integration |
| reCAPTCHA 3.6 | Google reCAPTCHA integration |
| Mailpit 1.29 | Local email testing |

## 3. Implemented Features

### 3.1 Multi-step Webform

A Webform named **Share Your Story** was created.

The form contains three steps:

1. Story Details
2. Evidence & Verification
3. Contributor Details

Previous and Next navigation is configured, followed by the final Submit action.

### 3.2 Form Elements

The form collects:
- Contributor Name
- Email Address
- Story Headline
- News Category
- Location
- Evidence Type
- Supporting Evidence
- Additional contributor information

Name and Email Address are required fields.

### 3.3 Conditional Logic

Conditional logic was configured to display relevant form elements based on visitor selections.

Evidence options include:
- Eyewitness
- Local Resident
- Official Source

### 3.4 Private File Upload

The form supports uploading supporting evidence.

Private file storage was configured outside the Drupal public webroot. The private file system path is configured through the local environment.

### 3.5 Computed Elements and Validation

A computed editorial summary was configured using Webform computed elements.

The summary uses submitted information such as:
- Story Headline
- News Category
- Location

Required-field and input validation were configured.

### 3.6 Email Notifications

Two email handlers were configured:

| Email Handler | Purpose |
|---|---|
| Editorial Team Notification | Notifies the editorial team about a new submission |
| Contributor Confirmation Email | Confirms submission to the contributor |

Dynamic Webform tokens are used to include submission information.

Lando Mailpit was integrated to test outgoing emails locally. Both email handlers were tested.

### 3.7 Submission Management and CSV Export

The implementation includes:
- Webform submission storage
- Submission management through Drupal administration
- Submission access permissions
- CSV export functionality

## 4. Spam Protection and Security

### 4.1 Honeypot

Honeypot was enabled to help prevent automated spam submissions.

Configured protection includes:
- Honeypot protection
- Time-based submission restriction
- Logging of blocked submissions

The minimum submission time restriction was configured to 5 seconds.

### 4.2 CAPTCHA and Google reCAPTCHA

CAPTCHA and reCAPTCHA modules were enabled.

Google reCAPTCHA v2 checkbox protection was configured for the submission form.

### 4.3 Private File Protection

Supporting evidence is stored through Drupal's private file system instead of public file storage.

This helps prevent direct public access to uploaded evidence.

## 5. Local Email Environment

Lando Mailpit was added to the local development environment.

Mailpit provides a local interface to inspect outgoing messages and was used to verify:
- Editorial Team Notification
- Contributor Confirmation Email

Mailpit is intended for local development and testing.

## 6. Configuration and Credential Management

Drupal configuration is maintained in:

```text
config/sync/
```

Environment-specific information is kept outside exported configuration:
- Local settings
- reCAPTCHA site key
- reCAPTCHA secret key
- Private file storage configuration
- Other local environment-specific settings

Sensitive credentials are not committed to Git. Local settings and private storage are excluded from version control.

## 7. Testing and Verification

| Feature | Verification |
|---|---|
| Multi-step wizard | Step navigation tested |
| Required fields | Required-field validation tested |
| Conditional logic | Conditional behaviour tested |
| File upload | Supporting evidence upload tested |
| Private storage | Private file storage configured and verified |
| Computed elements | Editorial summary configured |
| Email notifications | Both handlers tested using Mailpit |
| Submission management | Webform submissions reviewed |
| CSV export | Submission export functionality configured |
| Honeypot | Spam protection and time restriction tested |
| CAPTCHA | CAPTCHA and reCAPTCHA configuration tested |
| Configuration management | Configuration export and import commands verified |

## 8. Local Development Setup

### Prerequisites

- Docker Desktop
- WSL with Ubuntu or compatible terminal
- Git
- Lando

### Clone the Assignment 4 branch

```bash
git clone -b feature/drupal-assignment-4 https://github.com/anshika004saini-ux/Drupal-Assignment.git
cd Drupal-Assignment
```

### Start Lando

```bash
lando start
```

### Install dependencies

```bash
lando composer install
```

### Verify Drupal

```bash
lando drush status
```

### Configure the local environment

Before using the form in a fresh local environment:
- Configure the Drupal private file system path.
- Configure local settings.
- Add valid Google reCAPTCHA site and secret keys.
- Ensure the local Mailpit service is available.

Sensitive keys must be supplied locally and must not be committed to Git.

### Import Drupal configuration

For an existing Drupal installation:

```bash
lando drush cim -y
lando drush cr
```

For a fresh database, prepare the required local environment settings first:

```bash
lando drush site:install --existing-config -y
```

## 9. Configuration Management

Export configuration:

```bash
lando drush cex -y
```

Import configuration:

```bash
lando drush cim -y
```

Rebuild cache:

```bash
lando drush cr
```

Drupal configuration is version-controlled in `config/sync/`.

## 10. Git Workflow and Pull Request

Assignment 4 was developed on a dedicated feature branch:

```text
feature/drupal-assignment-4
```

After implementation and verification, Assignment 4 was submitted through a pull request and merged into the combined project branch.

**Assignment 4 Pull Request #3:**  
https://github.com/anshika004saini-ux/Drupal-Assignment/pull/3

**Assignment 4 Feature Branch:**  
https://github.com/anshika004saini-ux/Drupal-Assignment/tree/feature/drupal-assignment-4

**Combined Project Branch:**  
`feature/drupal-assignment-2-news-website`

**GitHub Repository:**  
https://github.com/anshika004saini-ux/Drupal-Assignment

## 11. AI Usage

AI was used as a learning assistant following the AI-0 Tutor approach.

Assistance included:
- Understanding Drupal Webform configuration.
- Learning multi-step form behaviour and conditional logic.
- Understanding computed elements and Webform tokens.
- Troubleshooting email handlers and Mailpit.
- Understanding private file storage.
- Learning Honeypot, CAPTCHA, and reCAPTCHA configuration.
- Troubleshooting Composer dependencies and Drupal configuration.

Implementation and configuration were performed through Drupal's administrative interface and project configuration.

## 12. Project Outcome

Assignment 4 demonstrates how Drupal Webform can be used to build a structured news tip submission workflow.

The implementation combines multi-step forms, conditional elements, private file uploads, computed summaries, email notifications, submission management, CSV export, and spam protection.

It also demonstrates local email testing, environment-specific credential management, and secure configuration practices within a Drupal 11 project.
