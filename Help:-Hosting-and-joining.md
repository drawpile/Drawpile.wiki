## Hosting a drawing session

To host a drawing session, select the *Host* item from the *Session* menu.

[[screenshots/hostdialog.png|align=center]]

The session title and password are optional. The title, if set, is shown in the program title bar during the session. If no password is set, any client may join the session.

The session *ID* will be part of the full session URL. If left blank, the server will generate a random ID.

If *Announce at* is checked, drawpile will send the session URL to the selected listing
server where it will be visible to the public. Use this only if you are hosting
a session open to everyone (or use a private listing server.)

The session can be hosted locally on the built-in server or on a remote dedicated server. If the remote server is running on a port other than the default (27750), include the port in the address as well. (E.g. `192.168.1.10:1234`)

[[screenshots/hostdialog_settings.png|align=center]]

The *Settings* tab contains various session settings that you usually don't need to change every time you host a session. All of these settings can be changed afterwards.

When *Allow drawing by default* is not checked, users who log in to the session will be automatically locked. This is useful when hosting a livestream style session where most or all participants are just spectating.

If *lock layer controls* is checked, only session operators are allowed to modify the layer stack (create, delete,reorder or rename layers.)

Dedicated servers may support *persistent sessions*. Normally, the session is removed from the server as soon as the last user leaves it, but a persistent session will remain open for new users to join even after it has become vacant.

Checking *preserve chat* makes chat messages part of the session history. This means users joining later will be able to see what was said before they logged in. See the [[Chat|Help: Chat]] page for details.

Press **Host** to start the session.

Next, you need to let your friends know the host address. The address is shown in the status bar:

[[screenshots/netstatus.png]]

Right click to copy the address to the clipboard. Note that the builtin server typically uses the default port (27750), but if that is not available, a random port is chosen. If a non-default port is used, it is included in the address. (E.g. 192.168.1.10:27751) Instead of just the server address, you can also copy the whole URL of the active session. This is useful when hosting on a dedicated server with multiple simultaneous sessions.

### Dealing with firewalls

Home routers typically come with a [NAT](http://en.wikipedia.org/wiki/Network_address_translation) firewall enabled by default. This means all the computers in the network appear as a single IP address to the Internet. For basic web surfing, this is not a problem, but it makes it difficult for others to connect to you.

There are at least three solutions to the NAT problem:

* Have someone who is not behind a NAT host the session
* Run a dedicated server on a machine not behind a NAT
* Set up port forwarding

Solutions 1 and 2 are not often possible or practical, so that leaves port forwarding. How to set it up depends greatly on which router you have, but in general it goes like this:

1. Go to the router configuration site (Often 192.168.1.1 or 10.0.0.1)
2. Go to the "forwarding" or "virtual servers" page
3. Create a new forwarding entry: port 27750, TCP protocol and the IP address of your computer. (It helps to assign a static IP to your computer, so you don't need to change the forwarding entry later)

If you have a local firewall (Windows firewall, Comodo, McAfee, F-secure, etc.), you need to configure that as well. For more detailed guides, check out [portforward.com](http://portforward.com/).

When hosting from behind a NAT, the address in the status bar is your private network address. For people from the outside Internet to join your session, you need to give out your public IP address. Drawpile 0.7.2 can look up your externally visible IP address automatically using ipecho.net service.

[[screenshots/netstatus_ctx.png]]

Right click on the address and select "Get externally visible IP address" to replace the internal address with the public one.

## Joining a drawing session

[[screenshots/joindialog.png|align=right|float]]

To join a session, select the *Join* action from the *Session* menu.

Enter the address given by the hosting user and your username, then click Join. If the server is running on a port other than the default (27750), the port number should be included in the address.

Checking the *record session* box will automatically start recording. The recording will be placed in the *My documents* (or equivalent) folder.

Press *Find* to browse public sessions listed via the *announce* feature.

It may take some time to get up to speed with the session. If you start drawing and your strokes disappear, it is probably because you haven't caught up yet. The strokes will reappear once the whole session has been synchronized.
