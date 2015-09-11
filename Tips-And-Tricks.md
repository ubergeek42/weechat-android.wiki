# Tips and Tricks
Some useful things that might make using weechat android a more pleasant experience. Feel free to edit this page and add your own tips.

## Make weechat switch to the core buffer on inactivity
To help prevent missed messages, switch to core.weechat buffer after some period of inactivity. Credit to @oakkitten

```
/trigger addreplace wa_idle_timer timer 60000;0;0               
/trigger set wa_idle_timer conditions ${info:inactivity} >= 600 
/trigger set wa_idle_timer command /buffer weechat              
```