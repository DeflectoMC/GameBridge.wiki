# Installing the plugin

You can get the latest version of the GameBridge plugin [on our releases page.](https://github.com/DeflectoMC/GameBridge/releases)

**No further setup is required than simply dropping the plugin into your plugins folder.**

A few seconds after the plugin loads, it will give you your very own server ID with a command to join.

### Configuration

Here is the default config.yml, as of version 0.2.0. **Changing the config is optional but not required.**

```
disable-hosting: false
id-mode: 19
logging: enabled
```

### disable-hosting: [true | false]

While true, the join command for the server will be disabled.
<br>Useful if you want to disable but not delete the plugin.

### id-mode: [10-50]

This controls the length and persistence of your server ID.

If it is set to 10, then the ID will change every time the plugin loads.

Otherwise, the server ID will persist; you can reset it by deleting `plugins/GameBridge/keystore.db`.

### logging: [enabled | verbose | disabled]

Setting logging to `verbose` is only necessary when debugging the plugin.

You should keep it to `enabled` or `disabled` for regular use, to prevent console spam.
