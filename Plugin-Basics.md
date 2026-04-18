# Plugin Basics

Plugins let you extend the bot without modifying core code.

## Core vs Extra Plugins

- Core plugins live in pybot/plugins
- Optional or custom plugins live in plugins_extra

## Plugin Life Cycle

- Loaded automatically on startup
- Can be reloaded via command or Web UI
- Disabled via plugins.disabled in config

## Minimal Command Plugin

```python
from pybot import plugin

@plugin.command("ping", help="Respond with pong")
async def ping(bot, trigger):
    await bot.reply(trigger, "Pong!")
```

## Minimal Event Plugin

```python
from pybot import plugin

@plugin.event("JOIN")
async def on_join(bot, trigger):
    await bot.say(trigger.channel, f"Welcome {trigger.nick}")
```

## Config Vars Pattern

Set in config.yaml:

```yaml
plugins:
  vars:
    myplugin:
      api_key: "replace-me"
      max_items: 5
```

Read in plugin:

```python
cfg = bot.plugin_config("myplugin")
api_key = str(cfg.get("api_key", ""))
max_items = int(cfg.get("max_items", 5))
```
