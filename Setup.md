Set up this bot to run on your own is dependent on the version.
## v0.5.x and earlier

Either compile the executable yourself, [or download the JARs here](https://github.com/backblue/ndemic/releases/). **Requires Java 21**

1. Clone the repository and navigate to the root directory of the project. Then compile with `mvn clean build`.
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