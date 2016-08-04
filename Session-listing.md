This is a design document for the Public Session Listings feature.

The purpose of the feature is to allow users to announce drawing sessions open to the public and to discover sessions to join, directly from the application.

There are three parts to the feature:

* Session announcement UI and web service client
* Session discovery UI and web service client
* Server that provides a REST API for session listings

## Definition of terms

* **Server** is the Web server providing the API
* **Host** is the Drawpile server where the session is running
* **Client** is the API consumer (which can be either a Drawpile Client or Server)

## Client

When a session is started, the client will make a HTTP request to the API to make the announcement. The request is repeated every few minutes to indicate the session is still ongoing, and also when information such as the session title or number of logged in users changes.

Note. In this case, *client* refers to the announcer API consumer, which is (or may be) implemented in the Drawpile server, rather than the client application.

When joining a session, the client application makes a call to the listing API
to get a list of available sessions. The listing can be filtered by protocol version and other search parameters.


## Server API

The API returns JSON encoded responses. All POST and PUT requests must
have the content type `application/json`.

The given URLs are relative to the API root URL, which is server specific.

### API version

`GET /`

Returns (200 OK):

    {
        "api_name": "drawpile-session-list",
        "version": "1.1",
        "name": "listing name",
        "description": "listing description",
        "favicon": "favicon URL" (optional)
    }

When a list is added to Drawpile, it makes a request to this URL to make
sure the API is of the correct type and version.

The `api_name` should be `drawpile-session-list`.
The version uses a semantic versioning scheme. The major number changes when backwards incompatible changes are made, and the minor version when the changes are backwards compatible. E.g. a client for version `1.0` will be able to use API versions `1.1` or `1.9`, but not `2.0`. A client for `1.1`, however, might not be able to use API `1.0`.

The `name` is the name that will be shown in the list selection dropdown. The `description` text is a longer description (few sentences at most) of the list.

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
        "usernames": ["list of user names", ...],
        "password": true/false (is the session password protected),
        "nsfm": true/false (Not Suitable For Minors),
        "owner": "username",
        "started": "YYYY-MM-DD HH:MM:SS" (timestamp in ISO 8601 format, UTC+0 timezone)
    }, ...
    ]

The `host`, `port` and `id` fields form a unique key.

The username list may be empty. Password protected sessions will not typically list users.

The following query parameters can be used:

* `?title=substring` filter sessions to those whose title contains the given substring
* <del>`?hashtag=tag1,tag2,...` filter sessions to those whose title contains all of the given hashtags. The '#' character should be omitted.</del> (future)
* `?protocol=version` show only sessions with the given protocol version
* `?nsfm=true` show also sessions tagged "Not Suitable For Minors"

### Session announcement

`POST /sessions/`

The request body:

    {
        "host": "host address",
        "port": "host port",
        "id": "session id",
        "protocol": "protocol version",
        "owner": "username",
        "title": "session title",
        "users": user count,
        "usernames": ["list of user names", ...],
        "password": boolean (is the session password protected),
        "nsfm": boolean
    }

The `id`, `protocol`, `owner` and `title` fields are required. The title may be empty, but this is not recommended. The server may choose to hide untitled sessions.

When the `host` field is omitted or left blank, the IP address of the client making the request will be used.

If no port is specified, the default (27750) is used.

The server may check that the session exists by connecting to the announced host. (Most servers will probably not implement this feature.)

The `owner` field is the name of the user who started the session.

The `nsfm` field is used to inform that the session will contain material not suitable for minors. This tag, once set, cannot be unset. The server may also implicitly apply the tag based on words appearing in the title.

The `usernames` field contains a list of logged in users. This is an optional field. Typically only sessions open to public will provide it.

Successful response (200 OK):

    {
        "id": listing ID number,
        "key": "update key",
        "message": "welcome message" (optional)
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

The announcement should be refreshed every few minutes to let the server know the session is still active.

`PUT /sessions/:id/`

The `id` is the listing ID number. The HTTP header `X-Update-Key` should be set to the update key.

The request body:

    {
        "title": "new title",
        "users": new user count,
        "usernames": ["user name list", ...],
        "password": is a password required (true/false),
        "owner": "session owner's name",
        "nsfm": true
    }

All fields are optional. If the values have not changed since the last refresh, an empty request (`{ }`) can be
sent to just update the `last_active` timestamp.
The NSFM tag can only be added: once set, it cannot be removed.

Successful response (200 OK):

    {
        "status": "ok"
    }

Error 404 Not Found is returned when the session listing is not found or it has expired.  
Error 403 Forbidden is returned when the listing is found, but the update key is wrong.

### Unlisting an announcement

An announcement is unlisted automatically when it has not been refreshed in a long enough time. It can also be explicitly unlisted with a DELETE call.
The HTTP header `X-Update-Key` must be set.

`DELETE /sessions/:id/`

Returns 204 No Content on success.  
Returns the same errors as the Refresh call.

## Security

HTTPS should be preferred.

TODO: authentication?

## History

Version 1.2

 * Added `usernames` field

Version 1.1

 * Added NSFM tag
 * Added "message" field to successful announcement reply

Version 1.0

 * First version