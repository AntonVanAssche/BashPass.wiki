BashPass has a configuration file located at `~/.config/bashpass/bashpass.conf`. Here you can change a few basic things like the email address, the default location where your passwords are stored, and a few other settings. Below you can find the default configuration file.

```
version: 3.0
location: .local/share/bashpass
timer: 10
length: 14
```

## Configuring the location where passwords are stored

By default BashPass stores the passwords the following directory `~/.local/share/bashpass/`. In case you want to change the location you'll have to change the following line in the config file.

```
location: .local/share/bashpass
```

**Example**: if you want to store the passwords in `.bashpass/passwords/`. You'll have to update the line to:

**Note**: The new location has to be located inside **your home** (`~`) directory.

```
location: .bashpass/passwords/
```

## Configuring the e-mail address

Changing the e-mail address isn't recommended but in case you need to do this here you go. To update the e-mail address you'll have to update the following line in the config file.

```
email: email@gmail.com
```

**Example**: if you want to update the e-mail address to `newemail@gmail.com`. You'll have to update the line to:

**Note**: when you update the e-mail address you'll have to generate a new GPG key. You will also be unable to read your passwords you have stored with the old e-mail address.

```
email: newemail@gmail.com
```

## Configuring the clipboard timer

By default BashPass has a timer of `10` seconds. This value is the amount of seconds you have to paste your password you copied using the `copy` option. The duration of the timer can be changed in the config file. To change this edit the following line.

```
timer: 10
```

**Example**: if you want to update the timer to `15` seconds. You'll have to update the line to:

```
timer: 15
```

## Configuring the default password length

By default all random generated passwords will be 14 characters long when no specific length is given when prompted (since version: `2.0`). You can however change this to as many characters you want.
This can be done by editing the following line in the config file.

```
length: 14
```

**Example**: if you want to update the default password length to `25` characters long. You'll have to update the line to:

```
length: 25
```

## Configuring the git repository url

In case you want to use the `synchronize` functionality you'll have to configure a url that BashPass will use to push to the remote git repository.
This can be configured by adding the following line to your config file.

```
gitRepo: <URL TO THE GIT REPOSITORY>
```

**Example**: if you want BashPass to use `AntonVanAssche/BashPass` as the remote repository. You'll have to update the line to:

```
gitRepo: git@github.com:AntonVanAssche/BashPass.git
```

**NOTE**: it's recommended to use the `SSH` option as shown above.
