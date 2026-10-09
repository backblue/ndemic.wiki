Setup this bot to run on your own is dependent on the version.

## Since 1.3
1. [Download the latest executable in Releases](https://github.com/backblue/ndemic/releases?page=1)
2. [Download bot.txt (and tesseract files if you wish) from here](https://github.com/backblue/ndemic/tree/main/data) and put that into a directory called `./data`
3. Add configuration keys as needed (`TOKEN=`) is required and can be obtained in [discord's developer portal](https://discord.com/developers/applications/). 
4. Rename the file's extension from `.txt` to `.properties`. 
5. In `./data`, add a new folder named `temp`. This folder is required.
6. Run the executable in a terminal window. The rest of the files will be generated as needed. 
7. Highly recommended to enable SQL-based database instead of local files. This bot will auto-generate schemas as needed.

## 1.1.1-1.2.0
1. [Download the latest executable in Releases](https://github.com/backblue/ndemic/releases?page=1)
2. [Download bot.txt (and tesseract files if you wish) from here](https://github.com/backblue/ndemic/tree/main/data) and put that into a directory called `./data`
3. Add configuration keys as needed (`DISCORD=`) is required and can be obtained in [discord's developer portal](https://discord.com/developers/applications/). 
4. Rename the file's extension from `.txt` to `.properties`. 
5. In `./data`, add a new folder named `temp`. For some features, this folder is required.
6. Run the executable in a terminal window. The rest of the files will be generated-as needed. 

## 0.6.x-0.7.3
Compile the executable yourself. **Requires Java 21**
1. Create your bot, and get it's token from here in [discord's developer portal](https://discord.com/developers/applications/) and keep record of the token.
2. Clone the repository and navigate to the root directory of the project. Use `mvn clean compile package` to build an executable.
3. Move your executable jar to the directory of your choice (an empty is preferred).
4. Create a new folder with name `data` in root directory. Copy-paste `rulebook.json`, `modules.json`, `settings.json` and `tasks.json` into that directory, and configure them as you wish.
<br> **It is highly recommended `settings.json` be configurated before you move onto the next step**
5. Set up an SQL database with `userinfo` with the following columns:
```
id (integer)
cacheUsername (string)
lastRefresh (integer)
lastProfileScan (integer)
lastAvatarURL (string)
lastBannerURL (string)
lastCustomStatus (string)
profilePoints (integer)
```
6. Create a new file: `data/keys.properties` and paste the following into it, then configure:
```
TOKEN=
AZURE_SAFETY_ENDPOINT=
AZURE_SAFETY_KEY=
JDBC=
BSKY_DID_TO_FETCH=
BSKY_USER=
BSKY_PASSWORD=
BSKY_REFRESH_MINS=
#BSKY_FOOTER_TEXT=
#BSKY_FOOTER_ICON=
REDDIT_AGENT=<windows:org.backblue.ndemicBot:[version]> (by /u/[your reddit user])

``` 
`AZURE_SAFETY_ENDPOINT` and `AZURE_SAFETY_KEY` is not required if module `profileScanning`/`messageScanning` is not enabled.<br>
Any keys with the prefix `BSKY_` is not required if module `bSkyTracker` is not enabled.

7. If `cache` setting is enabled, create a folder named `cache` in folder `data`.

**Create a new file `bsky.json`**, and paste this into it:
```{"lastTimestamp":""}```<br>
**Create a new file `imageScan.json`**, and paste this into it:
```{}```

8. Optional: If you want to show off some "new features" when `/uptime` is ran, create a new file: `data/news.txt`, and any text in that file will be added to a non-inline field named "What's New"

## v0.6.x
Compile the executable yourself. **Requires Java 21**
1. Create your bot, and get it's token from here in [discord's developer portal](https://discord.com/developers/applications/) and keep record of the token.
2. Clone the repository and navigate to the root directory of the project. Use `mvn clean compile package` to build an executable.
3. Move your executable jar to the directory of your choice (an empty is preferred).
4. Create a new folder with name `data` in root directory. Copy-paste `modules.json`, `settings.json` and `tasks.json` into that directory, and configure them as you wish.
<br> **It is highly recommended `settings.json` be configurated before you move onto the next step**
5. Set up an SQL database with `userinfo` with the following columns:
```
id (integer)
cacheUsername (string)
lastRefresh (integer)
lastProfileScan (integer)
lastAvatarURL (string)
lastBannerURL (string)
lastCustomStatus (string)
profilePoints (integer)
```
6. Create a new file: `data/keys.properties` and paste the following into it, then configure:
```
TOKEN=
AZURE_SAFETY_ENDPOINT=
AZURE_SAFETY_KEY=
JDBC=
BSKY_DID_TO_FETCH=
BSKY_USER=
BSKY_PASSWORD=
BSKY_REFRESH_MINS=
#BSKY_FOOTER_TEXT=
#BSKY_FOOTER_ICON=
``` 
`AZURE_SAFETY_ENDPOINT` and `AZURE_SAFETY_KEY` is not required if module `profileScanning`/`messageScanning` is not enabled.<br>
Any keys with the prefix `BSKY_` is not required if module `bSkyTracker` is not enabled.

7. If `cache` setting is enabled, create a folder named `cache` in folder `data`.

**Create a new file `bsky.json`**, and paste this into it:
```{"lastTimestamp":""}```<br>
**Create a new file `imageScan.json`**, and paste this into it:
```{}```

8. Optional: If you want to show off some "new features" when `/uptime` is ran, create a new file: `data/news.txt`, and any text in that file will be added to a non-inline field named "What's New"

## v0.5.x (and earlier)

Either compile the executable yourself, [or download the JARs here](https://github.com/backblue/ndemic/releases/). **Requires Java 21**

1. Clone the repository and navigate to the root directory of the project. Then compile with `mvn clean compile package`.
2. Move your executable jar to the directory of your choice (an empty is preferred).
3. Create a new folder with name `data`, and copy-paste all the files from `data` into that directory and configure it how you like
4. Set up an SQL database with `userinfo` with the following columns:
```
id (integer)
cacheUsername (string)
lastRefresh (integer)
lastProfileScan (integer)
lastAvatarURL (string)
lastBannerURL (string)
```
5. Create your bot, and get it's token from here in [discord's developer portal](https://discord.com/developers/applications/)
6. Create a new file: `data/keys.properties` and paste the following into it, and then run.
```
TOKEN=
AZURE_SAFETY_ENDPOINT=
AZURE_SAFETY_KEY=
JDBC=
GOOGLE_SAFE_BROWSING_KEY_ENDPOINT=
``` 