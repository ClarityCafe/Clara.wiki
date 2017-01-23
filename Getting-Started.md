### Self-Hosting

Self-Hosting this bot is fairly easy. All you need is a decent connection and a good CPU and Memory to handle requests.

You would need the following for the bot to work properly:

- imagemagick

- Node v6.9.4 LTS or Above 

- [Node Version Manager (if Linux)](https://nvm.sh)

- ``build-essential`` for Linux / Visual Studio 2015 or Higher for Windows (needed by ``node-gyp``)

- Python 2.7.11 or Python 3.4 (or both) for ``node-gyp``

- Git (Optional)

- PM2 or NodeMon

After all dependencies are installed, Clone this repository

```armasm
git clone https://github.com/owo-dev-team/owo-whats-this.git

cd owo-whats-this
```
**NOTE** :  Master Branch Cannot be run. Checkout ``refactor`` by entering ``git checkout refactor``.

Or Go to Releases and Download the last known good revision.




Then Install all of the dependencies
```armasm
npm install --save
```

Then install PM2 /NodeMon 
```armasm
npm -g install pm2
```

Then create your ``config.json`` with the following format: 
```json
{
	"token": "",
	"ownerID": "",
	"mainPrefix": "?",
	"osuApiKey": "",
	"owoKey": "",
	"ibKey": ""
}
```
then put it inside your ``src`` folder 

now test your bot using
```bash
node ./src/bot --harmony
```

You may run into trouble in some commands, because they are Work in Progress and are not meant to be used for Production yet. Do not worry about the failing commands, they are skipped on Initialization
