# Setting up NadekoBot on Linux

| Table of Contents                                                                             |
| --------------------------------------------------------------------------------------------- |
| [Officially Supported Distributions](#officially-supported-distributions)                     |
| [Getting Started](#getting-started)                                                           |
| [Downloading and Installing the Prerequisites](#downloading-and-installing-the-prerequisites) |
| [Downloading NadekoBot](#downloading-nadekobot)                                               |
| [Setting Up 'credentials.json'](#setting-up-credentialsjson)                                  |
| [Running NadekoBot](#running-nadekobot)                                                       |
| [Updating](#updating)                                                                         |
| [Stopping NadekoBot](#stopping-nadekoBot)                                                     |
| [Displaying NadekoBot's Logs](#displaying-nadekobots-logs)

### Officially Supported Distributions

Below is a list of Linux Distributions and versions of macOS that the installer have been tested and are officially supported on.

| Distro/OS  | Distro/OS Version   |
| ---------- | ------------------- |
| Ubuntu     | 16.04, 18.04, 20.04 |
| Linux Mint | 18, 19, 20          |
| Debian     | 9, 10               |
| macOS      | 10.14, 10.15, 11    |

## Getting Started

To get started, use the following command to download and run `linuxAIO.sh`:

`curl -O https://raw.githubusercontent.com/StrangeRanger/NadekoBot-BashScript/master/linuxAIO.sh && sudo chmod +x linuxAIO.sh && ./linuxAIO.sh`

If the following command was successfully executed, a menu with the following options (or something very similar) should be displayed:

```txt
1. Download NadekoBot
2. Run NadekoBot in the background
3. Run NadekoBot in the background with auto restart
4. Stop NadekoBot
5. Display 'nadeko.service' logs in follow mode
6. Install prerequisites
7. Set up credentials.json
8. Exit
```

If this is your first time running the installer, almost all the options will be disabled (greyed out). They will remain disabled until the requirements have been met.

**Note:** By default, the installer doesn't allow its execution with root privilege. For information on how to configure the installer's behavior, refer to [this section of the wiki](https://github.com/StrangeRanger/NadekoBot-BashScript/wiki/Installer-Info).

## Downloading and Installing the Prerequisites

Before downloading NadekoBot, you'll need to first install all the necessary prerequisites.

Specifics:

- Option to perform action:
  - `6. Install prerequisites`
- Approximate size of install: 600 MB
- Option(s) enabled upon successful execution:
  - `1. Download NadekoBot`

## Downloading NadekoBot

With the prerequisites installed, you can now download NadekoBot. After being downloaded, the installer will also build NadekoBot, ensuring that everything is working and ready to run when the time comes.

Specifics:

- Option to perform action:
  - `1. Download NadekoBot`
- Option(s) enabled upon successful execution:
  - `7. Set up credentials.json`

## Setting Up 'credentials.json'

Now that NadekoBot has been downloaded, we can create its credentials file and store it at `NadekoBot/src/NadekoBot/credentials.json`. Though before doing this, if you haven't already [set up your Discord bot application](https://nadekobot.readthedocs.io/en/latest/create-invite/#creating-discord-bot-application) and [invited the bot to your server](https://nadekobot.readthedocs.io/en/latest/create-invite/#inviting-your-bot-to-your-server), please do it now.

Note:

- Only the Bot Token and OwnerID are required. Everything else is optional.

Specifics:

- Option to perform action:
  - `7. Set up credentials.json`
- Option(s) enabled upon successful execution:
  - `2. Run NadekoBot in the background`
  - `3. Run NadekoBot in the background with auto restart`

## Running NadekoBot

With everything set up, NadekoBot is ready to go. The installer provides two possible run modes: Run NadekoBot in the background and Run NadekoBot in the background with auto restart.

If you want NadekoBot to automatically start back up if the system is rebooted or the `die` command is used, you'll want to use option 3. If you don't care or want Nadeko to automatically start back up, option 2 would be ideal.

Upon choosing your preferred run mode, the installer will display the startup logs of NadekoBot, as they are created. This makes it easier to identify any possible errors that may have occurred during the startup process. At any time, you can exit/stop displaying the logs by pressing `CTRL + C` on your keyboard.

Specifics:

- Possible options to perform action:
  - `2. Run NadekoBot in the background`
  - `3. Run NadekoBot in the background with auto restart`
- Option(s) enabled upon successful execution:
  - `4. Stop NadekoBot`
  - `5. Display 'nadeko.service' logs in follow mode`

## Updating

Option 1, in addition to downloading NadekoBot, can be used to update the bot. If NadekoBot has already been downloaded, the current code will be moved to a directory called `NadekoBot.old` and the new code will be downloaded.

During this process, if NadekoBot is currently running, the installer will stop her. You'll be required to manually start her up again using one of the run modes. This allows for any changes to NadekoBot to take effect.

Specifics:

- Option to perform action:
  - `1. Download NadekoBot`
- Option(s) disabled upon execution:
  - `4. Stop NadekoBot`
  - `5. Display 'nadeko.service' logs in follow mode`

## Stopping NadekoBot

Just as you can start NadekoBot, you can easily stop her.

Specifics:

- Option to perform action:
  - `4. Stop NadekoBot`
- Option(s) disabled upon successful execution:
  - `4. Stop NadekoBot`
  - `5. Display 'nadeko.service' logs in follow mode`

## Displaying NadekoBot's Logs

As of version 2.0.0, the installer no longer uses pm2 as its method of running the bot. Instead, NadekoBot is run using systemd (Linux) and launchd (macOS). Because of this, displaying NadekoBot's logs is a bit different. To make this easier, the installer has a built-in option to display these logs as they are created. This is similar to how the logs are displayed upon running NadekoBot in a specified mode, with the exception that the end-user is having the logs displayed at any point in time.

Specifics:

- Option to perform action:
  - `5. Display 'nadeko.service' logs in follow mode`
