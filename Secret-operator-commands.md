The drawpile server supports a few commands which are currently not available via the graphical user interface. The commands are entered via the chat box.

Currently supported "hidden" commands are:

* /op *userId*: grant operator privileges
* /deop *userId*: revoke user's operator privileges
* /close: disallow new logins
* /open: allow new logins
* /title *new title*: change session title (this command is available via the UI as well, but people familiar with IRC may like this form better)
* /maxusers *n*: Set maximum user limit (does not affect current users)
* /lockdefault: Automatically lock new users when they join (this command is sent when hosting a new session and "allow drawing" is unchecked)
* /unlockdefault: Don't automatically lock new users
* /password *pass*: Change session password. If *pass* is omitted, the password is removed
* /force_snapshot: This is just for debugging. Force the server to generate/request a new snapshot point.