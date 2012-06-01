## Configure Stunnel
Follow the guide here to create the certificates and setup stunnel:
http://www.datenzone.de/blog/2012/01/using-ssltls-client-certificate-authentification-in-android-applications/

Make sure when generating the p12 file that you don't change the `-caname "Server"` part.
Copy the p12 file to somewhere on your sdcard(I put mine in /sdcard/client.p12, i.e. the root of my sdcard)

## Configure weechat-android
* Open preferences, and go into Miscellaneous Settings.
* Set the `Stunnel Certificate File` to the path to your .p12 file you copied earlier.  Something like `/sdcard/client.p12`
* Set the `Stunnel Password` to the password you choose when creating your certificate.
*Make sure the port you are connecting to is the port stunnel is listening on, not the port weechat is listening on.
* Connect!  You now have an encrypted connection to your weechat.

## Credits
Major credit to pierrezurek for contributing the code to make this happen.
https://github.com/pierrezurek