The built-in chat panel can be toggled on and off via the *View->Chat* menu item (Alt+C) or by dragging dragging the separator handle.

The chat messages are sent to the current users of the session. (Prior to version 0.9.2 the messages were stored as part of the session.) If you want to make an announcement that will be shown to users logging in later, prefix the message with `/!`. For example:

    /!Hello and welcome to a Drawpile test session!

The chat panel can also be used to input various commands. Commands all start with a `/` (if you want to send a message starting with /, just add a space before the slash.)
All users can use the following commands:

    /!     - make an announcement
    /clear - clear the chat window

Other commands are usable by session operators only. Most of these commands are typically used via the GUI, but some may prefer the IRC style interface.

    /lockboard, /lockboard off        - (un)lock the drawing board
    /persistence on, /persistence off - enable/disable session persistence
    /title new title                  - change session title
    /password new password            - change or remove session password
    /help                             - show all available operator commands
