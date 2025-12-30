# 🚀 AuthCore Configuration Documentation (config.conf)

🔐 **AuthCore** is a powerful Fabric server-side authentication mod for **Minecraft 1.21.1**.  
This page fully documents the `config.conf` file (HOCON format) located in `config/authcore/`.

All defaults, recommendations, and server effects are taken directly from the mod's source code.

---

## 🌟 Top-Level Options

| Option             | Type      | Default Value          | 🔹 Description                                                                                  | ✅ Recommended                          | ⚡ Effect on Server                                                                                     |
|--------------------|-----------|------------------------|-------------------------------------------------------------------------------------------------|-----------------------------------------|---------------------------------------------------------------------------------------------------------|
| `version`          | String    | `"1.0.0"`              | Internal config version for automated migrations.                                               | **Do NOT edit manually**                | Used for future updates/migrations. Manual changes may break the mod.                                   |
| `debugMode`        | Boolean   | `false`                | Enables detailed debug logging.                                                                 | `false` in production                   | Great for troubleshooting, but causes log spam on busy servers.                                         |
| `session`          | Object    | *(see below)*          | Player sessions, authentication flow & security thresholds.                                      | Handle with care                        | Directly controls login behavior and security.                                                          |
| `passwordRules`    | Object    | *(see below)*          | Password complexity & hashing rules.                                                            | Strong rules recommended                | Rejects weak passwords → better account security.                                                       |
| `database`         | Object    | *(see below)*          | SQLite or MySQL backend selection.                                                               | SQLite for small/medium servers         | Determines where player accounts are stored.                                                            |
| `lobby`            | Object    | *(see below)*          | Restrictions for unauthenticated ("jailed") players.                                            | Keep most restrictions **enabled**      | Massively improves security by limiting pre-login actions.                                              |
| `commands`         | Object    | *(see below)*          | Permission nodes for all AuthCore commands.                                                     | Adjust per permission plugin            | Controls who can use user & admin commands.                                                             |

---

## ⚙️ Commands Permissions

### Shared Fields (`CommandPermissions`)

| Field                | Type   | Default | Description                                                                                           |
|----------------------|--------|---------|-------------------------------------------------------------------------------------------------------|
| `luckPermsNode`      | String | `""`    | LuckPerms node (e.g. `authcore.admin.reload`). Ignored without LuckPerms.                             |
| `permissionsLevel`   | Int    | Varies  | Vanilla OP level fallback (0–4):<br>• 0 = everyone<br>• 3 = admins<br>• 4 = owners                   |

### 👤 User Commands (default OP level 0)

| Command                | LuckPerms Node                     | Description                                              |
|------------------------|------------------------------------|----------------------------------------------------------|
| `/login`               | `authcore.user.login`              | Required for players to log in                           |
| `/logout`              | `authcore.user.logout`             | Log out of current session                               |
| `/register`            | `authcore.user.register`           | Create a new account (cracked players)                   |
| `/unregister`          | `authcore.user.unregister`         | Delete own account                                       |
| `/changepassword`      | `authcore.user.changepassword`     | Change password                                          |

### 🛠️ Admin Commands (default OP level 3)

| Command                                      | LuckPerms Node                                | Description                                              |
|----------------------------------------------|-----------------------------------------------|----------------------------------------------------------|
| `/authcore reload`                           | `authcore.admin.reload`                       | Reload config without restart                            |
| `/authcore delete player <player>`           | `authcore.admin.deleteplayer`                 | Permanently delete account                               |
| `/authcore list players`                     | `authcore.admin.listPlayers`                  | List all registered accounts                             |
| `/authcore list online-players`              | `authcore.admin.listOnlineModePlayers`        | List connected premium players                           |
| `/authcore list offline-players`             | `authcore.admin.listOfflineModePlayers`       | List connected cracked players                           |
| `/authcore destroy-session <player>`         | `authcore.admin.destroyPlayerSession`         | Force re-authentication                                  |
| `/authcore set-password <player> <pw>`       | `authcore.admin.setPlayerPassword`            | Admin password reset                                     |
| `/authcore whois <username>`                 | `authcore.admin.whoisUsername`                | Detailed player info                                     |
| `/authcore set-mode offline <player>`        | `authcore.admin.setOfflineModePlayer`         | Force cracked mode                                       |
| `/authcore set-mode online <player>`         | `authcore.admin.setOnlineModePlayer`          | Force premium mode                                       |
| `/authcore set-spawn <dim> <x> <y> <z>`      | `authcore.admin.setSpawnLocation`             | Set lobby spawn location                                 |

---

## 🔐 Session Settings

### `session`

| Option                            | Type    | Default                  | ✅ Recommended                          | ⚡ Effect                                                                 |
|-----------------------------------|---------|--------------------------|-----------------------------------------|--------------------------------------------------------------------------|
| `timeoutMs`                       | Int     | `1800000` (30 min)       | 5–60 minutes                            | Session validity duration                                                |
| `cooldownAfterKickMs`             | Int     | `60000` (1 min)          | -                                       | Anti-brute-force cooldown                                                |
| `loginReminderIntervalMs`         | Int     | `8000` (8 sec)           | 10–30 sec                               | Reminder spam frequency                                                  |
| `enableSessions`                  | Bool    | `true`                   | **true**                                | Persist sessions on reconnect                                            |
| `kickAfterSessionTimeout`         | Bool    | `false`                  | `false` (user-friendly)                 | Kick vs. allow instant re-login                                          |
| `sessionFromSameIPOnly`           | Bool    | `true`                   | **true**                                | Prevents session hijacking                                               |

### `session.authentication`

| Option                               | Type    | Default | ✅ Recommended                          | ⚡ Effect                                                                 |
|--------------------------------------|---------|---------|-----------------------------------------|--------------------------------------------------------------------------|
| `maxLoginAttempts`                   | Int     | 8       | Lower for more security                 | Kicks after failed attempts                                              |
| `allowBedrockPlayers`                | Bool    | `false` | Only if using Geyser/Floodgate          | Allows Bedrock clients                                                   |
| `premiumAutoLogin`                   | Bool    | `true`  | `true` on hybrid servers                 | Auto-login legitimate Mojang accounts                                    |
| `allowProxyUsers`                    | Bool    | `false` | `false` (blocks bots)                   | Permits VPN/proxy connections                                            |
| `offlineModeByDefault`               | Bool    | `true`  | `true` for cracked/hybrid               | Unknown names → cracked mode                                             |
| `registerPasswordConfirmation`       | Bool    | `true`  | **true**                                | Prevents registration typos                                              |
| `allowLoginAfterRegistration`        | Bool    | `true`  | **true**                                | Instant login after register                                             |
| `allowCrackedPremiumNames`           | Bool    | `false` | `false` (anti-squatting)                | Blocks cracked use of paid names                                         |
| `blockDuplicateLogin`                | Bool    | `true`  | **true**                                | One session per account                                                  |

---

## 🔑 Password Rules

| Rule                 | Enabled | Min | Max | ✅ Recommendation                              |
|----------------------|---------|-----|-----|------------------------------------------------|
| `upperCase`          | `true`  | 1   | 10  | Keep enabled                                   |
| `lowerCase`          | `true`  | 3   | 10  | Keep enabled                                   |
| `digits`             | `true`  | 4   | 10  | Keep enabled                                   |
| `length`             | Auto    | Sum | Sum | Usually leave auto-calculated                  |
| `allowReuse`         | `false` | -   | -   | **false** – better security                    |
| `passwordHashAlgorithm` | `"argon2"` | - | - | **argon2** (most secure)<br>Alternatives: `bcrypt`, `scrypt`, `pbkdf2` |

> ⚠️ Avoid `sha-512`, `sha-256`, or `md5` – they are insecure for passwords.

---

## 🗄️ Database

| Option                     | Type    | Default                     | Notes                                                                 |
|----------------------------|---------|-----------------------------|-----------------------------------------------------------------------|
| `sqlite`                   | String  | `"authCore-db.sqlite"`      | Simple local file – perfect for most servers                          |
| `mysql.enabled`            | Bool    | `false`                     | Switch to remote MySQL/MariaDB                                        |
| `mysql.host`               | String  | `""`                        | e.g. `"localhost"` or IP                                              |
| `mysql.port`               | Int     | `3364` (usually change to **3306**) | Standard MySQL port                                      |
| `mysql.database/username/password` | String | `""` | Credentials (password stored plain-text → protect file!)       |
| `mysql.ssl`                | Bool    | `false`                     | **Enable** for remote databases                                       |

---

## 🔒 Lobby (Jailed Player Restrictions)

### Main Options

| Option                           | Type             | Default | ✅ Recommended                | ⚡ Effect                                                            |
|----------------------------------|------------------|---------|-------------------------------|---------------------------------------------------------------------|
| `limboConfig.enabled`            | Bool             | `true`  | `true`                        | Teleport new players to limbo                                       |
| `hubConfig.enabled`              | Bool             | `false` | Optional                      | Teleport to hub after login                                         |
| `maxJailedUsers`                 | Int              | 50      | Adjust per server size        | Limits unauth connections                                           |
| `allowChat` / `allowCommands`    | Bool             | `false` | `false`                       | Prevents spam/abuse                                                 |
| `allowMovement`, `allowBlockInteraction`, etc. | Bool | `false` | `false` | Locks down jailed players → high security                           |
| `invisibleUnauthorized`          | Bool             | `true`  | `true`                        | Hides jailed players from logged-in ones                            |
| `applyBlindnessEffect`           | Bool             | `true`  | `true`                        | Forces focus on auth prompt                                         |
| `forceAdventureMode`             | Bool             | `true`  | `true`                        | Prevents block changes                                              |
| `preventDamage` / `preventPlayerDamage` etc. | Bool | `true` | `true` | Full protection for jailed players                                  |

### Teleport Locations (`limboConfig.location` & `hubConfig.location`)

```hocon
location {
  dimension = "minecraft:overworld"
  x = 0.0
  y = 64.0
  z = 0.0
}
```