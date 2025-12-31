# 🛡️ AuthCore Configuration Wiki (1.21.1)

Welcome to the official documentation for **AuthCore**, the only Fabric server-side authentication mod you'll ever need to keep the creepers (and unregistered humans) out. 

All the magic happens in `config/authcore/settings.conf`. This file uses the HOCON format, which is fancy talk for "it's readable and powerful."

---

## 📂 Configuration Structure

Every prompt in AuthCore follows a standard structure. You aren't just limited to basic chat messages; you can go full Michael Bay with titles and action bars.

| Key | Description |
| :--- | :--- |
| `message` | Standard text in the chat box. (Use for the "Terms & Conditions" nobody reads). |
| `title` | BIG text in the center of the screen. Hard to ignore. |
| `subtitle` | Slightly smaller text below the title. |
| `action-bar` | Smooth text above the hotbar. Very aesthetic. 💅 |
| `logout` | The "Goodbye" screen text shown when a player is kicked. |

---

## 🚨 Admin Notification Prompts

These are sent to the people in charge (the ones with `/op`).

### `prompt-admin-user-not-registered`
* **Trigger:** A player joins but hasn't used `/register` or `/load` yet.
* **Default:** Shows the username in **RED** on the action bar.
* **Placeholder:** `%1$s` (Username).
* *Humour:* Let the admins know there's a "John Doe" wandering the lobby.

### `prompt-admin-who-is-user`
* **Trigger:** When an admin uses `/whois`.
* **Function:** Dumps a massive amount of data about a player.
* **Data includes:** UUID, Platform (Java/Bedrock), IP Address, Country 🌍, and more. 
* *Note:* It’s like a background check, but for blocks.

---

## 🔐 User Authentication Prompts

These keep your users on the right track (or kick them if they fail).

### `prompt-user-not-registered` 🆕
* **Trigger:** An unauthenticated player tries to do literally anything.
* **Default:** A red action bar shouting "Please load again in the Server!"

### `prompt-user-wrong-password` ❌
* **Trigger:** When a player thinks their password is "password123" but it’s actually "Password123!".
* **Display:** Big Red Title: **"Incorrect Password!"** * *Humour:* 3 attempts left before the server judges you.

### `prompt-user-logged-in-successfully` ✅
* **Trigger:** Victory! They remembered their password.
* **Display:** Action bar: "Welcome to the Server!" 🥳

---

## 🛑 Lobby Violation Prompts (The "Don't Touch That" Section)

While players are in the "Limbo/Lobby" state (not logged in), they are basically ghosts. If they try to act like living players, these prompts trigger:

| Config Key | Restricted Action | Message |
| :--- | :--- | :--- |
| `prompt-user-break-block-not-allowed` | Breaking Blocks | "Violation Detected!" |
| `prompt-user-use-block-not-allowed` | Placing Blocks | "You are not allowed to place blocks!" |
| `prompt-user-attack-player-not-allowed` | Punching Friends | "Don't hit your friends in the lobby." |
| `prompt-user-chat-not-allowed` | Talking | "Silence is golden until you login." |
| `prompt-user-drop-item-not-allowed` | Littering | "Your inventory stays with you!" |

---

## 🧪 Password Validation Rules

AuthCore is stricter than your high school math teacher. If these aren't met, the registration fails:

* **`prompt-user-upper-case-not-present`**: Needs more big letters (A-Z).
* **`prompt-user-lower-case-not-present`**: Needs more small letters (a-z).
* **`prompt-user-digit-not-present`**: Feed it some numbers (0-9).
* **`prompt-user-password-length-issue`**: It’s either too short or long enough to be a novel.
* **`prompt-user-password-does-not-match`**: You typed two different things. Use your fingers better. 👋

---

## 👢 Kick & Disconnect Reasons

The "Get Out" messages.

* **`prompt-user-proxy-not-allowed`**: Block those pesky VPNs and Proxies. 🕵️‍♂️
* **`prompt-user-different-ip-login-not-allowed`**: Anti-hijack mode. If the IP changes, the session dies.
* **`prompt-user-authentication-expired-timeout`**: Player took too long to type. The server got bored.
* **`prompt-user-max-lobby-users-reached`**: The "Queue is full" message. Basically, the club is at capacity. 🕺🚫

---

## 🎨 Styling Tips

Inside any `text` field, you can use:
* **Colors:** `RED`, `GOLD`, `#FF5555` (Hex codes supported!).
* **Styles:** `bold=true`, `italic=true`, `obfuscate=true` (for that matrix look).
* **Shadow:** `shadow=true` for that extra depth.

---

> **Pro Tip:** If you break the config file, AuthCore will probably cry. Always keep a backup before you start changing `delay-sec` to 9999.

Would you like me to generate a specific `commands.conf` guide or help you setup the database section?