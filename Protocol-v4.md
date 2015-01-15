Protocol v. 4
-------------

This is a design/brainstorming document for the third redesign of the Drawpile protocol. Implementation is tentatively slated for Drawpile 2.0 or later.
The goals of this redesign are:

 * Better decoupling of client features from the server
 * Improved client version-agnostism
 * Groundwork for semi-trusted servers
 * Simplified and more robust server implementation

In the current protocol version, messages are divided into two types: *Meta* and *Command*.
Command messages are used to modify the drawing board, while Meta messages are used
for things such as user login notifications and ACL changes.
The server is also responsible for upholding access controls by filtering
out commands from locked users or to locked layers. This naturally means the
server must keep partial track of the drawing board state (which layers exist)
to correctly filter the commands.

This causes several problems:

 * Code duplication: the server needs implementations of layer creation, deletion, undo, etc. commands
 * More potential bugs due to the above
 * Coupling: the server must be able to parse Command messages, which means the client and server must support the exact same protocol

The new protocol divides the Meta message type into two: *Control* and *Meta*.
Control messages are used only between the client and server and are never
added to the session history. The new Meta type is the set of messages that
are not Commands, but are to be included in the history (i.e. are *recordable*),
such as user login/logout notifications and chat messages.

All message types are also divided into two categories: *Transparent* and *Opaque*.
Transparent messages include all Control messages and some Meta messages.
The rest of Meta and all of Command messages are Opaque.

Transparent messages are those messages the server must be able to parse
or generate. (Administration commands, user login notifications, etc.)
Opaque messages are those the server does not need to deserialize, but can
treat as binary blobs. It is enough that the server adds the opaque messages
to the session history and distributes them in a consistent order.

However, the server is allowed to validate Opaque messages and disconnect
misbehaving clients if it knows the protocol version, but clients MAY NOT
rely on this and MUST perform validation themselves.

With the new message types, the protocol version scheme also changes. The new
scheme is `X.Y.Z`, where X is the protocol major version, Y is the recording
major and Z is the minor version. A client and server must share the X version
to communicate, but a server can simultaneously support clients with different
Y.Z versions. All clients in a session must share the exact version number.
Y.Z is used as the recording version format.

Change in the X number indicates changes to Transparent messages or other
modifications to server/client communication.
A change in Y indicates changes to recordable messages. Change in Z means
the protocol itself has not changed, but drawing by clients with different
versions in the same session would not appear the same.

## The new message categorization

[[images/protocol4_types.png|align=center]]

 * Control
   * Server message (new)
   * Expect n more bytes
   * Graceful disconnect notification
   * Ping
   * Session config
   * Initial snapshot
   * Report abuse (new)

 * Meta (transparent)
   * User join
   * User leave
   * Session title (must be transparent so the title can be listed in session selector)
   * Session ownership (new)

 * Meta (opaque)
   * Chat (server message separated to its own message type)
   * Layer ACL
   * User ACL (new)
   * Interval
   * Move pointer
   * Marker

 * Command
   * No changes

In the previous version, the message type identified whether they belong to Meta or Command types. In the new version, the server cares only whether a message is Transparent or Opaque, while the client is still more interested in the Meta/Command division.

As before, the range of type numbers is 0..255:

* 0..31: Control messages (transparent)
* 32..63: Meta messages (transparent)
* 64..127: Meta messages (opaque)
* 128..255: Command messages (opaque)

This is similar to the division in the old protocol where 0..127 were Meta messages and 128..255 Command messages. Messages in range 32..255 are recordable.

## Removed features

The following old commands are removed:

 * Login handshake: replaced by Server Message command
 * User Attributes: replaced by User ACL and Session ownership.
   Immutable flags (such as Mod and Auth) are moved to Join message.

In the new protocol, the Snapshot message may only be used during
session initialization. Previously, a new snapshot could be constructed
at any time. The value added by this feature is dubious while the increased
complexity to support it is obvious. Perhaps the biggest burden imposed by
this feature is the requirement to track undo history to prevent
undos that cross snapshot points. This is no longer even possible with
opaque command messages.

## Message format

Even though the server does not have to understand opaque messages, it
should still enforce context IDs to prevent users from impersonating each other.
To this end, the context ID is moved to the message envelope:

    struct Message {
        uint16_t payloadLength;
        uint8_t messageType;
        uint8_t contextId;
        char *payload;
    };

As before, ID 0 is reserved for the server itself and clients that have
not yet joined a session.

When a pre-v4 client connects to a server, it will interpret the new contextId
byte (which is always zero during login) as the first byte of the message payload.
Since the login payload is a UTF-8 encoded string, the zero byte will cause the
string to be interpreted as zero length. The client will display a
"unsupported server" message and disconnect.

## Access controls

[[images/protocol4_acl.png|align=right]]

From the client perspective, the biggest change is how access controls are handled.
Previously, the server was the one solely responsible for enforcing user locks.
However, now that the command data is opaque and the server no longer tracks
the session state, locking must be performed on the client side.

This is accomplished by an ACL filter that sits between the network client and
the state tracker. The filter maintains its own state (general user locks and
layer ACLs) and drops incoming messages from locked users or that target locked
layers.

Note that the ACL filter is used only when receiving data from the network.
In case of session recordings, the recording is assumed to be prefiltered.
(TODO: this means serverside recordings must be filtered before they can be used.)

ACL changes are accepted from users designated as operators (session owners.)
Session ownership is assigned with the new *Session owner* message. This message
can be sent by other operators or by the server itself when it assigns initial
ownership to the first user.

Clients that continuously misbehave (send commands even though they should
know they are locked or send invalid data) can be automatically reported
to the server using the *Report abuse* message. How the server responds is
up to the implementation, but typically it should kick users reported 
by the majority of session participants.

## Semi-trusted server

Since the server does not need to know about the content of opaque messages,
they can be encrypted. The server will naturally know something about the session, such as who participated in it and how much, hence semi-trusted.

This functionality is out of scope for this document, but the protocol should be
designed to accomodate this feature.

## Changed messages

With the exception of the context ID move, most of messages remain unchanged
from the previous protocol version.


### Server message

The server message replaces both the login message type and the *OPCMD* type Chat messages.
Server messages are now JSON encoded.

Messages sent by the client typically take this form:

    {
        "cmd": "command name",
        "args": [ ... ],
        "kwargs": { ... }
    }

The args is a list of positional arguments and kwargs is a map of named arguments. Both are optional.

The typical form for messages sent by the server is:

    {
        "type": "message",
        "error": "error code" (when type="error"),
        "message: "message contents or human readable error message"
    }

Possible types are:

 * **message**: a generic message (typically shown in the chat window)
 * **alert**: an alert type message (typically shown in the alert popup balloon)
 * **error**: an error message (in response to a command)
 * **result**: output of a successfull command

### Login

The login messages are fairly straightforward conversions of the old login messages to JSON.

For example, session list is updated with:

    {
        "title": "server title",
        "update_sessions": [
        {
            "id": "session ID",
            "protocol": "protocol version",
            "users": user count,
            "founder": "user name",
            "title": "title",
            "password": true,
            "closed": true,
            "persistent": true
        }, ...
        ],
        "remove_sessions": ["id 1", "id 2", ...]
    }

To host a new session, the client sends:

    {
        "cmd": "host",
        "kwargs": {
            "id": "custom session ID" (optional),
            "protocol": "protocol version",
            "user_id": desired user ID (1-255),
            "password": "session password" (optional),
            "host_password: "hosting password" (if needed)
        }
    }

And to join a session:

    {
        "cmd": "join",
        "args": ["session ID"],
        "kwargs": {
            "password": "session password" (if needed)
        }
    }

The response to a successful host/join command is:

    {
        "status": "joined",
        "session": "session ID",
        "user": user ID (1-255)
    }

### Report abuse

This is a new command. It is used to report misbehaving clients to the server.

Since the majority of message types are now opaque, the server cannot identify clients
who are spewing garbage. Upon receiving invalid data, or an excessive amount of commands
despite being locked, a client should report the culprit to the server.

Some initial ideas:

 * Quorum: majority of clients must report abuse before action is taken
 * Operator immunity: prevent use of abuse report to take over sessions
 * Weighted votes: should operators' report be worth more than one vote?
 * Is this needed at all? Operators can kick users directly.
 * Perhaps useful for autobanning repeat offenders?

### Session ownership

Previously, session ownership/operator status was assigned with the User Attributes command,
which is now removed.

The payload of the SO message is a list of context IDs. The list implicitly
contains the ID of the user sending the message (i.e. users cannot deop themselves)
The new operator list replaces the existing one.

The SO message is accepted only if it is sent by another session owner, or the server itself.
Since this message is in the Transparent part of the protocol, the server should drop SO
messages from users who are not operators.

