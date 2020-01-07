# Setup
## Table of Contents
1. [Requirements](https://github.com/LonnonjamesD/EconomyBot/wiki/Getting-Started!#requirements)
2. [How to setup the bot](https://github.com/LonnonjamesD/EconomyBot/wiki/Getting-Started!#how-to-setup-the-bot)
  - [Token Setup](https://github.com/LonnonjamesD/EconomyBot/wiki/Getting-Started!#token-setup)
  - [Database Setup](https://github.com/LonnonjamesD/EconomyBot/wiki/Getting-Started!#database-setup)
3. [How to run the bot](https://github.com/LonnonjamesD/EconomyBot/wiki/Getting-Started!#how-to-run-the-bot)

## Requirements
- You must have Python 3.6 or later installed
- Library's you'll need
  - asyncio
  - discord.py
  - psutil
  - sqlite3

## How to setup the bot
### Token Setup
Put the zip file in your desktop, unzip it and make sure the folder is called ```EconomyBot```.
Next you have to go into the ```EconomyBot``` folder and make a file called, ```gamertoken.py```; Then you must edit that file you just created and make a ```var``` called ```config``` which is going to looking something like this, ```config = 'TOKENHERE'``` where I put the ```TOKENHERE``` you must changed to **YOUR** token, which you can find out how to get a bot token [here](https://www.writebots.com/discord-bot-token/)!
### Database Setup
You must delete the ```users.db``` and make a new file called the exact same thing.

## How to run the bot
To run the bot you have to do, **WINDOWS:** ```py desktop/EconomyBot/bot.py``` *(DON'T KNOW LINUX THAT WELL SORRY)*.

