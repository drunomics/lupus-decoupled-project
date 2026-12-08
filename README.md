# Lupus Decoupled Project

[![Open in GitHub Codespaces](https://img.shields.io/badge/Codespaces-Open-blue?logo=github)](https://codespaces.new/drunomics/lupus-decoupled-project?quickstart=1)

A project template for [Lupus Decoupled](https://lupus-decoupled.org) that makes it easy to run backend and frontend together using [ddev](https://ddev.com/) + [devcontainers](https://containers.dev/).

**Stack:**
- Backend: Drupal 11.4 + [Lupus Decoupled](https://lupus-decoupled.org) + [Drupal Canvas](https://www.drupal.org/project/canvas), PHP 8.4, MariaDB 11.8
- Frontend: Configurable ([Nuxt](https://github.com/drunomics/lupus-decoupled-nuxt-starter)/Next/... - runs via pm2 in the ddev web container)
- Development: ddev + Docker

## Quick Start

### GitHub Codespaces (Recommended)

Click the badge above to launch a full development environment in your browser. See [USAGE.md](USAGE.md) for common commands.

### Local Setup with ddev

Requirements: [ddev v1.25+](https://ddev.readthedocs.io/en/latest/users/install/ddev-installation/)

```bash
# Starts Drupal, clones the Nuxt frontend into ./frontend and runs it.
ddev start
# Installs Drupal with the Lupus Decoupled + Canvas recipes and
# registers the frontend's Canvas components.
ddev site-install

# Login (admin / lupus123) and get started
ddev launch /user/login
```

**Default URLs:**
- Frontend: http://lupus-nuxt.ddev.site
- Backend: http://lupus-decoupled.ddev.site

The frontend's front page shows "Access denied" until you set one at
`/admin/config/system/site-information`. Next steps: [first steps
guide](https://lupus-decoupled.org/get-started/first-steps).

## Using Lupus Decoupled Drupal CMS Recipes

Optionally, use our shadcn demo frontend repository:

      ddev config --web-environment-add="FRONTEND_REPOSITORY=https://github.com/drunomics/lupus-decoupled-nuxt3-demo-shadcn"

To spin up the project locally with run:

      ddev start
      ddev composer install
      ddev drush site-install -y --account-pass=admin --site-name='lupus_decoupled' minimal
      ddev composer require drupal/lupus_decoupled_starter
      ddev drush recipe ../recipes/lupus_decoupled_starter

      # Optional: Add the drupal cms nuxt layer.
      ddev exec node frontend/scripts/add-drupal-cms-layer-extension.js
      ddev exec pm2 restart 0

      # Login and get started
      ddev drush upwd admin somepass
      ddev launch /user/login

## Configuration

### Change frontend repository

```bash
ddev config --web-environment-add="FRONTEND_REPOSITORY=https://github.com/drunomics/lupus-decoupled-nuxt-starter"
```

### Auto-enable optional modules

Optional modules (responsive preview, webforms) are auto-enabled when `LUPUS_DECOUPLED_AUTO_ENABLE=1`. By default this is
disabled. Do not enable this when installing Lupus Decoupled via recipes, configure modules via recipes instead.

## Documentation

- **Commands**: See [USAGE.md](USAGE.md)
- **Lupus Decoupled**: https://lupus-decoupled.org
- **ddev**: https://ddev.readthedocs.io
- **Recipe**: See [Base Recipe](https://www.drupal.org/project/lupus_decoupled_recipe)

## Codespaces/Devcontainer Options

Multiple configurations available when launching via Codespaces or local devcontainer:
- **Default**: Nuxt Naked - Minimal setup
- **nuxt-shadcn**: Nuxt with shadcn/ui components
- **nextjs**: Next.js frontend
- **cms-nuxt-starter**: Drupal CMS + Lupus Decoupled Starter recipe
- **custom**: Custom (Advanced) - Configure all options via secrets

## Testing with Drupal CMS

To set up a local environment with [Drupal CMS](https://www.drupal.org/project/cms) and the [Lupus Decoupled Starter](https://www.drupal.org/project/lupus_decoupled_starter) recipe:

```bash
ddev start
ddev composer require drupal/cms:^2 drupal/lupus_decoupled_starter:^2.0.0
RECIPE=../recipes/lupus_decoupled_starter ddev site-install
```

Or use the **cms-nuxt-starter** devcontainer option which does this automatically.
