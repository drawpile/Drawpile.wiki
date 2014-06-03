Drawpile 0.9.1 and newer supports SSL secured connections.

## Guide for the security conscious

Use the dedicated server when hosting sessions to enable SSL support. Pay attention to the security status icon which appears in the status bar when connected to a secure server.
Unlike web browsers, Drawpile does not utilize PKI, meaning it considers self signed certificates just as valid as those signed by a certificate authority. Instead, it remembers the certificate associated with each server and warns you if it has changed. This approach makes setting up SSL much easier and also prevents certificate spoofing attacks. The downside is that you are vulnerable to active man-in-the-middle attacks when connecting to a server for the first time.

Hover over the security icon in the status bar to see the connection security level. Possible levels are:

* Unvisited host: this is a previously unseen certificate. Your are protected against passive eavesdropping, but vulnerable to active man-in-the-middle attacks
* Unchanged certificate: the certificate has not changed since the last time you connected. You are vulnerable to consistent man-in-the-middle attacks
* Trusted host: you have marked this certificate as trusted.

## Guide for the paranoid

For best security, distribute the server certificate to all users in some secure manner. The certificate can then be imported as a trusted certificate. Drawpile will refuse unencrypted connections to servers with a trusted certificate and will not permit login if the certificate has changed.

On the server side, use the `-S` parameter to disallow non-secure connections. Make sure Qt 5.3 or newer is installed to enable Forward Secrecy support.

## Using SSL
Drawpile will automatically use SSL on the client side when available. To host a secure session, you must use the dedicated server, as SSL is not (yet) implemented in the built-in server.

First, generate a self-signed certificate and key. For example:

    $ openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 365

Enter your hostname as the Common Name. (Note: when using an IP address rather than a hostname, Drawpile will not check the CN.)
The `key.pem` file must be kept private. The `cert.pem` file contains the public certificate which is used to authenticate the server identity. 

Start the dedicated server like so:

    $ drawpile-srv --ssl-key key.pem --ssl-cert cert.pem -S

Both the key and the certificate parameters must be set for SSL to work. Setting the `-S` parameter disallows unencrypted connections.
