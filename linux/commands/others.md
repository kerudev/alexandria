# linux/commands/others

There are some Linux commands that are useful but not that long to have their
own file explaining their features, so here are some that I find interesting.

## man

The interface for the system's man pages and one of the most used commands.

You can open any man page on the browser with the `-H/--html` flag.

```sh
man -Hfirefox pacman
```

## yes

Outputs a string until it's killed. By default, it prints `y`, but you can also
pass it the string you want to print.

Useful to pipe it to commands that require you to confirm an action (some don't
have a flag to disable this behavior).

```sh
yes | pip uninstall ...
```

## fortune

Prints a random fortune message.

Install it with:
- `sudo apt install fortune-mod`
- `sudo pacman -S fortune-mod`

Output:

```sh
$ fortune
A little experience often upsets a lot of theory.
```

## cowsay/cowthink

Takes a message from `stdin` and prints it with the ASCII art of a cow.

You can also customize your cow with flags.

Install it with:
- `sudo apt install cowsay`
- `sudo pacman -S cowsay`

Output:

```sh
$ fortune | cowsay
 ________________________________________
/ Wilner's Observation:                  \
|                                        |
| All conversations with a potato should |
\ be conducted in private.               /
 ----------------------------------------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
```
