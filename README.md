# Drupal Assignment 1

## Project Overview

This project demonstrates the setup and configuration of a Drupal 11 website using Lando and Composer. It covers contributed modules, Drush commands, configuration management, Git version control, custom module development, and PHP code quality checks using PHPCS.

## Technology Stack

- Drupal 11.4.13
- PHP 8.4
- MySQL 8.0
- Composer 2.9.5
- Lando 3.26.9
- Drush 13.8.1
- Git and GitHub
- PHP_CodeSniffer (PHPCS)
- Drupal Coding Standard
- DrupalPractice Coding Standard

## Prerequisites

Install the following tools before setting up the project:

- Docker Desktop
- WSL 2 with Ubuntu
- Lando
- Git
- Composer

## Project Setup

### 1. Clone the Repository

```bash
git clone https://github.com/anshika004saini-ux/Drupal-Assignment.git
```

Navigate to the project directory:

```bash
cd Drupal-Assignment
```

### 2. Start the Lando Environment

```bash
lando start
```

This starts the application and database containers defined in `.lando.yml`.

### 3. Install Composer Dependencies

Run Composer from the WSL Ubuntu environment:

```bash
composer install
```

This installs the dependencies using the versions specified in `composer.lock`, including Drupal, Drush, contributed modules, and development dependencies.

The Composer dependency resolution platform is configured for PHP 8.4.

### 4. Configure Drupal

Drupal requires a local settings file containing the database connection details.

Use the Lando-generated settings configuration where available. Do not overwrite an existing Lando-configured `settings.php` with Drupal's default settings file.

Ensure the public files directory exists:

```bash
mkdir -p web/sites/default/files
```

The local `settings.php` and uploaded files are excluded from Git.

### 5. Verify the Drupal Environment

```bash
lando drush status
```

This command displays Drupal version, PHP version, Drush version, database connection, and configuration directory information.

### 6. Import Configuration

After Drupal is installed and its database connection is configured, import the exported configuration:

```bash
lando drush cim -y
lando drush cr
```

- `cim` imports configuration from the sync directory.
- `cr` rebuilds Drupal's cache.

**Fresh installation note:** The fresh-clone installation procedure has not yet been validated end to end. The commands above describe configuration import into an installed Drupal site; they do not replace the initial Drupal installation process.

## Contributed Modules

The following contributed modules and dependencies are included in the project:

| Module | Purpose |
|---|---|
| Admin Toolbar | Improves Drupal administration navigation. |
| Admin Toolbar Extra Tools | Adds additional administration shortcuts. |
| Pathauto | Automatically generates URL aliases. |
| Token | Provides reusable tokens used by other modules. |
| Chaos Tool Suite (CTools) | Provides APIs and utilities used by contributed modules. |

Modules are managed through Composer and enabled using Drush.

Example commands:

```bash
lando drush en admin_toolbar admin_toolbar_tools -y
lando drush en pathauto -y
```

## Drush Commands

| Command | Purpose |
|---|---|
| `lando drush status` | Displays Drupal and environment information. |
| `lando drush cr` | Rebuilds Drupal cache. |
| `lando drush uli` | Generates a one-time login link. |
| `lando drush cex -y` | Exports configuration. |
| `lando drush cim -y` | Imports configuration. |
| `lando drush cget system.site` | Reads a configuration value. |
| `lando drush cset system.site slogan "Learning Drupal 11"` | Updates the site slogan. |
| `lando drush watchdog:show` | Displays recent log messages. |
| `lando drush updb` | Runs pending database updates. |

## Configuration Management

Drupal configuration is stored in:

```text
config/sync/
```

This directory contains exported YAML files representing Drupal site configuration.

The following commands are used for configuration management:

```bash
lando drush cex -y
lando drush cim -y
```

- Configuration Export (`cex`) saves active configuration into the sync directory.
- Configuration Import (`cim`) imports configuration from the sync directory.

The exported configuration is included in Git so it can be shared across environments.

## Custom Module

A sample custom module named `Hello World` was created for PHPCS practice.

Location:

```text
web/modules/custom/hello_world/
```

The module contains:

- `hello_world.info.yml`
- `hello_world.module`

It implements `hook_help()` to provide a simple help message on the module's help page.

## PHPCS Configuration

The project includes the following development dependencies:

- Drupal Coder
- PHP_CodeSniffer
- Composer PHPCS installer

Available coding standards were checked using:

```bash
vendor/bin/phpcs -i
```

Run the Drupal coding standard:

```bash
vendor/bin/phpcs --standard=Drupal --extensions=module web/modules/custom/hello_world
```

Run the DrupalPractice coding standard:

```bash
vendor/bin/phpcs --standard=DrupalPractice --extensions=module web/modules/custom/hello_world
```

Both checks were run against the sample custom module and completed without reported coding-standard violations.

## Git Workflow

The project uses Git for version control.

Feature branch:

```text
feature/drupal-assignment-1
```

Project changes are committed and pushed to the GitHub repository through this feature branch.

## Repository

[Drupal Assignment 1 – GitHub Repository](https://github.com/anshika004saini-ux/Drupal-Assignment)

## Notes

- `.lando.yml` defines the local development environment.
- `composer.json` and `composer.lock` manage project dependencies.
- `.gitignore` excludes generated and environment-specific files.
- `config/sync` stores exported Drupal configuration.
- Local settings and uploaded files are not committed to Git.
- Fresh-clone installation and configuration import should be validated before considering the setup fully reproducible.
