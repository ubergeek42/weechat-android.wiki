# Via password

Just enter your ssh password in the "SSH tunnel settings". Note however this configuration is not recommendable from a security perspective: if you lose your phone, your SSH password is exposed and can be used to log into the account on the server. See below for more secure alternatives.

# Using a key file

Note: Due to the ssh-library used, ED25519-Keys will not work. RSA works.

Enter the path to an SSH private key file you copied onto your phone. You can use a passphrase to "protect" this key, but as the passphrase is stored on the same device, this does not add much security. The public key corresponding to the referenced private key file must be added to the server's `~/.ssh/authorized_keys` file.

This method has the advantage that you can just remove the phone's public key from the server's authorized_keys file in case your phone gets lost or compromised. Furthermore, you can use options in the authorized_keys file entry to restrict permissions to only what's needed for weechat-android, which is just port forwarding to your relay port. Assuming your weechat relay listens on the same host as the SSH server is on, and the relay port number is 9000, you can use a line like this in `~/.ssh/authorized_keys`:

    no-agent-forwarding,no-X11-forwarding,permitopen="localhost:9000",command="echo 'This account can only be used for weechat relays'" ssh-rsa ...KEY DATA HERE...

You can read more about locking down SSH on this [askubuntu answer](http://askubuntu.com/questions/48129/how-to-create-a-restricted-ssh-user-for-port-forwarding).