### Weechat-Android settings

Assuming your relay runs on `example.com`, port `9000`, and SSH on port `22`, the correct settings are:

* Connection type: `SSH tunnel`
* Relay host: `localhost`
* Relay port: `9000`
* Relay password: your relay password—*not* your SSH password!
* SSH host: `example.com`
* SSH port: `22`
* SSH username: the server user corresponding to your password/RSA key
* Known hosts: output of `$ ssh-keyscan example.com 2>/dev/null`

### SSH authentication methods

#### Password

Simply enter your ssh password in field `SSH password/key passphrase`. Note,
however, that this configuration is not recommendable from a security 
perspective. While the password (as any app data) can't normally be read by 
other apps, if you lose your phone, an attacker might point Weechat-Android to 
their own SSH server and read it.

#### Key file

*Note: Due to the ssh-library used, ED25519-Keys will not work. RSA works.*

Paste from cliboard or use the file chooser to use your key. You can use a 
passphrase for this key, but as the passphrase is stored on the same device in
plain text, this does not add much security. The public key corresponding to the 
referenced private key file must be added to the server's 
`~/.ssh/authorized_keys` file.

This method has the advantage that you can just remove the phone's public key 
from the server's `authorized_keys` file in case your phone gets lost or 
compromised. Furthermore, you can use options in the authorized_keys file entry
to restrict permissions to only what's needed for weechat-android, which is 
just port forwarding to your relay port. Assuming your weechat relay listens on
the same host as the SSH server is on, and the relay port number is 9000, you
can use a line like this in `~/.ssh/authorized_keys`:

    no-agent-forwarding,no-X11-forwarding,permitopen="localhost:9000",command="echo 'This account can only be used for weechat relays'" ssh-rsa ...KEY DATA HERE...

Note that the hostname or IP specified for "permitopen" must be exactly the same
as the relay host in Weechat-Android; the above line will allow you to connect
only to `localhost` (not `127.0.0.1`). You can read more about locking down SSH 
on this [askubuntu answer](http://askubuntu.com/questions/48129/how-to-create-a-restricted-ssh-user-for-port-forwarding).

### Troubleshooting

* If you set `relay.network.bind_address` to `127.0.0.1`, you could end up with a 
“Wrong password” error upon connection. In this case, check whether your server
uses IPv4 or IPv6 internally: `::1` (the equivalent for `127.0.0.1` in IPv6)
could end up being rejected.

* If Weechat-Android complains about the format of the key, and particularly if 
`openssl rsa -text -noout -in keyfile` says that is in unable to load private 
key, you can try running `ssh-keygen -p -m PEM -f keyfile`, which will somehow
convert it to a more common format.