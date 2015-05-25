This document applies both to the current protocol version and the planned v4 revision.

[[images/login-flowchart.png]]

The above diagram illustrates the login process.

## Initial handshake

When the connection is first opened, the server initiates the handshake by
sending a greeting message. The greeting identifies the server as a Drawpile
server and includes the protocol (major) version number and optional flags.

Possible flags are:

 * `MULTI` - the server can host multiple sessions
 * `HOSTP` - a password is needed to host new sessions
 * `TLS` - the server supports TLS
 * `SECURE` - client MUST upgrade the connection to TLS before login can proceed
 * `PERSIST` - the server supports persistent sessions (i.e. sessions that are not deleted when the last user leaves)
 * `IDENT` - non-guest access is supported
 * `NOGUEST` - users MUST authenticate with a password

If the client is not compatible (mismatching major version or does not support
required extensions), it must disconnect.

If the client and server both support it, TLS should be initiated.
If the `SECURE` flag was set, the server will not let the client proceed until
the connection has been upgraded.
To initiate, the client sends the command `STARTTLS`. The server, upon receiving the
command, responds with a `STARTTLS` of its own and calls `startServerEncryption()` (or the equivalent).
The client starts clientside encryption when receiving the server's STARTTLS.

## Identification

Before the login can proceed any further, the client must identify itself.
If the `IDENT` flag was present, authenticated logins are possible and a password
can be supplied. If `NOGUEST` flag was used, a password *must* be used.

Possible responses to an ident command are:

 * Ok: user was identified (as a guest or authenticated user)
 * Retry: Password is needed (reserved username: guest login not possible with this name)
 * Error: Password incorrect
 * Error: Invalid username
 * Error: User is banned

On succesfull authentication, the user is also given a set of flags:

 * Moderator: user has moderator privileges and may log in to any (unencrypted) session, even if password protected
 * Host: user is allowed to host sessions without needing a password

## Session listing and selection

Once the client has identified itself, the server will send a list of available sessions and the server title.
The server will continue to update these until the client has made a selection.
A session line contains the following information:

 * ID
 * Protocol minor version (must match the client's version)
 * Number of users
 * Name of the session's founder
 * Title
 * Flags
    * Session is password protected
    * Session is closed (does not accept new users at the moment)
    * Session is persistent (will not disappear when last user leaves)

The client can either join an existing session or host a new one.

To join a session, the client send the join command and the session password, if needed.

When hosting a new session, the client must provide the following:

 * Custom ID (optional. If not provided, the server will generate a random one.)
 * Protocol minor version number
 * Hosting user's ID (the client may specify this since it will upload the initial state later)
 * Hosting password (if needed)
 * Session password (v4 only)
 * Crypto settings (v4 only)

If the join/host request was successful, the server will respond with an OK
message that includes the session and user IDs assigned to the client.

Possible joining errors are:

 * No such session was found
 * Session is closed
 * Incorrect session password

Possible hosting errors are:

 * Incorrect hosting password
 * Session ID already in use

Right after the login OK is message is sent, the server moves the client to the
session. A newly created session starts out in an "initialization" state. The hosting
client must upload the initial session snapshot to finalize the session. Until the snapshot
is fully uploaded, all user input is held in a buffer. If the host logs out without finishing
the initialization, the session is terminated.

