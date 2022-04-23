This page covers all the different features of BashPass, from creating a password to copying a password to another device.

## Help option

In case you don't now the correct option you can always run `bashpass` with the `--help` or `-h` option. This will return all the features of BashPass.

**Note**: the `[name]` is optional.

```
bashpass [option] [name]                    - Basic command structure.

Options:
--help     or -h                            - Show this help message.
--version  or -v                            - Show the version number
--list     or -l                            - List all password.
--add      or -a                     [name] - Add a password.
--update   or -u                     [name] - Update a password.
--delete   or -d                     [name] - Delete a password.
--show     or -s                     [name] - Show a password.
--copy     or -c                     [name] - Copy a password to the clipboard.
--sync     or -S  [upload|download]  [name] - Synchronize a password with a other device on your local network.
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

This feature allows you to import/export a password from/to another device. This option requires `rsync` to be installed on your system. This option can used like shown below.

**Note**: you'll have to import/export your GPG keys to/from the other device. You can follow [this guide](https://www.debuntu.org/how-to-importexport-gpg-key-pair/) for importing and exporting your GPG keys,

### Upload

To upload a password to another device on your local network, run the following command.

**Note**: this will upload the password to the default location (`~/.local/share/bashpass/`).

```bash
$ bashpass --sync upload password
```

In case you want to upload all your passwords to another device, you can run the following command.

```bash
$ bashpass --sync upload all
```

### Download

To download a password from another device on your local network, run the following command.

**Note**: this will download the password from the default location (`~/.local/share/bashpass/`).

```bash
$ bashpass --sync download password
```

In case you want to upload all your passwords to another device, you can run the following command.

```bash
$ bashpass --sync download all
```