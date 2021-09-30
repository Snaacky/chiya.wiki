`config.yml` continues some values that are required for Chiya to start and run properly without erroring. This guide serves to help you properly configure your config properly and explain what the various values mean and do.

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
database:
  type: "mysql"
  host: "127.0.0.1"
  database: "chiya"
  user: "user"
  password: "password"
  root_password: "securepassword"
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
| muted | integer | ID for the role given to muted users, should be configured server-side to disallow send message permissions.
| restricted | integer | Whether or not the bot should use the messages intent. More information: https://discordpy.readthedocs.io/en/stable/intents.html 
| vip | integer | Whether or not the bot should use the guilds intent. More information: https://discordpy.readthedocs.io/en/stable/intents.html 
| nitro_booster | integer | Whether or not the bot should use the bans intent. More information: https://discordpy.readthedocs.io/en/stable/intents.html

