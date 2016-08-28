This guide will show you how to set up your relay connections to be encrypted using SSL.  Note: There is currently no certificate validation in this client.
## Configure Weechat
First you will need to create a certificate for weechat to use.  By default this file should be `~/.weechat/ssl/relay.pem`
Create it with the following commands:

    $ mkdir ~/.weechat/ssl
    $ cd ~/.weechat/ssl
    $ openssl req -nodes -newkey rsa:2048 -keyout relay.pem -x509 -days 365 -out relay.pem

Now in weechat, run the command, and verify the response:

    /relay sslcertkey
    relay: SSL certificate and key have been set

Set a password for your relay:

    /set relay.network.password your_strong_password_here

Add an ssl listener for the relay plugin:

    /relay add ssl.weechat 9001

## Configure Weechat-Android
Under `Connection Settings...` set the `Connection Type` to `Weechat SSL`.  Make sure the Relay Host, Port, and Password are correct.  Nothing else is required.

Based on: http://dev.weechat.org/post/2012/07/27/SSL-in-Relay-plugin