To use the original brew installation on a second Mac user, we need to define an `ogbrew()` command that will run `brew` as the main user in `.zshenv`, we place it in `.zshenv` instead of `.zshrc` so that it's available in scripts too:
```
# Making brew work on multi-user setup
# This makes it so ogbrew is brew from michaelsteshenko account
unalias brew 2>/dev/null
# username of the user for which brew is installed
brewser=michaelsteshenko

# Define a function to wrap the brew command
ogbrew() {
    sudo -Hu "$brewser" brew "$@"
}
```

I also have a `brew()` command in `.zshrc` of the main user. If we want that functionality in the second user we need to copy the command and replace every mention of `brew` with `ogbrew`.


The full script looks like this:

```
# Making brew work on multi-user setup
# This makes it so ogbrew is brew from michaelsteshenko account
unalias brew 2>/dev/null
# username of the user for which brew is installed
brewser=michaelsteshenko

# Define a function to wrap the brew command
ogbrew() {
    sudo -Hu "$brewser" brew "$@"
}

# brew up - full update for brew, brew packages and brew casks (apps)
brew() {
    if [ "$1" = "up" ]; then
	echo_and_run ogbrew update && echo_and_run ogbrew outdated --greedy && echo_and_run ogbrew upgrade --greedy && echo_and_run ogbrew cleanup
    else
        ogbrew "$@"
    fi
}
```