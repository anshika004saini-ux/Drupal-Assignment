# Drupal 11 Assignment 1

## Project Overview

This project demonstrates the setup and configuration of a Drupal 11 application using Lando, Composer, Drush, and Git. It includes contributed modules, configuration management, a custom Drupal module, and PHP coding-standard validation using PHPCS.

## Technology Stack

- **CMS:** Drupal 11
- **Local Development:** Lando
- **PHP:** 8.4
- **Database:** MySQL 8.0
- **Dependency Management:** Composer 2
- **Command-Line Tool:** Drush 13
- **Coding Standards:** PHP_CodeSniffer (PHPCS), Drupal, DrupalPractice
- **Version Control:** Git and GitHub

## Prerequisites

Ensure the following tools are installed:

- Docker Desktop
- Lando
- Git
- Composer
- WSL (Ubuntu) or a compatible terminal

## Project Setup

### 1. Clone the Repository

```bash
git clone -b feature/drupal-assignment-1 https://github.com/anshika004saini-ux/Drupal-Assignment.git

cd Drupal-Assignment
```

### 2. Start the Lando Environment

```bash
lando start
```

This starts the Drupal application and MySQL database containers.

### 3. Install Composer Dependencies

```bash
lando composer install
```

This installs Drupal core, Drush, contributed modules, and other project dependencies defined in `composer.lock`.

### 4. Verify the Drupal Environment

```bash
lando drush status
```

Check that Drupal can bootstrap successfully and that the database connection is available.

### 5. Verify Configuration Sync Settings

The Drupal configuration sync directory is configured in `web/sites/default/settings.php`:

```php
$settings['config_sync_directory'] = '../config/sync';
```

Ensure the local settings file contains the correct Lando database configuration and the configuration sync directory setting. Local settings files are not committed to Git.

### 6. Import Existing Configuration

After the Drupal site is installed and the database is configured, import the committed configuration:

```bash
lando drush cim -y
lando drush cr
```

This imports configuration from `config/sync` and rebuilds Drupal caches.

## Lando Configuration

The project uses the following `.lando.yml` configuration:

```yaml
name: drupal-assignment
recipe: drupal11
config:
  php: "8.4"
  via: apache:2.4
  database: mysql:8.0
  composer_version: 2-latest
  drush: ^13
  webroot: web
```

## Contributed Modules

The following contributed modules were installed using Composer and enabled using Drush.

| Module | Purpose |
|---|---|
| Admin Toolbar | Provides an improved administrative toolbar with dropdown menus. |
| Admin Toolbar Extra Tools | Adds additional administrative shortcuts. |
| Pathauto | Automatically generates URL aliases for Drupal content. |
| Token | Provides reusable dynamic tokens used by other modules. |
| Chaos Tool Suite (CTools) | Provides supporting APIs and tools used by contributed modules. |

### Installation Commands

```bash
lando composer require drupal/admin_toolbar
lando drush en admin_toolbar admin_toolbar_tools -y

lando composer require drupal/pathauto
lando drush en pathauto -y
```

Token and CTools were installed as dependencies.

## Drush Commands

The following Drush commands were practised during the assignment.

| Command | Description |
|---|---|
| `lando drush status` | Displays Drupal, PHP, Drush, and database status. |
| `lando drush cr` | Rebuilds Drupal caches. |
| `lando drush uli` | Generates a one-time login link. |
| `lando drush cex -y` | Exports active configuration to the sync directory. |
| `lando drush cim -y` | Imports configuration from the sync directory. |
| `lando drush cget system.site` | Displays a configuration value. |
| `lando drush cset system.site slogan "Learning Drupal 11"` | Updates the site slogan. |
| `lando drush watchdog:show` | Displays recent Drupal log messages. |
| `lando drush updb -y` | Runs pending database updates. |

## Configuration Management

Drupal configuration management was configured to store exported configuration in:

```text
config/sync/
```

The configuration sync directory is defined in `web/sites/default/settings.php`.

Important commands:

**Export configuration:**

```bash
lando drush cex -y
```

**Import configuration:**

```bash
lando drush cim -y
```

**View site configuration:**

```bash
lando drush cget system.site
```

**Update site configuration:**

```bash
lando drush cset system.site slogan "Learning Drupal 11"
```

Exported configuration files are tracked in Git so that configuration changes can be shared and reproduced across environments.

## Custom Module: Hello World

A custom Drupal module named `hello_world` was created under:

```text
web/modules/custom/hello_world/
```

The module contains:

- `hello_world.info.yml` – Defines the custom module.
- `hello_world.module` – Implements `hook_help()` to display a help message.

The module was enabled using:

```bash
lando drush en hello_world -y
```

The module's help page can be accessed at:

```text
/admin/help/hello_world
```

## PHP CodeSniffer (PHPCS)

PHPCS and Drupal coding standards were configured using Composer.

Installed development tools include:

- PHP_CodeSniffer
- Drupal Coder
- Drupal coding standard
- DrupalPractice coding standard

To verify the available coding standards:

```bash
vendor/bin/phpcs -i
```

### Run Drupal Coding Standard

```bash
vendor/bin/phpcs --standard=Drupal --extensions=module web/modules/custom/hello_world
```

### Run DrupalPractice Coding Standard

```bash
vendor/bin/phpcs --standard=DrupalPractice --extensions=module web/modules/custom/hello_world
```

Both checks completed without coding standard violations for the sample custom module.

## Fresh Clone Validation

The project was tested separately using a fresh clone to verify that the environment and committed configuration could be reproduced.

The validation included:

- Cloning the repository into a separate directory.
- Starting the Lando environment using `lando start`.
- Installing project dependencies using `lando composer install`.
- Checking Drupal bootstrap and database connectivity using `lando drush status`.
- Importing configuration using `lando drush cim -y`.
- Verifying the contributed modules and custom module.
- Running database updates using `lando drush updb -y`.
- Confirming that no pending database updates remained.

## Git Workflow

The assignment was developed using a dedicated feature branch.

To switch to the existing feature branch:

```bash
git checkout feature/drupal-assignment-1
```

Changes were committed and pushed to GitHub.

**Repository:**

https://github.com/anshika004saini-ux/Drupal-Assignment

**Pull Request:**

https://github.com/anshika004saini-ux/Drupal-Assignment/pull/1

## AI Usage

AI was used as a learning assistant to understand Drupal concepts, commands, configuration management, and errors encountered during development. Commands and implementation steps were reviewed and executed manually.

The following reusable tutor prompts demonstrate the AI-assisted learning approach.

### Prompt 1: Drupal 11 and Lando Setup

```text
Act as a Drupal 11 mentor for a beginner.

Guide me through setting up a Drupal 11 project using Composer and Lando with the drupal11 recipe.

Explain the purpose of each command before asking me to execute it. Guide me through the project setup, Lando configuration, Composer dependencies, and Drupal installation.

Give me only one step at a time. Wait for my terminal output before proceeding. If an error occurs, explain its cause and help me troubleshoot it.

Do not write automation scripts or complete the assignment on my behalf. Help me understand what I am doing.
```

### Prompt 2: Git, Composer, Contributed Modules, and Drush

```text
Act as an experienced Drupal developer and guide me through the following Drupal 11 tasks:

1. Initialize and configure a Git repository.
2. Create a Drupal-compatible .gitignore file.
3. Create and work on a feature branch.
4. Install Admin Toolbar and Pathauto using Composer.
5. Enable contributed modules using Drush.
6. Practise important Drush commands, including status, cr, uli, cex, cim, cget, cset, watchdog:show, and updb.

Explain each command, its purpose, and its expected output in beginner-friendly language.

Give me one command at a time and wait for my output. Help me understand the underlying Drupal concepts instead of simply providing commands to copy.
```

### Prompt 3: Configuration Management, Custom Modules, and PHPCS

```text
Act as a Drupal 11 technical mentor.

Guide me through these tasks step by step:

1. Configure Drupal configuration management using config/sync.
2. Understand configuration export and import using Drush.
3. Create a simple custom Drupal module.
4. Understand and implement hook_help().
5. Install and configure PHP_CodeSniffer and Drupal Coder.
6. Run Drupal and DrupalPractice coding standards against the custom module.
7. Prepare a README.md and validate the project using a fresh Git clone.

Explain the purpose of every file, configuration setting, and command. Wait for my output after each step.

Help me verify relevant implementation details against official Drupal documentation at drupal.org. Do not assume a task is complete without checking its result.
```

## Project Outcome

The assignment demonstrates a Drupal 11 development environment configured with Lando, Composer, and Drush; contributed and custom modules; configuration management; Git-based version control; and PHPCS validation using Drupal coding standards.
