### Self-Hosting

Self-Hosting this bot is fairly easy. All you need is a decent connection and a good CPU and Memory to handle requests.

We would recommend :  
- a really decent connection.
- at least a dual-core Processor. 1.5-2+ GHz should fit well. However for VPSes, a single core would suffice.
- at least 1GB RAM.
- 10GB of Free Disk space.

You would need the following for the bot to work properly:

- imagemagick

- Node v6.10.0 LTS or Above 

- [Node Version Manager (if Linux)](https://nvm.sh)

- ``build-essential`` for Linux / Visual Studio 2015/2017 or Higher with C++ Tools and Build Tools Installed for Windows (needed by ``node-gyp``)

- Python 2.7.11 or Python 3.4 (or both) for ``node-gyp``

- Git (Optional)

- PM2 or NodeMon

- RethinkDB 

### Running the bot (Git Way)

After all dependencies are installed, Clone this repository

```armasm
git clone https://github.com/awau/Clara.git
```
and head over to the ``src`` folder
```armasm
cd Clara 
cd src

```


### Running the bot (From Releases)

Grab from the Releases page for the latest version and extract it wherever you like


### Installing Node.js dependencies

Install all of the dependencies using
```armasm
npm install --save
```

Then install PM2 /NodeMon (for this, we install pm2)
```armasm
npm -g install pm2
```

Then create your ``config.json`` with the following format: 
(NOTE:Don't include the "comment_xy" fields).
```json
{
  "_comment_debug": "Boolean. True if Debug Stack is needed for Errors. False if simplified is only needed",
  "debug": true,

  "_comment_ibKey": "ibsearch key, used by ibsearch",
  "ibKey": "",

  "_comment_mainPrefix": "Main Prefix",
  "mainPrefix": "?",

  "_comment_osuApiKey": "API key for osu!Related Requests",
  "osuApiKey": "",
  
  "_comment_ownerID": "your own ID. Needed if you need exclusive access",
  "ownerID": "",
  "_comment_maxShards" : "sets the bots maximum shards(default 1)",
  "maxShards": 1,

  "_comment_ytSearchKey": "Key to use youtube search in music.",
  "ytSearchKey": "",

  "_comment_token": "your Bot token",
  "token": ""
}
```
then put it inside your ``src`` folder (However, the config can be detected as long as it is inside the same folder the core files is in, no need to keep the original directory structure)

now test your bot using
```bash
node ./src/bot --harmony
```

## Public Bot

If you hate the long configuration, have no fear, the bot is also hosted publicly to serve you 24/7. You can 
[Invite](https://discordapp.com/oauth2/authorize?client_id=245520198109495296&scope=bot&permissions=36718598) it right away.


If you encounter some issues, do hit us up in the Discord Support server or open up a new Github Issue ticket.