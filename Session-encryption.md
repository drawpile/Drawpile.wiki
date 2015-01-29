<i>This is a work-inprogress design document for an upcoming security feature.
Schneier's Law says, "anyone can create an algorithm he himself can't break",
so if you spot any vulnerabilities or other problems, please send me a note.
</i>

This is a specification document for the session encryption feature for Drawpile
protocol version 4. Session encryption is different from the transport
encryption already in use. Transport encryption (using TLS) protects the
connection between the client and the server, while session encryption will
offer end-to-end security, even against the server.

Protocol v4 divides the messages into Transparent and Opaque types. Bulk
of the message types are Opaque, which the server does not need to understand,
merely pass along in the right order. Therefore, we can encrypt these messages so
only people knowing the right key (the session participants) can read them.

Transparent messages (those that the server must be able to parse or generate)
cannot be encrypted, so session encryption does not offer 100% protection. For
best security, it should be used together with TLS. The combination will protect
you from:

 * Passive listeners
 * Man-in-the-middle attackers (as long as server certificate was acquired in a safe manner)
 * Snooping server admins

However, it will still leak:

 * List of participants (not encrypted and server will naturally see the IP address of each connected client)
 * Activity statistics (message types and lengths, who participated and such)

## Design considerations

Since the majority of messages are very short (often less than 20 bytes,) a
stream cipher should be used to eliminate additional overhead from the encryption.
Protocol v4 specifies that the server does not drop messages means we can use
a synchronous stream cipher.

Unauthenticated stream ciphers are susceptible to active bit flipping attacks.
However, the primary purpose of session encryption is to obscure the session
content rather than protect it from modification, so this is not a major concern.

## Passwords

To make joining and hosting sessions easy, the password is the only piece of information
a user needs. Of course, the password is not used as it is, but the following keys are
derived from it.

 * Session login key: this is used as the login password (this will be sent to the server)
 * User specific symmetric encryption keys

The salt for the login key will be included in the login headers.
The user specific keys are never transmitted, so for them the salt is simply the user ID.

The key derivation function is PBKDF2 with SHA-256 and a key length of 128.

## Encryption

The encryption algorithm is *AES-CTS* (symmetric mode) with a 128 bit key.

Before sending any encrypted message, the client must send an "Initialize encryption"
message (opaque meta) containing its randomly generated CTS nonce.

Only the payload of opaque messages is encrypted.

Note. The message type is part of the unencrypted message header, so there is some
metadata leakage. This could be partially averted by using a special type code for
encrypted messages and including the real type in the encrypted part. However,
many messages have a fixed length, so the payload length could still give them away.
For example, a pen stroke typically starts with an UndoPoint (zero length payload),
followed by PenMoves (length is i*10) and a PenUp (zero length), so even with
encrypted IDs the pattern is obvious, unless random padding is added.

## Login

When hosting a session, the client includes the `encryption` attribute in the command kwargs:

    {
        "loginsalt": "hex encoded salt for deriving the login key",
        "rounds": number of PBKDF2 rounds,
        "version": "v1", (version identifier for encryption method)
    }

Since the server knows nothing about encryption, it will merely pass this along.

When hosting an encrypted session, the client *must* set the session password.
The password should be the login key in hex encoded format.

When joining a session, the presence of the `encryption` field indicates that
encryption is used and the login password should be derived using the given salt.
If the client does not support the encryption method version, the session is treated
as if it had an incompatible protocol version.

