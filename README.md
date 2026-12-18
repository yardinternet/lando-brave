# Lando file for Brave projects

## Installation

```shell
composer require yard/lando-brave --dev
```

## Global configuration

Add `'/vendor/yard/lando-brave/.lando.brave.yml'` to `preLandoFiles` in your global lando config.

You can find the global lando config in `~/.lando/config.yml`:

```yml
preLandoFiles:
  - /vendor/yard/lando-brave/.lando.brave.yml
```

## Project configuration

Add a minimal `.lando.yml` to the root of your project:

```yaml
name: project

proxy:
  appserver_nginx:
    - project.lndo.site
    - subsite.project.lndo.site
  mailpit:
    - mail.project.lndo.site
  pma:
    - pma.project.lndo.site
```

Create a `.lando.base.yml` file in the root of your project with the following content:

```yaml
# This file is needed because Lando determines the app root based on the first loaded config file.
```

If you have a `provision` directory in your project's root, it is no longer necessary and can be removed.

### Remote assets

To load missing assets from a remote server you can create a `.lando.env` file in your project root (and add it to `.gitignore`) and set the `LANDO_REMOTE_ASSETS_URL` variable (no trailing slash):

```ini
LANDO_REMOTE_ASSETS_URL="https://example.com"
```

## Xdebug

Xdebug is loaded with `xdebug.mode = off`, which costs next to nothing. Switch the mode without a restart; it lasts until the next rebuild:

```shell
lando xdebug debug    # or a mode list, e.g. develop,debug
lando xdebug          # off
```

`lando xdebug-on` and `lando xdebug-off` are the same as `lando xdebug debug` and `lando xdebug`.

## About us

[![banner](https://raw.githubusercontent.com/yardinternet/.github/refs/heads/main/profile/assets/small-banner-github.svg)](https://www.yard.nl/werken-bij/)
