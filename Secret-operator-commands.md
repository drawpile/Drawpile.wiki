The drawpile server supports a few commands which are currently not available via the graphical user interface. The commands are entered via the chat box.

Currently supported "hidden" commands are:

* `/title *new title*`: change session title (this command is available via the UI as well, but people familiar with IRC may like this form better)
* `/maxusers *n*`: Set maximum user limit (does not affect current users)
* `/lockdefault`: Automatically lock new users when they join (this command is sent when hosting a new session and "allow drawing" is unchecked)
* `/unlockdefault`: Don't automatically lock new users
* `/password *pass*`: Change session password. If *pass* is omitted, the password is removed.
* `/force_snapshot`: This is just for debugging. Force the server to generate/request a new snapshot point.
* `/persist`: Put session in persistent mode
* `/nopersist`: Make session non-persistent. The session will be deleted after the last user leaves.
* `/who`: list logged in users
* `/status`: show session status information

For a full list of commands, see the source code for `Client::handleOperatorCommand`.
