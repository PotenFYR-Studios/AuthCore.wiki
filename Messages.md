# 🛡️ AuthCore Wiki - Configuration Guide

Welcome to the official documentation for **AuthCore**, the premier Fabric server-side authentication mod for Minecraft **1.21.1**. Because let's be honest: trust is good, but a solid password and a custom red action-bar message are better. 🔒✨

---

## 📂 Configuration Location
The main configuration file is located at:
`config/authcore/settings.conf`

This file uses the **HOCON** format. If you break the syntax, the mod might cry. Use a good editor like VS Code or Notepad++.

---

## 🛠️ Global Message Template
Almost every notification in AuthCore (Chat, Titles, Action Bars) uses a standardized styling block. Here is the anatomy of a message:

| Key | Description | Default |
| :--- | :--- | :--- |
| `text` | The string displayed to the player. | `""` |
| `color` | Minecraft color name (RED, GOLD) or Hex (#FF5555). | `GREEN` |
| `delay` | How long (seconds) to wait before showing. | `0` |
| `font` | List of preferred fonts. | `["minecraft", "default"]` |
| `shadow` | Whether to cast a shadow (True/False). | `true` |
| `bold / italic` | Standard text styling. | `false` |
| `obfuscate` | The "Matrix" style randomly changing characters. | `false` |

---

## 📝 User Registration & Login
Handling the "Who are you and why are you touching my blocks?" phase.

### `prompt-user-not-registered`
The "Hey, new kid!" message.
* **Default:** Shows a **RED** Action Bar message telling them to use `/register`.
* **Humour Tip:** Change this to "Identify yourself, traveler, or be kicked into the void."

### `prompt-user-registered-successfully`
The "Welcome to the family" message.
* **Default:** Green Action Bar: `"You are now Registered!"`.

### `prompt-user-logged-in-successfully`
When a player finally remembers their password.
* **Default:** Green Action Bar: `"Welcome to the Server!"`.

---

## 🚫 Restricted Actions (The "Limbo" Laws)
When players are in the Lobby/Limbo (unauthenticated), they are basically ghosts. They can look, but they can't touch.

| Section | Triggered When... |
| :--- | :--- |
| `prompt-user-break-block-not-allowed` | Trying to punch the lobby walls. 🧱 |
| `prompt-user-attack-player-not-allowed` | Trying to slap other ghosts. 👊 |
| `prompt-user-drop-item-not-allowed` | Littering in the lobby. 🗑️ |
| `prompt-user-chat-not-allowed` | Being too loud before showing ID. 🤫 |
| `prompt-user-player-movement-not-allowed` | If movement restriction is enabled. 🚶‍♂️ |

> [!IMPORTANT]
> Most of these show a **Title** with `Violation Detected!` in **RED**. It sounds scary because it is.

---

## 👮 Admin Feedback
For the people running the show. 

* **`prompt-admin-who-is-user`**: Triggered by `/authcore whois`. 
    * **Placeholders:** `%1$s` (Name), `%5$s` (IP), `%8$s` (Country).
    * *Now you can see they are playing from a toaster in Antarctica.* 🇦🇶
* **`prompt-admin-reloaded-configuration`**: Confirmation that you didn't break the config file after a reload.
* **`prompt-admin-list-of-players`**: Lists users.
    * **Placeholders:** `%1$s` (Category), `%2$s` (Player names).

---

## 👢 Kick & Disconnect Reasons
The "Get Out" screen messages. These use the `logout` template.

| Config Key | Why they got the boot |
| :--- | :--- |
| `prompt-user-proxy-not-allowed` | VPN/Proxy detected. No ninjas allowed. 🥷 |
| `prompt-user-duplicate-login` | Someone else is using the brain cell (account). |
| `prompt-user-authentication-expired-timeout` | They took too long to type a 4-digit password. ⏱️ |
| `prompt-user-bedrock-players-not-allowed` | This is a Java-only club! (Unless you allow Floodgate). |

---

## 🔐 Password Validation Errors
If you want your players to have secure passwords (and not `123456`), these triggers will fire:

* **`prompt-user-upper-case-not-present`**: Needs more LOUD LETTERS.
* **`prompt-user-digit-not-present`**: Needs more 123s.
* **`prompt-user-password-length-issue`**: Too short or too long (like my attention span).

---

## 💡 Quick Tips
1.  **Empty Messages:** If you set `text=""`, AuthCore will usually skip that specific display type (e.g., if you only want Action Bar, leave Title and Chat text empty).
2.  **Shadow Strength:** The `shadow-strength` default is `10`. Setting it to `100` won't give the text a cape, but it will look very dark.
3.  **Placeholders:** When you see `%1$s` or `%1$d`, leave them in! They are replaced by actual data like time, names, or numbers.

---
**Need more help?** *Reach out to the dev or open an issue! Would you like me to generate a starter `register` command reminder config for you?*