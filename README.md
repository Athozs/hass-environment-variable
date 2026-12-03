[![Home Assistant Marketplace](https://img.shields.io/badge/Home%20Assistant-Marketplace-41BDF5.svg?style=for-the-badge)](https://www.home-assistant.io/integrations/marketplace/)

<p align="center">
  <img src="img/hass-environment-variable-icon.png" />
</p>

# Environment variable for Home Assistant

_Environment Variable_ integration for Home Assistant allows to add environment variable automatically each time Home Assistant is started, even after Home Assistant is updated/upgraded.

This integration is useful for Home Assistant OS (HAOS).

This integration is __useless__ for Home Assistant Docker image and Core installations.

<u>__Variables that are set with this integration won't be available for automations.__</u>

- [Environment variable for Home Assistant](#environment-variable-for-home-assistant)
  - [1. INSTALL WITH MARKETPLACE OR HACS](#1-install-with-marketplace-or-hacs)
    - [Marketplace (Home Assistant 2026.11 and later)](#marketplace-home-assistant-202611-and-later)
    - [HACS (Home Assistant versions before 2026.11)](#hacs-home-assistant-versions-before-202611)
  - [2. MANUAL INSTALLATION](#2-manual-installation)
    - [2.1. HAOS - Home Assistant Operating System](#21-haos---home-assistant-operating-system)
    - [2.2. Docker and Core](#22-docker-and-core)
  - [3. CONFIGURATION](#3-configuration)
  - [4. HOW DOES _Environment Variable_ WORK ?](#4-how-does-environment-variable-work-)
  - [5. UNINSTALL](#5-uninstall)
  - [6. TROUBLESHOOTING](#6-troubleshooting)
  - [7. KNOWN ISSUES](#7-known-issues)


## 1. INSTALL WITH MARKETPLACE OR HACS

### Marketplace (Home Assistant 2026.11 and later)

The built-in [Marketplace](https://www.home-assistant.io/integrations/marketplace/) replaces HACS starting with Home Assistant 2026.11. If you already installed _Environment Variable_ through HACS, [the Marketplace migrates it automatically](https://www.home-assistant.io/integrations/marketplace/#coming-from-hacs) after you upgrade. You do not need to reinstall it.

1. As an administrator, go to **Settings** > **Marketplace** and search for **Environment Variable**.
2. If it is not listed, select **Add from link** and enter `https://github.com/Athozs/hass-environment-variable`. Connect GitHub if prompted. Select **Add**, choosing **Integration** if asked for the type.
3. Open **Environment Variable**, select **Install**, and confirm.
4. Follow [Configuration](#3-configuration) to add your variables to `configuration.yaml` and restart Home Assistant. This integration is configured in YAML, not through the UI.

### HACS (Home Assistant versions before 2026.11)

1. [Install HACS](https://www.hacs.xyz/docs/use/download/download/) if you do not already have it.
2. Open **HACS** and search for **Environment Variable**.
3. If it is not listed, open the three-dot menu in the upper-right corner and select **Custom repositories**. Enter `https://github.com/Athozs/hass-environment-variable`, select **Integration** as the type, and select **Add**.
4. Open **Environment Variable** in HACS and select **Download**.
5. Follow [Configuration](#3-configuration) to add your variables to `configuration.yaml` and restart Home Assistant.

<img src="img/hacs-custom-repo.jpg" alt="hacs-custom-repo" height="200" style="margin:10px"/> <img src="img/hacs-repo-box.png" alt="hacs-repo-box" height="200" style="margin:10px"/>


## 2. MANUAL INSTALLATION

### 2.1. HAOS - Home Assistant Operating System

* Go to the [Add-on store](https://my.home-assistant.io/redirect/supervisor_store/)
* Install one of the SSH add-ons (you need to enable advanced mode in your user profile to see them)
* Configure the SSH add-on you chose by following the documentation for it
* Start the SSH add-on
* Connect to the SSH add-on
* Download the latest release of _Environment Variable_ from Github (.zip):

```shell
wget https://github.com/Athozs/hass-environment-variable/releases/latest/download/environment_variable.zip
```

* Unzip archive:

```shell
unzip environment_variable.zip
```

* Move or copy folder `environment_variable` into `config/custom_components/` directory:

```shell
cp -r environment_variable config/custom_components/
```


### 2.2. Docker and Core

If you're running Home Assistant core (Python package) directly on host, or running Home Assistant Docker image, you don't need _Environment Variable_ integration. You should set your environment variables from your host OS or Docker Compose file.


## 3. CONFIGURATION

1. Enable _Environment Variable_ integration in `configuration.yaml` and set custom environment variables:

Model:

```yaml
# configuration.yaml
---
default_config:
environment_variable:
  <string>: <string>
  <string>: <string>
  # ...: ...
```

Example:

```yaml
# configuration.yaml
---
default_config:
environment_variable:
  awesome_var: whatever  # will be available as AWESOME_VAR
  FOOBAR: baz
# ...
```

2. Restart Home Assistant.

3. You may need to reload other integrations after Home Assistant has started to take environment variables into account.

4. Check the logs, look for pattern `environment_variable` in traces (there is no UI for _Environment Variable_ integration).


## 4. HOW DOES _Environment Variable_ WORK ?

When enabled, _Environment Variable_ integration sets environment variables in Home Assistant application using standard Python lib, meaning environment variables are available only inside Home Assistant Python application/integrations.

Environment variables that are set with this integration won't be available in operating system, meaning, for example, environment variables won't be available from Shell prompt.

It loads environment variables only at Home Assistant startup.

Environment variables are always translated into uppercase, meaning if `awesome_var` is set in configuration.yaml, it will be available as `AWESOME_VAR`.

There is no control on integrations startup order, you may need to reload other integrations after Home Assistant has completely started to take environment variables into account.

For now, _Environment Variable_ won't be visible in Home Assistant integrations dashboard, there is not UI component for _Environment Variable_ integration. This may be possible in future release.


## 5. UNINSTALL

1. Remove the `environment_variable:` block from `configuration.yaml`:

```yaml
# configuration.yaml
---
default_config:
# environment_variable:
#   FOOBAR: baz
# ...
```

2. Remove _Environment Variable_ using the method that manages it:
   - **Marketplace:** Open **Settings** > **Marketplace**, select **Environment Variable**, then choose **Uninstall** from the three-dot menu and confirm.
   - **HACS (before 2026.11):** Open **Environment Variable** in HACS and remove it there.
   - **Manual:** Delete the `environment_variable` directory from `config/custom_components/`.
3. Restart Home Assistant.


## 6. TROUBLESHOOTING

You can't check your environment variables using the Shell prompt, because environment variables that are set with this integration are only available at Home Assistant Python application level.

The only way to check environment variable is to access it through Python code inside another integration.

Environment variables are displayed in debug logs, you need to enable logs with level `debug` (you should revert to level `info` then):

```yaml
# configuration.yaml
logger:
  default: debug
```

## 7. KNOWN ISSUES

n/a
