<a href="https://fullstacc.fun"><img src="https://fullstacc.fun/hero.svg" alt="FullStacc Radio — Night Shift 24/7. Listen live." width="100%"></a>

▶ **[Listen live — FullStacc Radio 24/7](https://fullstacc.fun)** · [Embed the player](https://fullstacc.fun/embed) · [Stream URL](https://fullstacc.fun/stream)

---

If you found this repo useful, consider clicking the sponsor button near the top :) Sponsoring via GitHub is as little as $1/month and if you do not use banks or credit cards, there are crypto links included :)<br /><br />
If you found rhis repo useful, consider clicking the sponsor button near the top :)
 
 # bitmexfibbmarginmonster
 
 Consider using my Aff link:
 
 https://www.bitmex.com/register/VRBFuQ
 
 
1. Get Heroku (free for one app)
2. Get MongoDB Atlas (free tier)
3. Set the following vars in settings -> reveal config vars on Heroku:
4. Fork this Github repo, connect Heroku to Git and build.
5. Every time you change the code (or on initial setup), press more -> restart all dynos to restart the app.

a. startBtc - how many Sats you start with  
b. apikey - your key  
c. apisecret - your secret  
d. mongodb - your MongoDB connect URL. Remember to set your username/pass and an IP config of 0.0.0.0 - it'll look like this: mongodb+srv://jare:PasSWORD@cluster0-8dygf.mongodb.net/test?retryWrites=true  
e. thedatabase - a unique string for your database on MongoDB. It'll create if not exists. If the App does wonky things, reset this var and restart.  
