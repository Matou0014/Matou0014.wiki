![Windows](https://img.shields.io/badge/Windows-blue.svg?style=for-the-badge&logo=Windows)
![Python](https://img.shields.io/badge/Python-3.7.3-yellow.svg?style=for-the-badge&logo=Python)

## Table of Contents

- [Prerequisites](#prerequisites)
  * [Discord bot](#discord-bot)
- [Setting up Modmail](#setting-up-modmail)
  * [Starting up Moddail](#starting-up-modmail)
  * [Bat file](#bat-file)
- [Setting up Logviewer](#setting-up-logviewer)
  * [Starting up Logviewer](#starting-up-logviewer)
  * [Bat file](#bat-file-1)
- [Footer](#footer)

***

# Prerequisites
* Download the latest [Modmail](https://github.com/kyb3r/modmail) version.
* Download the latest [Logviewer](https://github.com/kyb3r/logviewer) version.
* Download & Install [Python 3.7.3](https://www.google.com/url?q=https%3A%2F%2Fwww.python.org%2Fdownloads%2Frelease%2Fpython-375%2F&sa=D&sntz=1&usg=AFQjCNE5AnsvnQRXisW-_Uh47wxIzvGDaw).
* Download & Install [MongoDB Community Server](https://www.google.com/url?q=https%3A%2F%2Fwww.mongodb.com%2Fdownload-center%2Fcommunity&sa=D&sntz=1&usg=AFQjCNFU-fpb7xWDrV5bc2uV1EnWlBBGHw).
* Download & Install [Visual Studio 2019 Community](https://www.google.com/url?q=https%3A%2F%2Fvisualstudio.microsoft.com%2Fdownloads%2F&sa=D&sntz=1&usg=AFQjCNFQc48joeCiKDh3TzNYVb4OvvwYQw) with C++ Build tools.
* Create a [Discord application](https://www.google.com/url?q=https%3A%2F%2Fdiscordapp.com%2Fdevelopers%2Fapplications%2F&sa=D&sntz=1&usg=AFQjCNGlHiup7mAt50nnIMKScGCFsKMfJg) for the bot.

### Discord Bot
1. Create an application and give it a name:

![](https://camo.githubusercontent.com/8eb3f9ca595d8b0a72edbf9a967a99919d696238ac5cf7e49ca31efc34282b0e/68747470733a2f2f692e696d6775722e636f6d2f7354736b36777a2e706e67)

2. Add a bot to your application by clicking on `Bot`: 

![](https://camo.githubusercontent.com/6e4febc3879f081992e0958a59d3c6bc1587e7a6253e3b30207564721715c495/68747470733a2f2f692e696d6775722e636f6d2f364d696b6b59712e706e67)

3. Obtain a token and customize your bot:

![](https://camo.githubusercontent.com/2a56ef972f33521b811dc15d4af913bbe819e37b21eede9c3d71d2de606c0b4a/68747470733a2f2f692e696d6775722e636f6d2f7738615232624b2e706e67)

4. Enable privileged intent:

![](https://camo.githubusercontent.com/4d62799bdbbb26f2007f8f1ff758e967b3a247482c9ff1e6f370d8ce96360fd6/68747470733a2f2f692e696d6775722e636f6d2f4f635a386134332e706e67)

5. Get a link to invite your bot:

![](https://camo.githubusercontent.com/325905e9e47c80d5e987afaf71e0f7cade88737c0957ff2d7d276b95fbea375c/68747470733a2f2f692e696d6775722e636f6d2f654b38675162662e706e67)

6. Pre-configure your bot permissions:

![](https://camo.githubusercontent.com/5c83a9f8b91a6a37665bb3e3d1d5042f793d327970aeb0a513ecd814c54fe7b7/68747470733a2f2f692e696d6775722e636f6d2f4b5436746858782e706e67)

7. Finally, invite your bot into your Discord server:

![](https://camo.githubusercontent.com/0e190f2eb4d5ec21e89bd1b43f6e68a34f5adb4e3d8b7846bc4d19584d94f7ef/68747470733a2f2f692e696d6775722e636f6d2f694151327530772e706e67)

# Setting up Modmail
1. Open the folder where you extracted Modmail.
2. In that folder you will find a file named `.env.example`.
3. Open that file in any IDE of your choice.
4. Edit the following values:
```
TOKEN=Your Discord bot token.
LOG_URL=http://<Host>:<Port>.
GUILD_ID=The ID of the server that Modmail will operate in.
OWNERS=The ID of the bot owner, if there are more than one owner, separate the IDs with a coma.
MONGO_URI=mongodb://localhost:27017/?readPreference=primary&appname=MongoDB%20Compass&ssl=false
```

* The **host** is your public IP address.
* The **port** must be something not yet used by your machine and it must be forwarded to the internet in order for anyone to access a log otherwise only you will be able to see the log on the machine you are hosting the bot on.
5. Save your modified file and rename it to `.env.`. **If the extension of the file is `.txt` you must select "All Files (\*.*)" when saving it.**

## Starting up Modmail
1. Open a command prompt with administrator privileges.
2. Type the following commands:
```
cd path/to/modmail
```
```
py -3.7 -m pip install pipenv && py -3.7 -m pipenv install
```
```
py -3.7 -m pipenv run python bot.py
```
### Bat file
I recommend you create a shortcut on your desktop so that you can start Modmail without typing anything. In order to do that follow these simple instructions:
1. Make a new `.txt` file on your desktop.
2. Open that file in any IDE of your choice.
3. Edit the following values:
```
cd path/to/modmail
py -3.7 -m pipenv run python bot.py
pause
```
4. Save your modified file as a `.bat` file.
5. Now you can start Modmail without typing anything!

# Setting up Logviewer
1. Open the folder where you extracted Logviewer.
2. In that folder you will create a file named `.env.`. **If the extension of the file is `.txt` you must select "All Files (\*.*)" when saving it.**
3. Open that file in any IDE of your choice.
4. Add the following values:
```
PORT=A custom port that must be something not yet used and it must be forwarded to the internet in order for anyone to access a log otherwise only you will be able to see the log on the machine you are hosting the bot on.
HOST=Your machine IP address, you can check what is is by opening a command prompt and typing "ipconfig".
MONGO_URI=mongodb://localhost:27017/?readPreference=primary&appname=MongoDB%20Compass&ssl=false
```
5. Save your modified file.

## Starting up Logviewer
1. Open a command prompt with administrator privileges.
2. Type the following commands:
```
cd path/to/logviewer
```
```
pip install pipenv 
```
```
pipenv install
```
If there are any missing dependency error simply run `pipenv install <missing_dependency>`
```
pipenv run python app.py
```

### Bat file
Just like we did with Modmail, you can create a shortcut for Logviewer. Repeat the following steps:
1. Make a new `.txt` file on your desktop.
2. Open that file in any IDE of your choice.
3. Edit the following values:
```
cd path/to/modmail
pipenv run python app.py
pause
```
4. Save your modified file as a `.bat` file.

# Footer
If you need any support with Modmail do not contact me, contact the Modmail support team on Discord or by creating an issue on the **official Github repository**.

All credits goes to the Modmail team, this guide was inspired by Taki’s Guide to Host Modmail Locally.