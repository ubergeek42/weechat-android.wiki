##### Can I hide a buffer in Weechat-Android?

Yes, execute the following in the buffer: `/buffer set localvar_set_relay hard-hide`

##### I'm missing highlights if I leave a buffer open in WeeChat, as it thinks that i'm still reading it

One of the surest ways to mend that is to switch to core.weechat buffer after some period of inactivity:

    /trigger addreplace idle_timer timer 60000;0;0               
    /trigger set idle_timer conditions ${info:inactivity} >= 600 
    /trigger set idle_timer command /buffer weechat              

##### I don't see date change messages

Relay is supposed to generate that message itself. Weechat-Android doesn't, but you can apply the following workaround:

    /set weechat.look.day_change off
    /alias add allhuman /allchan $*;/allpv $*
    /trigger addreplace date-change signal day_changed "" "" "/allhuman /eval /print --\t${date:%A, %B %d}"

You can customize the date (see http://strftime.org/) if you want or add colors (e.g. `${color:240}`)
