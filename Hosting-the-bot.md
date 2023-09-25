# Hosting the bot
Unlike other bots, you can't just invite a Y2DL instance. If you want Y2DL on your server, you need to self-host the bot, or reach out on a instance owner.

## Prerequisites
- A VPS or any platform Y2DL will run
- A Discord bot token
- A YouTube Data API v3 key
- A moderate knowledge of YAML
- And, a positive attitude

## Configuring Y2DL
1. Download the [config file](https://github.com/jbcarreon123/Y2DL/blob/main/Y2DLConfig.yml). Put it on where you put the Y2DL binaries, inside of Config folder.
2. Open it and put the required fields.
3. Save it.

## Running Y2DL
### Windows
1. Double-click the Y2DL.exe file.
  - If you see a Windows SmartScreen prompt, click "More information" then "Run Anyway".
### Mac
1. Open the terminal
2. `cd` to the Y2DL binaries directory
3. Use [`chmod`](https://www.howtogeek.com/669095/how-to-set-file-permissions-on-mac/) to give your account execute perms for `./Y2DL`
4. Run `./Y2DL`
### Linux
#### Using the terminal
1. Open a terminal
2. `cd` to the Y2DL binaries directory
3. Use [`chmod`](https://www.howtogeek.com/437958/how-to-use-the-chmod-command-on-linux//) to give your user account execute perms for `./Y2DL`.
4. Run `./Y2DL`
  - If you want to run Y2DL on the background, run `nohup ./Y2DL &` instead.
#### Using a GUI file manager
1. Open your file manager of choice
2. Go to the Y2DL binaries directory
3. Double click the `Y2DL` file
4. Click 'Execute' or 'Run'

## Checking if it works
- Firstly, your bot should be online.
- You can use `/about y2dl` to check if it works.
- If it didn't say "The application did not respond", then you're good to go!
