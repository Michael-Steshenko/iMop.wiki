# Keyboard Shortcuts

## Enable function keys on external keyboards
With non-mac keyboards, the function row controls do not work by default.  
To make it work:
- Go to System Settings -> Keyboard -> Keyboard Shortcuts -> Function Keys
- Enable ```Use F1, F2, etc. keys as standard function keys```

## Switching between windows of the same app:  
`Keyboard` sidenav -> `Move focus to next window`: Hyper + Space

# Other
## No margins on tiled windows
System Settings > Desktop & Dock > Windows > Tiled windows have margins (switch off).  

## Hold key for key repeat
`defaults write -g ApplePressAndHoldEnabled -bool false`  
Then in system settings set `key repeat rate` and `delay until repeat` to fastest values.

## Always show dotfiles in finder
`defaults write com.apple.finder AppleShowAllFiles -bool true; killall Finder`