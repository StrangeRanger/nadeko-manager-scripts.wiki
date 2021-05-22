# Extra Installer Information

All the information here pertains to the Linux and macOS installer. This information is addition stuff that didn't really belong in the setup guide.

## Customizing Installer Behavior

To give the end-user more control, `linuxAIO.sh` has a set of variables that can be modified to change the installer's behavior. I have provided what those variables are and a short description of each of their purpose, down below.

As a quick note, whenever the installer retrieves the newest version of 'linuxAIO.sh', all modified configuration variables, except for `$installer_repo`, will be applied to the latest version of the script.

### Installer Repository

Indicates from which repository the installer will use.

The only time that this variable should be modified is if you have created a fork of the repo and plan on making your own modifications to the installer.

Specifics:

- Variable: `installer_repo`
- Default Value: `StrangeRanger/NadekoBot-BashScript`
- Variable Format: `installer_repo="[github username]/[repository name]"`

### Installer Branch

Indicates from which branch of the repository the installer will use.

Options (specific to the default repository):

- `master` = Production-ready code (the latest stable code)
- `dev`    = Non-production ready code (has the possibility of breaking something)

Specifics:

- Variable: `installer_branch`
- Default Value: `master`

### Allow Execution with Root

Because running the installer as root one time and then running it as a regular user another time, permission errors have been known to crop up every now and then. To combat this, the installer enforces its execution as a non-root user. Though if you so desire, you can change this so that both root and non-root users can execute the installer; just be aware of possible permission issues that may appear.

Options:

- `true`  = Installer can be run with root privilege
- `false` = Installer cannot be run with root privilege

Specifics:

- Variable: `allow_run_as_root`
- Default Value: `false`
- Recommended Value: `false`

### NadekoBot Install Version

The installer allows you to choose from what branch or tag to download NadekoBot from. This means that if you want to download an older version of Nadeko, you can.

Options:

- `1.9`   = Latest version (the master/main branch)
- `x.x.x` = Any other branch/tag (refer to the NadekoBot repo for available tags and branches)

Specifics:

- Variable: `_NADEKO_INSTALL_VERSION`
- Default Value: `1.9`
