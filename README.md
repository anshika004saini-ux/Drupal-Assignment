# Drupal News Website – Assignments 1, 2, 3 & 4

A Drupal-based news website developed as part of the Drupal training assignments. The project covers Drupal installation, environment setup, content management, advanced Views, Webform implementation, and security configuration.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Assignment 1 – Drupal 11 Setup and Configuration](#assignment-1--drupal-11-setup-and-configuration)
3. [Assignment 2 – Drupal News Website](#assignment-2--drupal-news-website)
4. [Assignment 3 – Advanced Drupal Views](#assignment-3--advanced-drupal-views)
5. [Assignment 4 – Webform and Security](#assignment-4--webform-and-security)
6. [Security and Configuration Management](#security-and-configuration-management)
7. [Technology Stack](#technology-stack)
8. [Local Development Setup](#local-development-setup)
9. [Git Workflow](#git-workflow)
10. [AI Usage](#ai-usage)
11. [Project Outcome](#project-outcome)

---

## Project Overview

This project demonstrates progressive learning and implementation of Drupal through four assignments:

- **Assignment 1:** Drupal 11 installation, local environment setup, Git, Composer, Drush, and coding standards.
- **Assignment 2:** Development of a BBC News-inspired website using Drupal site-building features.
- **Assignment 3:** Advanced Drupal Views configuration, including filters, relationships, aggregation, AJAX, and REST export.
- **Assignment 4:** Multi-step Webform implementation, email handlers, private file uploads, submission management, and spam protection.

The project primarily uses Drupal's site-building and configuration capabilities.

---

## Assignment 1 – Drupal 11 Setup and Configuration

**Status: Completed**

### Scope and Requirements

| Scope / Requirements | Implementation |
|---|---|
| Install Drupal 11 using `composer create-project drupal/recommended-project` on Lando with the Drupal 11 recipe. | Drupal 11 installed and configured using Lando. |
| Initialise a Git repository with a Drupal-appropriate `.gitignore`, work on a feature branch, and raise a Pull Request. | Git repository initialised, feature branch created, and Pull Request #1 raised. |
| Add contributed modules through Composer, such as Admin Toolbar and Pathauto, and enable them using Drush. | Contributed modules installed and enabled. |
| Practise Drush commands: `cr`, `uli`, `cex`, `cim`, `cget`, `cset`, `watchdog:show`, and `updb`. | Drush commands practised for cache management, user login, configuration, watchdog logs, and database updates. |
| Configure PHPCS with Drupal and DrupalPractice coding standards and run it on a sample module. | PHPCS configured and used with the custom Hello World module. |
| Record three AI prompts used to understand Drupal concepts and document verification on Drupal.org. | AI learning and verification activities followed as part of the assignment. |

### Acceptance Criteria

- Fresh project clone and environment setup using Lando.
- Composer dependencies installed successfully.
- Configuration exported to `config/sync` and committed.
- README documents the setup process.
- PHPCS configured with Drupal and DrupalPractice standards and run on the sample module.
- AI prompts and verification details recorded in the training tracker.

### Topics Covered

Drupal Introduction, Local Environment Setup, Git, Composer, Drush, and Coding Standards.

### AI Guidance

**AI Level: AI-0 Tutor**

AI was used to understand Drupal concepts, commands, and errors. Setup scripts were not generated using AI. Commands and implementation details were verified during the assignment.

### Environment

- Drupal 11.4.13
- PHP 8.4.27
- Lando 3.26.9
- MySQL 8.0
- Drush 13.8.1
- Olivero – Default frontend theme
- Claro – Administration theme

---

## Assignment 2 – Drupal News Website

**Status: Completed**

Developed a BBC News-inspired website using Drupal content types, taxonomy, Paragraphs, Layout Builder, Views, and other site-building features.

### Content Architecture

**Content Type: News Article**

Configured fields:

- Article Body
- Article Summary
- Article Tags
- News Category
- Hero Image
- Reading Time
- Article Components

Created 30+ news articles for website content and testing.

**Taxonomy Categories**

- India
- World
- Business
- Technology
- Sports
- Entertainment

Additional tags were configured to organise and classify news articles.

**Paragraph Types**

- Text
- Image
- Quote
- Related News

### Homepage and Layout

Configured the homepage using Drupal Layout Builder and blocks.

Homepage sections include:

- Top Stories
- Latest News Carousel
- Latest News
- Most Read
- Featured News Videos
- Category-based news sections

### Views and Display Configuration

Configured Views for:

- Latest News
- Category-wise news listings
- Most Read articles
- Latest News Carousel
- Featured News Videos
- Related News
- RSS Feed

### Content Management

Configured the following Drupal features:

- Content Moderation workflow: Draft, In Review, Approved, Published, and Archived.
- Roles and permissions: Author, Reviewer, Editor, and Content Editor.
- View modes: Teaser, Card, Hero, Full, Category Compact, and Latest News.
- Responsive image styles and image formatting.
- Navigation menus and footer blocks.
- Search functionality and newsletter subscription.
- Pathauto and Metatag configuration.
- Superfish navigation.

---

## Assignment 3 – Advanced Drupal Views

**Status: Completed**

Implemented advanced Drupal Views functionality to organise, filter, display, and expose news content.

### Scope and Implementation

- Configured Page, Block, Attachment, and Feed displays.
- Implemented exposed filters and grouped filter options.
- Configured contextual filters with default values.
- Implemented sorting and pagination.
- Enabled AJAX for dynamic filtering.
- Configured aggregation to display published article counts by category.
- Used SQL query preview to inspect View queries.
- Configured REST export to expose news content through an API.

### Important Views and Endpoints

| Feature | Path / Configuration |
|---|---|
| Latest News | `/latest-news` |
| RSS Feed | `/rss.xml` |
| News REST API | `/api/news` |
| Category Article Statistics | Published article count by category |
| Most Read | Grouped news listings |
| Top Headlines | Attachment display |
| Related News | Contextual filtering |

### Topics Covered

Advanced Views configuration, relationships, aggregation, exposed filters, contextual filters, AJAX, pagination, sorting, REST export, and SQL query analysis.

---

## Assignment 4 – Webform and Security

**Status: Completed**

Implemented a multi-step Webform to allow contributors to submit news tips and supporting evidence.

### Webform: Share Your Story

Configured a three-step wizard:

1. Story Details
2. Evidence & Verification
3. Contributor Details

### Form Features

- Required contributor name and email fields.
- Story headline, category, and location fields.
- Evidence source options: Eyewitness, Local Resident, and Official Source.
- Conditional form elements based on contributor selections.
- Private file upload for supporting evidence.
- Computed Editorial Summary using Webform computed elements.
- Form validation and multi-step navigation.
- Previous, Next, and Submit page controls.

### Email Handlers

Configured two email handlers:

**1. Editorial Team Notification**
- Sends submitted news tip details to the editorial team.

**2. Contributor Confirmation Email**
- Sends a confirmation email to the contributor.

Both email handlers were tested locally using Lando Mailpit.

### Submission Management

- Configured Webform submission storage.
- Reviewed submitted form entries.
- Configured submission access permissions.
- Tested CSV submission export.

### Spam Protection and Security

Configured:

- Honeypot protection.
- Time restriction to prevent automated submissions.
- CAPTCHA module.
- Google reCAPTCHA v2 checkbox.
- Private file storage outside the public webroot.

---

## Security and Configuration Management

Security and environment-specific configuration were handled carefully throughout the project.

- Drupal configuration is maintained in `config/sync`.
- Local environment settings are excluded from Git.
- Private files and database backups are excluded from version control.
- Mailpit is used for local email testing.
- reCAPTCHA keys are maintained in local settings and are not committed to the repository.
- Composer security audit was executed and reported no security vulnerability advisories at the time of verification.
- Drush database update status was checked, and no pending database updates were reported at the time of verification.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Drupal 11 | Content management system |
| PHP 8.4 | Backend runtime |
| MySQL 8.0 | Database |
| Lando | Local development environment |
| Composer | Dependency management |
| Drush | Drupal command-line management |
| Drupal Views | Content listings and filtering |
| Webform | Multi-step forms and submissions |
| Paragraphs | Reusable content components |
| Layout Builder | Page layout configuration |
| Content Moderation | Editorial workflow |
| Honeypot | Spam protection |
| CAPTCHA / reCAPTCHA | Form security |
| Mailpit | Local email testing |
| Git and GitHub | Version control and collaboration |

---

## Local Development Setup

### Prerequisites

- Docker Desktop
- WSL Ubuntu or a compatible terminal
- Git
- Lando

### 1. Clone the Repository

```bash
git clone -b feature/drupal-assignment-2-news-website https://github.com/anshika004saini-ux/Drupal-Assignment.git
```

### 2. Navigate to the Project Directory

```bash
cd Drupal-Assignment
```

### 3. Start the Lando Environment

```bash
lando start
```

### 4. Install Composer Dependencies

```bash
lando composer install
```

### 5. Install Drupal or Import Configuration

For a fresh installation with the committed configuration:

```bash
lando drush site:install --existing-config -y
```

For an existing Drupal installation, import the configuration:

```bash
lando drush cim -y
```

### 6. Clear Drupal Cache

```bash
lando drush cr
```

### 7. Verify the Drupal Environment

```bash
lando drush status
```

### Local Website URL

https://drupal-news.lndo.site/

**Important:** Local environment-specific settings, private file storage, database configuration, and reCAPTCHA credentials may require separate local setup. Private credentials must not be committed to the repository.

---

## Git Workflow

The assignments were developed using separate feature branches and Pull Requests.

### Assignment 1

- Branch: `feature/drupal-assignment-1`
- [View Assignment 1 Pull Request #1](https://github.com/anshika004saini-ux/Drupal-Assignment/pull/1)

### Assignments 2 and 3

- Branch: `feature/drupal-assignment-2-news-website`
- [View Assignment 2 and 3 – Combined Project Branch](https://github.com/anshika004saini-ux/Drupal-Assignment/tree/feature/drupal-assignment-2-news-website)

### Assignment 4

- Branch: `feature/drupal-assignment-4`
- [View Assignment 4 Pull Request #3](https://github.com/anshika004saini-ux/Drupal-Assignment/pull/3)
- Assignment 4 changes were merged into the combined project branch.

### GitHub Repository

[Drupal-Assignment](https://github.com/anshika004saini-ux/Drupal-Assignment)

---

## AI Usage

The project followed the AI-0 Tutor approach wherever specified by the assignment guidelines.

AI assistance was used to:

- Understand Drupal concepts and site-building workflows.
- Understand Composer and Drush commands.
- Troubleshoot configuration and environment-related errors.
- Understand Drupal Views, contextual filters, relationships, and aggregation.
- Understand Webform wizard configuration, conditional logic, validation, and email handlers.
- Understand security configurations and local testing.

Implementation decisions and configuration were checked and tested in the Drupal environment.

No custom PHP, Twig template, CSS, or JavaScript files were developed for the site-building assignments. Drupal configuration and contributed modules were used to implement the required functionality.

---

## Project Outcome

Successfully completed four progressive Drupal assignments covering:

- Drupal 11 installation and environment configuration.
- Git, Composer, Drush, and coding standards.
- News website content architecture and site building.
- Advanced Drupal Views and REST API configuration.
- Multi-step Webform implementation.
- Email notifications and submission management.
- Private file storage and spam protection.
- Configuration management and security practices.

The project demonstrates practical experience with Drupal development, site building, configuration management, and local development workflows.
