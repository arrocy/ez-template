# EZ Template

EZ Template adds template management to Arrocy EZ Dashboard, including template record management and import/export.

## Requirement

Install and configure [Arrocy EZ Dashboard](https://github.com/arrocy/ez-dashboard) first. This plugin is an extension of the dashboard and cannot be installed by itself.

## Installation

No need to clone this repository. Install the plugin with Composer.

Run these commands from the EZ Dashboard project root. Add the GitHub repository before requiring the package:

```sh
composer config repositories.ez-template vcs https://github.com/arrocy/ez-template
composer require arrocy/ez-template:dev-main
```

Run the plugin's database migrations:

```sh
php artisan migrate
```

After installation, open **Templates** from the dashboard workspace menu.
