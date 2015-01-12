This is a design/brainstorming document for the Public Session Listings feature.

The purpose of the feature is to allow users to announce drawing sessions open to the public and to discover sessions to join, directly from the application.

There are three parts to the feature:

* Session announcement UI and web service client
* Session discovery UI and web service client
* Server that provides a REST API for session listings

## Announcing sessions

Mockup of the host dialog:

[[announce-mockup.png|align=center]]

To announce the session, the user checks the *Announce at* checkbox and selects the list at which the announcement is made from the dropdown box.

More lists can be added from the settings dialog. A list definition consists of two parts: the name which is shown in the dropdown and the API URL.

When the session is started, the client will make a HTTP request to the API to make the announcement. The request is repeated every few minutes to indicate the session is still ongoing, and also when information such as the session title or number of logged in users changes.

## Joining sessions

[[sessionfinder-mockup.png|align=center]]

Clicking on a button in the Join dialog pops up the session finder dialog (mockup above), which fetches
listings from the selected server.

## Server API

The API returns JSON encoded responses and all POST and PUT requests must
have the content type `application/json`.

The given URLs are relative to the API root URL, which is server specific.

### API version

`GET /`

Returns (200 OK):

    {
        "api_name": "drawpile-session-list",
        "version": "1.0",
        "name": "listing name"
    }

When a list is added to Drawpile, it makes a request to this URL to make
sure the API is of the correct type and version.

The `api_name` should be `drawpile-session-list`.
The version uses a semantic versioning scheme. The major number changes when backwards incompatible changes are made, and the minor version when the changes are backwards compatible. E.g. a client for version `1.0` will be able to use API versions `1.1` or `1.9`, but not `2.0`. A client for `1.1`, however, will not be able to use API `1.0`.

The `name` is the name that will be shown in the list selection dropdown.

### Session list

`GET /sessions/`

Returns (200 OK):

    [
    {
        "host": "host address",
        "port": "host port",
        "id": "session ID",
        "protocol": "protocol version",
        "title": "session title",
        "users": number of users,
        "password": true/false (is the session password protected),
        "started": "YYYY-MM-DDTHH:MM:SS" (timestamp in ISO 8601 format)
        "last_active": "YYYY-MM-DDTHH:MM:SS" (last refresh timestamp)
    }, ...
    ]

The `host`, `port` and `id` fields form an unique key.

The following query parameters can be used:

* `?title=substring` filter sessions to those whose title contains the given substring
* <del>`?hashtag=tag1,tag2,...` filter sessions to those whose title contains all of the given hashtags. The '#' character should be omitted.</del> (future)
* `?protocol=version` show only sessions with the given protocol version

### Session announcement

`POST /sessions/`

The request body:

    {
        "host": "host address",
        "port": "host port",
        "id": "session id",
        "protocol": "protocol version",
        "title": "session title",
        "users": user count,
        "password": boolean (is the session password protected),
    }

The `host`, `id`, `protocol` and `title` fields are required. The title may be empty, but this is not recommended. The server may choose to hide untitled sessions.

If the `host` field is left blank, the IP address of the client making the request will be used. This is useful when hosting with the built-in server, as it obliviates the need for the client to do a public IP lookup before sending the announcement.

If no port is specified, the default (27750) is used.

The server may check that the session exists by connecting to the announced host. (Most servers will probably not implement this feature.)

Successful response (200 OK):

    {
        "id": listing ID number,
        "key": "update key"
    }

The update key is a random string that is used as a password when refreshing this session.

Error (422 Unprocessable Entity):

    {
        "error": "Error code",
        "message": "human readable error message",
    }

Possible error codes are:

 * DUPLICATE: session at this host and ID is already listed.
 * LOCALIP: a non-public IP address was given as the host address.
 * CANNOTCONNECT: the server was unable to connect to the host. (Not all servers make this check)
 * BADDATA: invalid data was passed.

### Refreshing an announcement

The announcement should be refreshed every few minutes to let the server know the session is still active. The server should treat all listings whose `last_active` timestamp is older than a certain treshold (TODO how long?) as ended.

`PUT /sessions/:id`

The `id` is the listing ID number. The HTTP header `X-Update-Key` should be set to the update key.

The request body:

    {
        "title": "new title",
        "users": new user count,
        "password": is a password required
    }

Successful response (200 OK):

    {
        "status": "ok"
    }

Error 404 Not Found is returned when the session listing is not found or it has expired.  
Error 403 Forbidden is returned when the listing is found, but the update key is wrong.

### Unlisting an announcement

An announcement is unlisted automatically when it has not been refreshed in a long enough time. It can also be explicitly unlisted with a DELETE call.

`DELETE /sessions/:id/`

Returns 204 No Content on success.  
Returns the same errors as the Refresh call.

## Security

HTTPS should be preferred.

TODO: authentication?
