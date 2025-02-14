*** 
#### Q: I have a map called `End of Game` in the Map vote

A: Please check your configuration of the `Map Vote` feature. You are using a map with a typo. e.g. `kursk_offensive` instead of `kursk_offensive_ger`

***

#### Q: I have found this `ERROR lib.utils Error: 502` followed by `<head><title>502 Bad Gateway</title></head>`in the logfile

A: Add your VPS IP address in the local `hosts` file to avoid the usage of an external DNS. 

***

#### Q: My bot is not running and I found this in my logfile: `An unexpected error has occurred: '_MissingSentinel' object has no attribute 'call_soon_threadsafe'`

A: You are using **NOT** the Bearer Token. You might using the hash value of the token.

***

#### Q: I found this in my logfile `'Too Many Requests', 'Rate limit reached'`

A: The map vote send all player an in-game message. If you have enabled the Audit Log Webhook of the CRCON you will reach the rate limits from discord for your IP address. You have two opportunities:
1. Disable the Audit Log which is in my point of view a babbling idiot anyway.
2. Setup your map vote as `stealth_vote`

***

