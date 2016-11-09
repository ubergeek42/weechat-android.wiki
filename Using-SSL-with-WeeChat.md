This guide will show you how to set up your relay connections to be encrypted using SSL.

## Configure WeeChat

First you will need a certificate for WeeChat to use. There are multiple ways to obtain a certificate:
- You could use providers that can deliver certificates trusted by your Android system by default.
  Some of them can deliver certificates *for free*, such as [Let's Encrypt](https://letsencrypt.org/). Be aware you will need a domain name and a webserver running on privileged port 80 to obtain a certificate from Let's Encrypt. This topic is out of the scope of this page, please refer to other tutorials such as [this one](https://pthree.org/2016/05/20/weechat-relay-with-lets-encrypt-certificates/) or [this one](https://blog.catpipegrep.com/posts/2016/07/08/getting-started-letsencrypt/).
- Otherwise, you can create a self-signed certificate. It will not be trusted by Android, but you will be able to whitelist it within Weechat-Android.

### Create a self-signed certificate

By default this file should be `~/.weechat/ssl/relay.pem`

```shell
$ mkdir -p ~/.weechat/ssl
$ cd ~/.weechat/ssl
```

There are two scenarios.

- If you connect connection host to a **domain name**, such as `example.org`, run the following:
```shell
$ export HOSTNAME=example.org  # change this to the domain name of the server running WeeChat
$ openssl req -x509 -nodes -newkey rsa:2048 -keyout relay.pem \
    -subj "/O=weechat/CN=$HOSTNAME" -days 365 -out relay.pem
```
- If you set the connection host to a plain **IP address**, such as `192.168.1.2`, run the following:
```shell
$ export IP=192.168.1.2  # change this to the IP of the server running WeeChat
$ openssl req -x509 -nodes -newkey rsa:2048 -keyout relay.pem \
    -subj "/O=weechat/CN=my-weechat" \
    -config <(cat /etc/ssl/openssl.cnf <(printf "\n[v3_ca]\nsubjectAltName = @alternate_names\n[alternate_names]\nIP.1 = \${ENV::IP}")) \
    -days 365 -out relay.pem
```

Now in WeeChat, reload the relay certificate, and verify the response:

    /relay sslcertkey
    relay: SSL certificate and key have been set

If you obtain the following response:

    relay: warning: no SSL certificate/key found

then it means your certificate is invalid. Double-check if the file exists and is valid.

Set a password for your relay:

    /set relay.network.password your_strong_password_here

Add an SSL listener for the relay plugin:

    /relay add ssl.weechat 9001

## Configure Weechat-Android

Under `Connection Settings...` set the `Connection Type` to `Weechat SSL`.  Make sure the Relay Host, Port, and Password are correct.

Upon the first connection, if your certificate is self-signed, you will be greeted with an *Untrusted certificate* dialog, from which you can accept (trust) it.

## Troubleshooting

##### When connecting, I obtain the error “Cannot verify hostname: (something)”
It means your certificate contains the wrong *Common Name* (CN). You should generate a new certificate with the correct *Common Name*. If your relay host is a raw IP address, rather than a domain name, ensure you generate your self-signed certificate using the code stub above, with the right `MYIP` variable.

***

Based on: http://dev.weechat.org/post/2012/07/27/SSL-in-Relay-plugin