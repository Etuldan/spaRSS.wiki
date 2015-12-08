#How to use the Feed Filter

SpaRSS provides filters per feed. The filter works in the following manner:-

* If there are no **REJECT** rules, all feed entries will be accepted.
* If you put only a single **ACCEPT** rule and nothing else, all entries will still be accepted, due to the above point.
* **ACCEPT** rules have a higher priority than **REJECT** rules.
* Hence, the standard rule setup is to have one **REJECT** rule that rejects all entries, then have multiple **ACCEPT** rule to accept any entries that you don't wish to be rejected.

Visually, you want your rules to be like the following:-

The **REJECT** rule

![](http://i.imgur.com/s5hQiO1.png)

The **ACCEPT** rule

![](http://i.imgur.com/hi6oY1e.png)

The end result:-

![](http://i.imgur.com/V3q5QBg.png)
