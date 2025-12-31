# AuthCore Wiki 🛡️

**AuthCore** is a lightweight, server-side-only authentication mod for Fabric servers running **Minecraft 1.21.1**.  
It lets you run in offline mode while still protecting player accounts with passwords, sessions, strong hashing, and a secure lobby system. Perfect for cracked/hybrid servers that don't want to be a free-for-all 😏.

**Key features**:
- Premium auto-login support
- Strong password rules & Argon2 hashing
- Session management with IP binding
- Full lobby restrictions (blindness, invisibility, no movement, etc.)
- SQLite by default (MySQL optional)
- Zero client-side requirements

---

## Configuration Guide ⚙️

The main config file is located at `config/authcore/settings.conf` (HOCON format).

**Pro tip**: Always backup your config before editing. And no, editing the `version` field won't give you superpowers – it will probably just break migrations 🚨.

### Top-Level Settings

| Setting              | Description                                                                                   | Default     | Recommendation / Humor                                                                 |
|----------------------|-----------------------------------------------------------------------------------------------|-------------|----------------------------------------------------------------------------------------|
| `version`            | Internal config version. **Do NOT touch** unless the dev tells you to.                        | `"1.0.0"`   | Leave it alone. It's happier that way.                                                  |
| `debug-mode`         | Spams your console with detailed logs. Great for hunting bugs, terrible for performance.      | `false`     | Turn on when something's broken. Turn off when you value your log file size 😂          |

### Session Settings (`session`)

These control the core authentication flow and security thresholds.

#### Authentication Options (`session.authentication`)

| Setting                              | Description                                                                                                     | Default | Notes / Humor                                                                                   |
|--------------------------------------|-----------------------------------------------------------------------------------------------------------------|---------|-------------------------------------------------------------------------------------------------|
| `max-login-attempts`                 | Kicks player after this many failed logins.                                                                     | `8`     | Lower = stricter. 1 = "one strike and you're out" – not recommended unless you hate your players 😈 |
| `allow-bedrock-players`              | Let Geyser/Floodgate Bedrock players join and authenticate.                                                     | `false` | Enable only if you actually support Bedrock. Otherwise, keep it off.                            |
| `premium-auto-login`                 | Auto-login legitimate Mojang accounts without password. Recommended for hybrid servers.                         | `true`  | The premium perk. Let the paid players skip the hassle.                                         |
| `allow-proxy-users`                  | Allow known VPN/proxy connections. Disabling blocks many bots.                                                  | `false` | Keep false unless you have a very good reason. Bots love proxies.                               |
| `offline-mode-by-default`            | Treat unknown usernames as cracked. Typical for cracked/hybrid servers.                                         | `true`  | The cracked server classic.                                                                     |
| `register-password-confirmation`     | Force password confirmation on registration (prevents typos).                                                   | `true`  | Strongly recommended. Nobody wants to register with "passwrod" forever.                         |
| `allow-login-after-registration`     | Auto-login right after successful registration. Improves UX.                                                     | `true`  | Yes please. Nobody likes typing `/login` immediately after registering.                         |
| `allow-cracked-premium-names`         | Let cracked players use premium usernames. Disabling stops squatting.                                           | `false` | Keep false unless you enjoy drama.                                                               |
| `block-duplicate-login`              | Prevent same account from multiple locations.                                                                   | `true`  | Recommended. Account sharing = bad idea.                                                        |

#### Session Timing & Behaviour

| Setting                               | Description                                                                 | Default          | Notes                                                                 |
|---------------------------------------|-----------------------------------------------------------------------------|------------------|-----------------------------------------------------------------------|
| `timeout-ms`                          | How long a session lasts (ms).                                              | `1800000` (30 min) | 5–60 minutes is reasonable. Too long = less secure.                   |
| `cooldown-after-kick-ms`              | Cooldown after too many failed attempts.                                   | `60000` (1 min)  | Helps stop brute-force.                                               |
| `login-reminder-interval-ms`          | How often to nag unauthenticated players.                                  | `8000` (8 sec)   | Don't set too low or they'll mute you in their mind 😅                 |
| `enable-sessions`                     | Persist sessions across reconnects.                                        | `true`           | Keep enabled. It's basically magic.                                   |
| `kick-after-session-timeout`          | Kick immediately when session expires.                                     | `false`          | False = friendlier (they can re-login instantly).                     |
| `session-from-same-i-p-only`          | Require same IP for session reuse.                                          | `true`           | Strongly recommended. Stops session hijacking cold.                   |

### Password Rules (`password-rules`) 🔐

Strong passwords = happy server. These are enforced on registration and changes.

| Rule Section       | Enabled | Min | Max | Notes                                                                 |
|--------------------|---------|-----|-----|-----------------------------------------------------------------------|
| `upper-case`       | `true`  | 1   | 10  | At least one capital letter.                                          |
| `lower-case`       | `true`  | 3   | 10  | More lowercase than uppercase – keeps things grounded.                 |
| `digits`           | `true`  | 4   | 10  | Four digits minimum. "1234" is acceptable… barely 😏                   |
| `length`           | `true`  | 8   | 30  | Overall length. Calculated from others by default.                    |
| `allow-reuse`      | `false` | -   | -   | Don't let players reuse old passwords. Security 101.                  |
| `password-hash-algorithm` | - | - | - | `"argon2"` (default) – the gold standard 💪<br>Other options: `bcrypt`, `scrypt`, `pbkdf2`, `sha-512`, `sha-256`. **Never use `md5`.** |

### Database (`database`)

| Option                  | Description                                                             | Default                  |
|-------------------------|-------------------------------------------------------------------------|--------------------------|
| `sqlite`                | File name for local SQLite DB. Simple & recommended for most servers.   | `"authCore-db.sqlite"`   |
| `mysql.enabled`         | Switch to MySQL/MariaDB.                                                | `false`                  |
| `mysql.host/port/database/username/password/ssl` | MySQL connection details. Password stored in plain text – protect the file! | Various empty defaults   |

**SQLite** is perfect for <500 players. MySQL if you're running multiple servers sharing accounts.

### Lobby Restrictions (`lobby`) 🏰

Unauthenticated players get sent to "limbo" with heavy restrictions. This is where AuthCore shines for security.

#### Limbo Teleport (`lobby.limbo-config`)

| Setting                  | Description                                                | Default |
|--------------------------|------------------------------------------------------------|---------|
| `enabled`                | Teleport unauth players to the set location.               | `true`  |
| `only-on-first-time`     | Only teleport on first join.                               | `true`  |
| `location.dimension/x/y/z` | Where to send them.                                      | Overworld 0,64,0 |

#### Dynamic Timeout (`lobby.timeout`)

Gives high-ping players more time:

- ≤200 ms → 60s
- >200 ms → 120s
- >400 ms → 240s
- >600 ms → 480s

Enabled by default – very player-friendly 🌍.

#### General Lobby Restrictions

Most are `false` by default (disabled = safer):

- Chat, commands, movement, block interaction, PvP, mob interaction, item drop/pickup/move/use → all blocked.
- Players are invisible, blinded, in adventure mode, immune to damage/effects.
- Max simultaneous lobby players: `50`

**Result**: Unauth players are basically ghosts staring at a login prompt. Perfect for forcing registration without griefing 👻.

### Commands Permissions (`commands`)

Supports both LuckPerms nodes and vanilla op levels.

#### User Commands (level 0 – everyone)

- `/login` → `authcore.user.login`
- `/logout` → `authcore.user.logout`
- `/load` (register) → `authcore.user.load`
- `/unregister` → `authcore.user.unregister`
- `/changepassword` → `authcore.user.changepassword`

#### Admin Commands (level 3 by default)

- `/authcore reload` → `authcore.admin.reload`
- `/authcore delete player <player>`
- `/authcore list players/online/offline`
- `/authcore destroy-session <player>`
- `/authcore set-password <player> <new>`
- `/authcore whois <username>`
- `/authcore set-mode offline/online <player>`
- `/authcore set-spawn <dimension-key> <x-cord> <y-cord> <z-cord>`

All admin commands require op level 3 or the corresponding LuckPerms node.

---

**Enjoy running a secure offline-mode server!**  
If something breaks, enable `debug-mode`, reproduce, and open an issue. We're all in this blocky world together 🫶