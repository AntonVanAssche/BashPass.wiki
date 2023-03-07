This page covers all the different features of BashPass, from creating a password to copying a password to another device.

## Help option

In case you don't now the correct option you can always run `bashpass` with the `--help` or `-h` option. This will return all the features of BashPass.

**Note**: the `[name]` is optional.

```
bashpass [option] [name]                            - Basic command structure.

Options:
--help      or -h                                   - Show this help message.
--version   or -v                                   - Show the version number
--list      or -l                                   - List all password.
--add       or -a                            [name] - Add a password.
--update    or -u                            [name] - Update a password.
--delete    or -d                            [name] - Delete a password.
--show      or -s                            [name] - Show a password.
--copy      or -c                            [name] - Copy a password to the clipboard.
--sync      or -S    [synchronize option]           - Synchronize password(s) with a git repository.

Synchronize options:
    upload       - Synchronize remote password(s) with locally stored ones.
    download     - Synchronize local password(s) with remotely stored ones.
```

Examples:

-  `bashpass --add gmail`
-  `bashpass --delete gmail`
-  `bashpass --show gmail`
-  `bashpass --list`

## Adding a password

To add a password you can use the `--add` or `-a` option.

```bash
$ bashpass --add [password]
```

This will ask you if you want to generate a password or not. If you want to enter the password yourself, type 'n' and then press 'enter', otherwise you can just press 'enter'.

```
Do you want to generate a password [Y/n]: y
```

When you chose to generate the password a second prompt will appear, where you'll be asked to enter the password length this is by default `14` (Can be changed in the configuration file). For the default length just press `enter`, otherwise enter a number and press `enter`.

```
Give the length of the password (Default: 14):
```

## Updating a password

This feature allows you to update a password. To use this option run BashPass with the `--update` or `-u` flag.
```bash
$ bashpass --update [password]
```

This will ask the same questions as the `--add` feature.

## Deleting a password

To delete a password from your system just run BashPass with the `--delete` or `-d` option.

```bash
$ bashpass -d [password]
```

## Show a password

This feature will return the password in your terminal.

**NOTE**: this will return the password in plain text.

```bash
$ bashpass --show [password]
```

## Copy a password

This feature is more secure than the `--show` option, because the clipboard will be cleared after a certain amount of seconds (default is 10 seconds). The password will also never be shown in the terminal. You can use this feature by using the `--copy` or `-c` flag.

```bash
$ bashpass --copy [password]
```

## Synchronize a password

This feature allows you to synchronize your local passwords with a remote git repository.
The synchronize functionality requires `git` to be installed on your system.
It's recommended to setup a `SSH` key with the remote git server.
Whether this is a locally hosted one or a third-party (like GitHub) is up to the user, eather way BashPass should work with boty options.
It's up to the user to setup his passwords stored location (default: `~/.local/share/bashpass/`) as a git repository.

**Note**: BashPass will **ONLY** use the main/master branch of the repository.

**NOTE**: you'll have to import your GPG key on every device you want to use the synchronization functionality. You can follow this guide <https://www.debuntu.org/how-to-importexport-gpg-key-pair/> for importing and exporting your GPG keys.

### Upload

The `upload` option will upload ***ALL*** local changes to the remote git repository.

```bash
$ bashpass --sync upload
```

### Download

The `download` option will download ***ALL*** changes from the remote git repository to the user's local machine.

```bash
$ bashpass --sync download
```
