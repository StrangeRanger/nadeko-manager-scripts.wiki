# Setting up NadekoBot on Linux

| Table of Contents                                                                             |
| --------------------------------------------------------------------------------------------- |
| [Officially Supported Distributions](#officially-supported-distributions)                     |
| [Getting Started](#getting-started)                                                           |
| [Downloading and Installing the Prerequisites](#downloading-and-installing-the-prerequisites) |
| [Downloading NadekoBot](#downloading-nadekobot)                                               |
| [Setting Up 'credentials.json'](#setting-up-credentialsjson)                                  |
| [Running NadekoBot](#running-nadekobot)                                                       |
| [Additional Information](#additional-information)                                             |

### Officially Supported Distributions

Below is a list of Linux Distributions and versions of macOS the the installer have been tested and are officially supported on.

| Distro/OS  | Distro/OS Version   |
| ---------- | ------------------- |
| Ubuntu     | 16.04, 18.04, 20.04 |
| Linux Mint | 18, 19, 20          |
| Debian     | 9, 10               |
| macOS      | 10.14, 10.15, 11    |

## Getting Started

To get started, use the following command to download and run `linuxAIO.sh`:

`curl https://raw.githubusercontent.com/StrangeRanger/NadekoBot-BashScript/master/linuxAIO.sh -o linuxAIO.sh && sudo chmod +x linuxAIO.sh && ./linuxAIO.sh`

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

Now that NadekoBot has been downloaded, we can create its credentials file and store it at `NadekoBot/src/NadekoBot/credentials.json`. The before doing this, if you haven't already [set up your Discord bot application](https://nadekobot.readthedocs.io/en/latest/create-invite/#creating-discord-bot-application) and [invited the bot to your server](https://nadekobot.readthedocs.io/en/latest/create-invite/#inviting-your-bot-to-your-server), please do it now.

Note:

- Only the Bot Token and OwnerID are required. Everything else is optional.
- The Google API Key is required if you want Nadeko to play music.

Specifics:

- Option to perform action:
  - `7. Set up credentials.json`
- Option(s) enabled upon successful execution:
  - `2. Run NadekoBot in the background`
  - `3. Run NadekoBot in the background with auto restart`

## Running NadekoBot

With everything set up, NadekoBot is ready to go. The installer provides two possible run modes: Run NadekoBot in the background and Run NadekoBot in the background with auto restart.

If you want NadekoBot to automatically start back up if the system is rebooted or the `die` command is used, you'll want to use option 3. If you don't care or want Nadeko to automatically start back up, option 3 would be ideal.

Upon choosing your preferred run mode, the installer will wait 60 seconds to give Nadeko enough time to start. If you are using Linux, Nadeko's startup log will be displayed after those 60 seconds. This makes it easier to identify any possible errors that may have occurred during the startup process. This functionality is unfortunately not available on macOS due to the limitations of `launchd`.

Specifics:

- Possible options to perform action:
  - `2. Run NadekoBot in the background`
  - `3. Run NadekoBot in the background with auto restart`
- Option(s) enabled upon successful execution:
  - `4. Stop NadekoBot`
  - `5. Display 'nadeko.service' logs in follow mode`

## Updating

Option 1, in addition to downloading NadekoBot, can be used to update the bot. If NadekoBot has already been downloaded, the installer will create a backup of the current version, download the newest version, transfer all necessary files, then rename the backup to `NadekoBot.old`.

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

As of version 2.0.0, the installer no longer uses pm2 as its method of running the bot. Instead, NadekoBot is run using systemd (Linux) and launchd (macOS). Because of this, displaying NadekoBot's logs is a bit different. To make this easier, the installer has a built-in option to display these logs as they are created.

Specifics:

- Option to perform action:
  - `5. Display 'nadeko.service' logs in follow mode`

## Additional Information

### linuxAIO.sh

As with earlier versions of this script, `linuxAIO.sh` is the only script (besides `NadekoRun.sh`) to remain on the system when the installer isn't actively used. For this reason, the installer will check if any changes were made to `linuxAIO.sh` using two separate variables containing revision numbers. When these numbers are not equal, the latest version of `linuxAIO.sh` will be retrieved.

To give the end-user more control, `linuxAIO.sh` has a set of variables that can be modified to change the installer's behavior. I have provided what those variables are and a short description of each of their purpose, down below.

As a quick note, whenever the installer retrieves the newest version of 'linuxAIO.sh', all modified configuration variables, except for `$installer_repo`, will be applied to the latest version of the script.

#### Installer Repository

Indicates from which repository the installer will use.

The only time that this variable should be modified is if you have created a fork of the repo and plan on making your own modifications to the installer.

Specifics:

- Variable: `installer_repo`
- Default Value: `StrangeRanger/NadekoBot-BashScript`
- Variable Format: `installer_repo="[github username]/[repository name]"`

#### Installer Branch

Indicates from which branch of the repository the installer will use.

Options (specific to the default repository):

- `master` = Production-ready code (the latest stable code)
- `dev`    = Non-production ready code (has the possibility of breaking something)

Specifics:

- Variable: `installer_branch`
- Default Value: `master`

#### Allow Execution with Root

Because running the installer as root one time and then running it as a regular user another time, permission errors have been known to crop up every now and then. To combat this, the installer enforces its execution as a non-root user. Though if you so desire, you can change this so that both root and non-root users can execute the installer; just be aware of possible permission issues that may appear.

Options:

- `true`  = Installer can be run with root privilege
- `false` = Installer cannot be run with root privilege

Specifics:

- Variable: `allow_run_as_root`
- Default Value: `false`
- Recommended Value: `false`

#### NadekoBot Install Version

The installer allows you to choose from what branch or tag to download NadekoBot from. This means that if you want to download an older version of Nadeko, you can.

Options:

- `1.9`   = Latest version (the master/main branch)
- `x.x.x` = Any other branch/tag (refer to the NadekoBot repo for available tags and branches)

Specifics:

- Variable: `_NADEKO_INSTALL_VERSION`
- Default Value: `1.9`
