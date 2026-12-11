# Drupal News Website – Assignment 2

A BBC-inspired news website built with **Drupal 11**, using Drupal site-building capabilities and contributed modules. The project demonstrates dynamic news listings, taxonomy-based categorisation, editorial workflows, responsive media, reusable content components, and newsletter subscriptions.

## 1. Project Overview

The objective of this assignment was to build a news website using Drupal site-building features only.

The website includes a structured homepage, category-based news pages, article detail pages, editorial moderation, media management, a Views-based carousel, RSS feed, search functionality, and a newsletter subscription form.

**Development approach:** No custom PHP, Twig, CSS, or JavaScript was written for the website.

## 2. Reference Website

**Reference:** BBC News
**URL:** https://www.bbc.com/news

The BBC website was selected as the design reference because of its structured news presentation, category navigation, featured stories, and editorial layout.

This project is an educational implementation inspired by the reference website and is not an exact reproduction.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Drupal 11 | Content management system |
| PHP 8.4 | Application runtime |
| MySQL 8.0 | Database |
| Lando | Local development environment |
| Composer 2 | Dependency management |
| Drush 13 | Drupal command-line administration |
| Git and GitHub | Version control |
| Views | Dynamic content listings |
| Layout Builder | Homepage layout |
| Webform | Newsletter subscription |
| Paragraphs | Reusable article components |
| Media Library | Media management |
| Content Moderation | Editorial workflow |

## 4. Implemented Features

### 4.1 Homepage and Layout Builder

The homepage was created using a Basic Page and configured with Drupal Layout Builder.

Homepage sections include:

- Top Stories
- Latest News Carousel
- Latest News
- Most Read News
- Featured News Videos
- Category-based news sections
- Footer navigation and information

Reusable Views blocks are used to display dynamic content.

### 4.2 Content Type

A custom content type named **News Article** was created.

The content type includes the following fields:

| Field | Purpose |
|---|---|
| Article Body | Main article content |
| Article Summary | Short article description |
| Article Tags | Related taxonomy tags |
| News Category | Article category |
| Hero Image | Featured article media |
| Reading Time | Estimated reading duration |
| Article Components | Paragraph-based content components |

At least 30 news articles were generated for testing and demonstration.

### 4.3 Taxonomy

Two vocabularies were created to organise news content.

**News Categories**

1. India
2. World
3. Business
4. Technology
5. Sports
6. Entertainment

**Tags**

- Economy
- Government
- Policy
- India

Taxonomy references are used to categorise articles and support category-based Views.

### 4.4 Drupal Views

Views provides dynamic content listings throughout the website.

Implemented Views include:

| View | Purpose |
|---|---|
| Latest News | Displays recently published articles |
| India News | Displays India category articles |
| World News | Displays World category articles |
| Business News | Displays Business category articles |
| Technology News | Displays Technology category articles |
| Sports News | Displays Sports category articles |
| Entertainment News | Displays Entertainment category articles |
| Most Read News | Displays popular articles using content statistics |
| Latest News Carousel | Displays articles in a carousel format |
| Featured News Video | Displays featured remote video media |
| Header News Navigation | Provides category navigation |
| Latest News RSS | Provides an RSS feed |

The category Views include page and block displays. Homepage sections reuse Views blocks instead of manually hard-coding article listings.

**RSS feed:** `/rss.xml`

### 4.5 Menus and Blocks

The website uses Drupal menus and block placement to organise navigation and page content.

Implemented navigation includes:

- Main navigation
- Category navigation
- Footer navigation
- Account menu
- Additional navigation links

Custom blocks are used for footer branding, introduction, copyright information, and other website sections.

### 4.6 Editorial Roles and Content Moderation

Separate editorial roles were configured:

- Author
- Reviewer
- Editor

Drupal Content Moderation was configured with the following states:

- Draft
- In Review
- Approved
- Published
- Archived

The editorial workflow supports:

1. Creating an article in Draft.
2. Submitting an article for review.
3. Reviewing and approving submitted content.
4. Publishing approved articles.
5. Returning articles for changes.
6. Archiving and restoring published content.

Role permissions and workflow transitions were tested using separate user accounts.

### 4.7 Media Library and Responsive Images

Drupal Media and Media Library are used to manage article images and remote video content.

The following image styles were configured:

| Image Style | Dimensions |
|---|---|
| News Thumbnail | 480 × 320 |
| News Card | 800 × 533 |
| News Hero | 1600 × 900 |
| News Article | 1200 × 800 |

A responsive image style named **News Responsive Image** was configured using Drupal breakpoint settings.

The responsive image configuration selects suitable image styles according to the configured screen breakpoints.

### 4.8 Content View Modes

The following Content view modes were configured:

| View Mode | Purpose |
|---|---|
| Teaser | Compact article presentation |
| Card | Homepage and category news cards |
| Hero | Featured lead stories |
| Full | Complete individual article display |

Additional view modes include Category Compact and Latest News.

These view modes allow the same News Article content to be presented differently in different website sections.

### 4.9 Paragraphs

Paragraphs was installed to support reusable article components.

The configured paragraph types include:

- Text
- Image
- Quote
- Related Article

The News Article content type includes an Article Components field for referencing paragraph entities.

### 4.10 Newsletter Subscription

Drupal Webform was used to create a newsletter subscription form.

The form contains:

- Full Name
- Email Address
- Consent checkbox

A dedicated Newsletter page was created, and anonymous visitor access was configured and tested.

### 4.11 Search

Drupal Search was configured to provide a news search page.

Visitors can search published news content using the website's search functionality.

### 4.12 Additional Modules

Additional contributed modules were included to support website functionality.

| Module | Purpose |
|---|---|
| Pathauto | Automatic URL alias generation |
| Token | Provides reusable dynamic tokens |
| Webform | Newsletter subscription |
| Paragraphs | Reusable article components |
| Superfish | Enhanced menu navigation |
| Statistics | Content view tracking |
| Views Vanilla JavaScript Basic Carousel | Views-based carousel |
| Views Argument Token | Additional Views argument handling |
| Views Taxonomy Term Name with Depth | Taxonomy-based contextual filtering |
| Redirect | URL redirect functionality |
| Metatag | Metadata management |

## 5. Local Development Setup

### Prerequisites

Install the following tools:

- Docker Desktop
- WSL with Ubuntu or a compatible terminal
- Git
- Lando

### 5.1 Clone the Assignment 2 Branch

```bash
git clone -b feature/drupal-assignment-2-news-website https://github.com/anshika004saini-ux/Drupal-Assignment.git

cd Drupal-Assignment
```

### 5.2 Start the Lando Environment

```bash
lando start
```

### 5.3 Install Composer Dependencies

```bash
lando composer install
```

### 5.4 Verify Drupal

```bash
lando drush status
```

Ensure Drupal can bootstrap and connect to the database.

### 5.5 Configuration Sync Directory

The Drupal configuration sync directory is:

```text
config/sync/
```

The local Drupal settings configuration must contain:

```php
$settings['config_sync_directory'] = '../config/sync';
```

Local settings files are environment-specific and are not committed to Git.

### 5.6 Install Drupal with Existing Configuration

For a fresh database, install Drupal using the committed configuration:

```bash
lando drush site:install --existing-config -y
```

Then rebuild the cache:

```bash
lando drush cr
```

## 6. Configuration Management

Drupal configuration is exported and version-controlled in:

```text
config/sync/
```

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

Configuration export and version control help maintain consistent Drupal site configuration across environments.

## 7. Git Workflow

Assignment 2 was developed on a dedicated feature branch:

```text
feature/drupal-assignment-2-news-website
```

Assignment 1 remains on its separate branch:

```text
feature/drupal-assignment-1
```

**GitHub Repository:**

https://github.com/anshika004saini-ux/Drupal-Assignment

**Assignment 2 Branch:**

https://github.com/anshika004saini-ux/Drupal-Assignment/tree/feature/drupal-assignment-2-news-website

## 8. AI Usage

AI was used as a learning assistant following the **AI-0 Tutor** approach.

AI assistance included:

- Understanding Drupal site-building concepts.
- Comparing Paragraphs and Layout Builder.
- Understanding Views, blocks, menus, and taxonomy.
- Learning about Drupal Media and responsive images.
- Understanding roles, permissions, and Content Moderation.
- Troubleshooting configuration and environment issues.
- Understanding Composer and Drush commands.

All site configuration and implementation were performed through Drupal's administrative interface. No custom PHP, Twig, CSS, or JavaScript was written for the website.

## 9. Project Outcome

The completed project demonstrates how Drupal 11 site-building capabilities can be used to develop a structured news publishing platform.

It brings together dynamic Views, taxonomy-based categorisation, reusable content components, responsive media, editorial moderation, search, and newsletter subscriptions in a single Drupal website.

The project also demonstrates configuration management and Git-based version control through a dedicated Assignment 2 branch.