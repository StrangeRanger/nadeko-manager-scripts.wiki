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

### Officially Supported Distributions:

| Distro/OS  | Distro/OS Version   |
| ---------- | ------------------- |
| Ubuntu     | 16.04, 18.04, 20.04 |
| Linux Mint | 18, 19, 20          |
| Debian     | 9, 10               |
| macOS      | 10.14, 10.15, 11    |

## Getting Started

To get started, use the following command to download and run `linuxAIO.sh`:

`curl https://raw.githubusercontent.com/StrangeRanger/NadekoBot-BashScript/master/linuxAIO.sh -o linuxAIO.sh && sudo chmod +x linuxAIO.sh && ./linuxAIO.sh`

You should now see the main menu with the following options:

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

If this is your first time running the installer, almost all the options will be disabled (greyed out). They will remain disabled until the proper requirements have been met. # TODO: list where I can see these requirements/add them to file

## Downloading and Installing the Prerequisites

Before anything else, you'll need to install all the necessary prerequisites. To do this, use option `6`, then follow the instructions prompted on your screen.

Once the prerequisites have been successfully installed, option 1 (`Download NadekoBot`) will become enabled.

## Downloading NadekoBot

Once the prerequisites have been installed, you can now download NadekoBot. Do this by using option 1, then follow the instructions prompted on your screen.

If NadekoBot was successfully downloaded, option 7 (`Set up credentials.json`) will become enabled.

## Setting Up 'credentials.json'

Next, you'll need to set up NadekoBot's configuration file, by running option 7. Though before doing this, if you haven't [set up your Discord bot application](https://nadekobot.readthedocs.io/en/latest/create-invite/#creating-discord-bot-application) and [invited the bot to your server](https://nadekobot.readthedocs.io/en/latest/create-invite/#inviting-your-bot-to-your-server), please do it now.

Note:

- Only the Bot Token and OwnerID are required. Everything else is optional.
- The Google API Key is required if you want Nadeko to play music.

## Running NadekoBot

With everything set up, NadekoBot is ready to go. The installer provides two possible run modes: 1) Run NadekoBot in the background and 2) Run NadekoBot in the background with auto restart.

If you simply want NadekoBot to run in the background of your system until it's shutdown or rebooted, you'll want to use option 2. If you instead want NadekoBot to automatically (re)start upon a system reboot, option 3 would be more ideal.

## Additional Information

### Updating

Option 1, in addition to downloading NadekoBot, can be used to update the bot. If NadekoBot is detected on the system, the installer will create a backup of the current code, download the new code, transfer all necessary files, then rename the backup to 'NadekoBot.old'.

During this process, if NadekoBot is currently running, the installer will stop the bot. You'll require you to manually start it again, using your preferred run mode, via the installer menu.

### Stopping NadekoBot

If you want to stop NadekoBot, you can do so by using option 4. This will stop the bot if it's currently running and will do nothing if it's not.

### Displaying NadekoBot's Logs

As of version 2.0.0, the installer no longer uses pm2 as its method of running the bot. Instead, NadekoBot is run using systemd (Linux) and launchd (macOS). Because of this, taking a peek at NadekoBot's logs is quite a bit different. To make this easier, the installer has a built-in option to display these logs live. To do this, you'll want to use option 5 to take a look at them.

### Custom Configurations

The installer is built to give the end user control in many ways. Inside of `linuxAIO.sh`, you have the option to set several different variables with different options.

...

### Output Information when starting NadekoBot

...

PROVIDE EXAMPLES OF HOW THE OUTPUT SHOULD LOOK
