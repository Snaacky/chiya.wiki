Your `config.yml` file will hold variables that are needed for Chiya to properly function but aren't necessarily required for the bot to startup. You should configure Chiya before running the bot for the first time. This guide serves to help you properly configure the bot properly and explain what the various values mean and do.

Your final `config.yml` will look something like this:
```yaml
guild_ids: [000000000000000000]
emoji_guild_ids: [000000000000000000]
bot:
  token: "your_discord_secret"
  prefix: "!"
  log_level: "DEBUG"
  intents:
    messages: True
    guilds: True
    members: True
    bans: True
    reactions: True
  case_insensitive: True
  sync_commands: True
  sync_on_cog_reload: False
roles:
  staff: 000000000000000000
  trial_mod: 000000000000000000
  muted: 000000000000000000
  restricted: 000000000000000000
  vip: 000000000000000000
  nitro_booster: 000000000000000000
categories:
  tickets: 000000000000000000
  moderation: 000000000000000000
  logs: 000000000000000000
  development: 000000000000000000
channels:
  moderation: 000000000000000000
  mute_log: 000000000000000000
  ticket_log: 000000000000000000
  nitro_log: 000000000000000000
reddit:
  subreddit: "animepiracy"
  channel: 000000000000000000
  poll_rate: 5
  client_id: "client_id"
  client_secret: "your_secret_token"
  user_agent: "Chiya:v1.0.0 (for /r/animepiracy)"
```

Starting at the top:
```yaml
guild_ids: [000000000000000000]
emoji_guild_ids: [000000000000000000]
```

| Variable    | Type             | Description |
| ----------- | -----------      | ----------- |
| guild_ids   | List of integers | Server IDs that will be able to run commands. Currently only the first server listed will have functioning commands. |
| emoji_guild_ids | List of integers | Server IDs that will be used to store emojis used throughout the bot to avoid cluttering up the main server. |

Moving onto the `bot` section:
```yaml
bot:
  token: "your_discord_secret"
  prefix: "!"
  log_level: "DEBUG"
  intents:
    messages: True
    guilds: True
    members: True
    bans: True
    reactions: True
  case_insensitive: True
  sync_commands: True
  sync_on_cog_reload: False
```

| Variable    | Type             | Description |
| ----------- | -----------      | ----------- |
| token   | string | Bot token generated from https://discordapp.com/developers/ 
| prefix | string | Prefix that will be used for commands that aren't slash commands, e.g `!` for `!u eval`
| log_level | string | Filter to control verbosity of logs, supports `NOTSET`, `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, or `CRITICAL` 
| messages | boolean | Whether or not the bot should use the messages intent. More information: https://discordpy.readthedocs.io/en/stable/intents.html 
| guilds | boolean | Whether or not the bot should use the guilds intent. More information: https://discordpy.readthedocs.io/en/stable/intents.html 
| bans | boolean | Whether or not the bot should use the bans intent. More information: https://discordpy.readthedocs.io/en/stable/intents.html
| reactions | boolean | Whether or not the bot should use the reactions intent. More information: https://discordpy.readthedocs.io/en/stable/intents.html 
| case_insensitive | boolean | Whether the bot should listen for case insensitive commands, e.g `!u eval` vs `!u eVaL`
| sync_commands | boolean | Whether the bot should sync the commands to Discord on load. Set to `False` for development and `True` in production.
| sync_on_cog_reload | boolean | Whether the bot should sync the commands to Discord on cog reload. Set to `False` for development and `True` in production.

Moving onto the `roles` section:
```yaml
roles:
  staff: 000000000000000000
  trial_mod: 000000000000000000
  muted: 000000000000000000
  restricted: 000000000000000000
  vip: 000000000000000000
  nitro_booster: 000000000000000000
```

| Variable    | Type             | Description |
| ----------- | -----------      | ----------- |
| staff | integer | ID for the role given to staff, gives access to moderation commands. 
| trial_mod | integer | ID for the role given to trial mods, gives access to moderation commands. 
| muted | integer | ID for the role given to muted users, role should be configured to disallow send message permissions.
| restricted | integer | ID for the role given to restricted users, role should be configured to disallow image sending and embeds.
| vip | integer | ID for the role given to VIP users, used for pinging staff when VIPs open a /ticket.
| nitro_booster | integer | ID for the role given to nitro boosters, used for various embeds on boosting events.

Moving onto the `categories` section:
```yaml
categories:
  tickets: 000000000000000000
  moderation: 000000000000000000
  logs: 000000000000000000
  development: 000000000000000000
```

| Variable    | Type             | Description |
| ----------- | -----------      | ----------- |
| tickets | integer | ID for the tickets category, used for blocking /purge in moderation channels and storing tickets logs.
| moderation | integer | ID for the tickets category, used for blocking /purge in moderation channels.
| logs | integer | ID for the tickets category, used for blocking /purge in moderation channels.
| development | integer | ID for the tickets category, used for blocking /purge in moderation channels.

Moving onto the `channels` section:
```yaml
channels:
  moderation: 000000000000000000
  mute_log: 000000000000000000
  ticket_log: 000000000000000000
  nitro_log: 000000000000000000
```

| Variable    | Type             | Description |
| ----------- | -----------      | ----------- |
| moderation | integer | ID for the moderation channel, used for sending temporary mod action expirations notices.
| mute_log | integer | ID for the tickets category, used for blocking /purges.
| ticket_log | integer | ID for the tickets category, used for blocking /purges.
| nitro_log | integer | ID for the tickets category, used for blocking /purges.

Moving onto the `reddit` section:
```yaml
reddit:
  subreddit: "animepiracy"
  channel: 000000000000000000
  poll_rate: 5
  client_id: "client_id"
  client_secret: "your_secret_token"
  user_agent: "Chiya:v1.0.0 (for /r/animepiracy)"
```

| Variable    | Type             | Description |
| ----------- | -----------      | ----------- |
| subreddit | string | The name of the subreddit to be monitored.
| channel | integer | The ID of the channel used for sending new post notifications.
| poll_rate | integer | The amount of time between polling for new subreddit posts in seconds.
| client_id | string | Client ID generated from https://www.reddit.com/prefs/apps/
| client_secret | string | Client secret generated from https://www.reddit.com/prefs/apps/
| user_agent | string | Custom user agent for your bot, see https://github.com/reddit-archive/reddit/wiki/API

Note that the Reddit functionality can be disabled by leaving any of the above variables commented out as all are needed to function properly.

Moving onto the `database` section:
```yaml
database:
  type: "mysql"
  host: "127.0.0.1"
  database: "chiya"
  user: "root"
  password: "your_password"
  root_password: "your_super_secure_password"
```

| Variable    | Type             | Description |
| ----------- | -----------      | ----------- |
| type | string | The type of database to use, supports `mysql` and `sqlite`
| host | string | The IP address of the server for the database, usually `127.0.0.1` (MySQL only) 
| database | string | The name to be used for the database.
| user | string | The username to authenticate with. (MySQL only)
| password | string | The password to authenticate with. (MySQL only)
| root_password | string | The root password. 

Switching between SQLite and MySQL is as simple as changing the type and commenting out or uncommenting the relevant fields depends on what you're planning on using. In the case of SQLite, you only need `type` and `database` uncommented, whereas MySQL requires all variable to be uncommented. Chiya will automatically generate any missing tables or columns on load.