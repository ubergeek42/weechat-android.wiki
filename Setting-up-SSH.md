# Weechat-android settings

Here, we will assume that your relay is set on _example.com_ on port _relayPort_.

The correct settings are then:
* Relay host: localhost
* Relay port: _relayPort_
* Relay password: your relay password, if you set one. This is _not_ your SSH password.
* Connection type: SSH tunnel
* SSH host: _example.com_
* SSH username: the server user corresponding to your password/RSA key 

# SSH authentication methods

## Via password

Just enter your ssh password in the "SSH tunnel settings". Note however this configuration is not recommendable from a security perspective: if you lose your phone, your SSH password is exposed and can be used to log into the account on the server. See below for more secure alternatives.

## Using a key file

Note: Due to the ssh-library used, ED25519-Keys will not work. RSA works.

Enter the path to an SSH private key file you copied onto your phone. You can use a passphrase to "protect" this key, but as the passphrase is stored on the same device, this does not add much security. The public key corresponding to the referenced private key file must be added to the server's `~/.ssh/authorized_keys` file.

This method has the advantage that you can just remove the phone's public key from the server's authorized_keys file in case your phone gets lost or compromised. Furthermore, you can use options in the authorized_keys file entry to restrict permissions to only what's needed for weechat-android, which is just port forwarding to your relay port. Assuming your weechat relay listens on the same host as the SSH server is on, and the relay port number is 9000, you can use a line like this in `~/.ssh/authorized_keys`:

    no-agent-forwarding,no-X11-forwarding,permitopen="localhost:9000",command="echo 'This account can only be used for weechat relays'" ssh-rsa ...KEY DATA HERE...

Note that the hostname or IP specified for "permitopen" must be exactly the same as the relay host in weechat-android; the above line will allow you to connect only to "localhost" (not "127.0.0.1"). You can read more about locking down SSH on this [askubuntu answer](http://askubuntu.com/questions/48129/how-to-create-a-restricted-ssh-user-for-port-forwarding).

# Troubleshooting

If you use, on your weechat relay, a bind_address set to 127.0.0.1, you could end up with a "Wrong password" error upon connection. In this case, check whether your server uses IPv4 or IPv6 internally: ::1 (the equivalent for 127.0.0.1 in IPv6) could end up being rejected.

If Weechat-Android complains about the format of the key, and particularly if `openssl rsa -text -noout -in keyfile` says that is in unable to load private key, you can try running `ssh-keygen -p -m PEM -f keyfile`, which will somehow convert it to a more common format.