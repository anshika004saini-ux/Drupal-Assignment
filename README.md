# Drupal News Website – Assignments 2 & 3

A BBC News-inspired website developed using Drupal 11 as part of the Drupal training assignments. The project demonstrates Drupal content architecture, site building, editorial workflows, advanced Views configuration, content filtering, aggregation, AJAX, and REST API integration.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Assignment 2 – Drupal News Website](#assignment-2--drupal-news-website)
3. [Assignment 3 – Advanced Drupal Views](#assignment-3--advanced-drupal-views)
4. [Technology Stack](#technology-stack)
5. [Local Development Setup](#local-development-setup)
6. [Configuration Management](#configuration-management)
7. [Git Workflow](#git-workflow)
8. [AI Usage](#ai-usage)
9. [Project Outcome](#project-outcome)

---

## Project Overview

This project focuses on developing a news website using Drupal 11 site-building and configuration capabilities.

The implementation is divided into two assignments:

- **Assignment 2:** Development of a BBC News-inspired website using content types, taxonomy, Paragraphs, Layout Builder, Views, menus, blocks, and editorial workflows.
- **Assignment 3:** Advanced Drupal Views configuration, including exposed filters, contextual filters, relationships, aggregation, AJAX, pagination, sorting, and REST export.

The website provides structured news content, category-based listings, editorial management, and different ways to display and access news articles.

---

## Assignment 2 – Drupal News Website

**Status: Completed**

Developed a BBC News-inspired website using Drupal content types, taxonomy, Paragraphs, Layout Builder, Views, and contributed modules.

### 2.1 Content Architecture

**Content Type: News Article**

Configured the following fields:

- Article Body
- Article Summary
- Article Tags
- News Category
- Hero Image
- Reading Time
- Article Components

Created more than 30 news articles for website content and testing.

**Taxonomy Categories**

Configured the following news categories:

- India
- World
- Business
- Technology
- Sports
- Entertainment

Additional taxonomy tags were configured to organise and classify news articles.

**Paragraph Types**

Created reusable Paragraph types:

- Text
- Image
- Quote
- Related News

### 2.2 Homepage and Layout

Configured the homepage using Drupal Layout Builder and blocks.

Homepage sections include:

- Top Stories
- Latest News Carousel
- Latest News
- Most Read
- Featured News Videos
- Category-based news sections

### 2.3 Views and Display Configuration

Configured Drupal Views to display and organise news content:

- Latest News
- Category-wise news listings
- Most Read articles
- Latest News Carousel
- Featured News Videos
- Related News
- RSS Feed

### 2.4 Content Management and Editorial Workflow

Configured Drupal content management features:

- Content Moderation workflow: Draft, In Review, Approved, Published, and Archived.
- Roles and permissions: Author, Reviewer, Editor, and Content Editor.
- View modes: Teaser, Card, Hero, Full Content, Category Compact, and Latest News.
- Responsive image styles and image formatting.
- Navigation menus and footer blocks.
- Search functionality and newsletter subscription.
- Pathauto and Metatag configuration.
- Superfish navigation.

---

## Assignment 3 – Advanced Drupal Views

**Status: Completed**

Implemented advanced Drupal Views functionality to organise, filter, display, and expose news content.

### 3.1 Scope and Implementation

- Configured Page, Block, Attachment, and Feed displays.
- Implemented exposed filters and grouped filter options.
- Configured contextual filters with default values.
- Implemented sorting and pagination.
- Enabled AJAX for dynamic filtering.
- Configured relationships between content and taxonomy.
- Implemented aggregation to display published article counts by category.
- Used SQL query preview to inspect View queries.
- Configured REST export to expose news content through an API.

### 3.2 Important Views and Endpoints

| Feature | Path / Configuration |
|---|---|
| Latest News | `/latest-news` |
| RSS Feed | `/rss.xml` |
| News REST API | `/api/news` |
| Category Article Statistics | Published article count by category |
| Most Read | Grouped news listings |
| Top Headlines | Attachment display |
| Related News | Contextual filtering |
| Latest News Block | Block display |

### 3.3 Advanced Views Concepts

The assignment covered:

- View displays and display configuration.
- Exposed and grouped filters.
- Contextual filters and default values.
- Relationships and aggregation.
- Sorting and pagination.
- AJAX-based filtering.
- SQL query analysis.
- REST export configuration.

---

## Technology Stack

| Technology / Module | Purpose |
|---|---|
| Drupal 11 | Content management system |
| PHP 8.4 | Backend runtime |
| MySQL 8.0 | Database |
| Lando | Local development environment |
| Composer 2 | Dependency management |
| Drush 13 | Drupal command-line administration |
| Drupal Views | Content listings, filtering, and display |
| Paragraphs | Reusable content components |
| Layout Builder | Page layout configuration |
| Content Moderation | Editorial workflow |
| Pathauto | Automatic URL alias generation |
| Token | Dynamic token support |
| Admin Toolbar | Improved administration navigation |
| Superfish | Navigation menus |
| Metatag | Metadata management |
| Git and GitHub | Version control and collaboration |

---

## Local Development Setup

### Prerequisites

- Docker Desktop
- WSL with Ubuntu or a compatible terminal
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

For an existing Drupal installation:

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

**Note:** Local environment-specific settings and database configuration may require separate setup when using a fresh environment.

---

## Configuration Management

Drupal configuration is maintained in the `config/sync/` directory.

The following Drush commands were used for configuration management.

**Export configuration:**

```bash
lando drush cex -y
```

**Import configuration:**

```bash
lando drush cim -y
```

**Rebuild cache:**

```bash
lando drush cr
```

Configuration changes were exported and version-controlled through Git.

---

## Git Workflow

The assignments were developed using dedicated feature branches and GitHub Pull Requests.

### Assignments 2 and 3

- **Branch:** `feature/drupal-assignment-2-news-website`
- **Project:** Drupal News Website and Advanced Views
- [View Assignments 2 and 3 – Project Branch](https://github.com/anshika004saini-ux/Drupal-Assignment/tree/feature/drupal-assignment-2-news-website)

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
- Understand AJAX, pagination, sorting, and REST export configuration.

Implementation decisions and configuration were checked and tested in the Drupal environment.

No custom PHP, Twig template, CSS, or JavaScript files were developed for the site-building assignments. Drupal configuration and contributed modules were used to implement the required functionality.

---

## Project Outcome

Successfully completed Assignments 2 and 3, covering:

- Drupal 11 news website development.
- Content types, fields, taxonomy, and Paragraphs.
- Layout Builder and homepage configuration.
- Editorial roles and content moderation workflows.
- Drupal Views and multiple display types.
- Exposed and contextual filters.
- Relationships and aggregation.
- AJAX, pagination, and sorting.
- RSS feed and REST API configuration.
- Configuration management using Drush and Git.

The project demonstrates practical experience with Drupal site building, content architecture, editorial workflows, advanced Views, and configuration management.
