# 🛡️ AuthCore Messages & Prompts:

Welcome to the voice of **AuthCore**! This file controls every whisper, shout, and kick message your server throws at players. Whether you want to be a gentle guide or a sassy bouncer, this is where the magic happens. ✨

Below you will find every configuration key, what it does, and how to use it.

---

## 🧩 How to Use Placeholders

AuthCore uses Java-style formatting. It sounds scary, but it's just fill-in-the-blanks!

* **`%s`**: Stands for a **String** (text, names, words).
* **`%d`**: Stands for a **Digit** (numbers, integers).
* **`%1$s`, `%2$d`**: The number (e.g., `1$`) tells the plugin *which* piece of data to grab if there are multiple options.

> **💡 Pro Tip:** If a message supports placeholders, you **must** keep the `%s` or `%d` symbols, or the plugin might throw a tantrum (error) in the console. You can move them around, just don't delete them if the data is needed!

---

## 👋 Registration & Login Flow

These messages guide the player from "Who are you?" to "Welcome home!"

### `prompt-user-not-registered`
* **Short Name:** The "Stranger Danger" Alert
* **Description:** Shown to a new player who has no account in the database.
* **Scenario:** A player joins for the very first time.
* **Default:** Action Bar (RED)
* **Recommendation:** Make this big and bold so they don't just stand there confused.

### `prompt-user-registered-successfully`
* **Short Name:** The "You're In!" Celebration
* **Description:** Success message after a player runs `/register`.
* **Scenario:** Player types the password correctly twice.
* **Default:** Action Bar (GREEN) - "You are now Registered!"

### `prompt-user-already-registered`
* **Short Name:** The "Amnesia" Check
* **Description:** Warning for players who try to `/register` or `/login` when they are already authenticated.
* **Scenario:** Player forgets they are already playing and tries to log in again.
* **Default:** Action Bar (RED)

### `prompt-user-logged-in-successfully`
* **Short Name:** The Red Carpet
* **Description:** The success message when a player authenticates.
* **Scenario:** Player types `/login <correct-password>`.
* **Default:** Action Bar (GREEN) - "Welcome to the Server!"

### `prompt-user-wrong-password`
* **Short Name:** The "Access Denied"
* **Description:** Shown when the password provided does not match the hash.
* **Scenario:** Fat-fingered typing or a hacker guessing.
* **Default:** Title (RED) - "Incorrect Password!"

### `prompt-user-duplicate-password`
* **Short Name:** The Echo Chamber
* **Description:** Warning when a player tries to register using a password that exists (context dependent, usually refers to reusing input).
* **Scenario:** Registration input error.
* **Default:** Action Bar (RED)

### `prompt-user-logged-out`
* **Short Name:** The "See Ya Later"
* **Description:** Feedback when a player manually logs out.
* **Scenario:** Player runs `/logout`.
* **Default:** Title (Green/White) - "Successfully Logging You Out!"

### `prompt-user-premium-auto-login`
* **Short Name:** The VIP Pass
* **Description:** Shown when a Premium (Paid Minecraft) account is detected and skips the password check.
* **Scenario:** Online-mode is true for this specific user.
* **Default:** Title (GREEN) - "Premium Account Detected!"

### `prompt-user-session-resumed`
* **Short Name:** The "Welcome Back (Fast)"
* **Description:** Shown when a player rejoins quickly before their session expires.
* **Scenario:** Internet flicker or quick rejoin.
* **Default:** Title (GREEN) - "Active Session Detected!"

---

## 🔐 Password Management & Validation

Because "12345" is not a secure password, and we need to tell them why.

### `prompt-user-password-changed-successfully`
* **Short Name:** The Refresh
* **Description:** Confirmation after running `/changepassword`.
* **Default:** Action Bar (GREEN)

### `prompt-user-password-is-blank`
* **Short Name:** The Void
* **Description:** Error when the password argument is missing.
* **Scenario:** Player just types `/register`.
* **Default:** Action Bar (RED)

### `prompt-user-confirm-password-is-blank`
* **Short Name:** The Half-Hearted Attempt
* **Description:** Error when the confirmation password argument is missing.
* **Scenario:** Player types `/register pass123`.
* **Default:** Action Bar (RED)

### `prompt-user-password-does-not-match`
* **Short Name:** The Typo Detector
* **Description:** Error when the two passwords provided during registration are different.
* **Scenario:** `/register apple123 orange123`.
* **Default:** Action Bar (RED)

### `prompt-user-upper-case-not-present`
* **Short Name:** The Cap Lock Cop
* **Description:** Password complexity failure (Uppercase).
* **Placeholders:**
    * `%1$d`: Minimum required uppercase letters.
    * `%2$d`: Maximum allowed (if applicable).
* **Default:** Title (RED) - "Violation Detected!"

### `prompt-user-lower-case-not-present`
* **Short Name:** The Lowercase Law
* **Description:** Password complexity failure (Lowercase).
* **Placeholders:** `%1$d` (Min), `%2$d` (Max).
* **Default:** Title (RED)

### `prompt-user-digit-not-present`
* **Short Name:** The Number Cruncher
* **Description:** Password complexity failure (Digits/Numbers).
* **Placeholders:** `%1$d` (Min), `%2$d` (Max).
* **Default:** Title (RED)

### `prompt-user-password-length-issue`
* **Short Name:** The Goldilocks Zone
* **Description:** Password is too short or too long.
* **Placeholders:**
    * `%1$d`: Minimum length.
    * `%2$d`: Maximum length.
* **Default:** Title (RED)

---

## 👮 Admin Notifications & Tools

Messages meant for the eyes of the staff. 🕵️‍♂️

### `prompt-admin-user-is-not-active`
* **Short Name:** The Ghost Alert
* **Description:** Info when trying to interact with a user who isn't logged in.
* **Default:** Action Bar (RED)

### `prompt-admin-user-session-destroyed`
* **Short Name:** The Force Kick
* **Description:** Notification when an admin terminates a player session.
* **Placeholders:** `%1$s` (Player Username).
* **Default:** Action Bar (GREEN)

### `prompt-admin-list-of-players`
* **Short Name:** The Roll Call
* **Description:** Output of list commands.
* **Placeholders:**
    * `%1$s`: Category (e.g., "Logged In").
    * `%2$s`: The list of names.
* **Default:** Chat Message (GREEN)

### `prompt-admin-user-password-changed-successfully`
* **Short Name:** The Override
* **Description:** Confirmation when an admin changes a player's password.
* **Placeholders:** `%1$s` (Player Username).
* **Default:** Action Bar (GREEN)

### `prompt-admin-who-is-user`
* **Short Name:** The Background Check
* **Description:** Detailed info from `/authcore whois`.
* **Placeholders:**
    * `%1$s`: Username
    * `%2$s`: UUID
    * `%3$s`: Platform (Java/Bedrock)
    * `%4$s`: Mode (Online/Offline)
    * `%5$s`: IP Address
    * `%6$s`: Status
    * `%7$s`: Reg Date
    * `%8$s`: Country
    * `%9$s`: Creation Time
    * `%10$s`: Auth Status
* **Default:** Chat Message (GREEN)

### `prompt-admin-change-user-mode`
* **Short Name:** The Switcheroo
* **Description:** Confirmation when changing a user from Cracked to Premium (or vice versa).
* **Placeholders:** `%1$s` (User), `%2$s` (New Mode).
* **Default:** Action Bar (GREEN)

### `prompt-admin-spawn-location-updated`
* **Short Name:** The New Home
* **Description:** Confirmation when setting the Auth Lobby spawn point.
* **Placeholders:** Coordinates (`%1$s` to `%4$s`).
* **Default:** Action Bar (GREEN)

### `prompt-admin-reloaded-configuration`
* **Short Name:** The Quick Reload
* **Description:** Confirmation that config files have been re-read from disk.
* **Default:** Action Bar (GREEN)

### `prompt-admin-user-not-found`
* **Short Name:** The 404 Error
* **Description:** When an admin tries to target a player who doesn't exist in the DB.
* **Placeholders:** `%1$s` (Target Name).
* **Default:** Logout Screen / Chat (RED)

### `prompt-admin-user-data-deleted`
* **Short Name:** The Eraser
* **Description:** Confirmation that a specific user's data was wiped.
* **Placeholders:** `%1$s` (Username).
* **Default:** Logout Screen / Chat (RED)

---

## 🚧 Limbo / Lobby Restrictions

"You shall not pass!" ...until you log in. These messages appear when an unauthenticated player tries to do *anything*.

* **`prompt-user-break-block-not-allowed`**: Trying to mine.
* **`prompt-user-use-block-not-allowed`**: Trying to place blocks/open chests.
* **`prompt-user-use-item-not-allowed`**: Trying to eat/use items.
* **`prompt-user-shift-item-not-allowed`**: Trying to move inventory items.
* **`prompt-user-attack-player-not-allowed`**: Trying to PvP.
* **`prompt-user-attack-hostile-mobs-not-allowed`**: Trying to fight monsters.
* **`prompt-user-attack-friendly-mobs-not-allowed`**: Trying to hit villagers/pets.
* **`prompt-user-attack-animal-not-allowed`**: Trying to hunt.
* **`prompt-user-attack-neutral-mobs-not-allowed`**: Trying to hit bees/spiders.
* **`prompt-user-interact-players-not-allowed`**: Right-clicking players.
* **`prompt-user-interact-animals-not-allowed`**: Right-clicking animals.
* **`prompt-user-interact-friendly-mobs-not-allowed`**: Right-clicking villagers.
* **`prompt-user-interact-mountable-entity-not-allowed`**: Trying to ride horses/boats.
* **`prompt-user-interact-entity-not-allowed`**: Interacting with anything else.
* **`prompt-user-interact-neutral-mobs-not-allowed`**: Interacting with neutral mobs.
* **`prompt-user-interact-hostile-mobs-not-allowed`**: Interacting with monsters.
* **`prompt-user-chat-not-allowed`**: Trying to speak in chat.
* **`prompt-user-attack-lobby-user-not-allowed`**: Hitting someone else who is in the lobby.
* **`prompt-user-drop-item-not-allowed`**: Throwing items on the ground.
* **`prompt-user-change-game-mode-not-allowed`**: Attempting gamemode switch.
* **`prompt-user-player-movement-not-allowed`**: Trying to walk (if movement restricted).
* **`prompt-user-command-execution-not-allowed`**: Running blocked commands. (Placeholder: `%1$s` for command name).

> **Note:** Most of these default to a **Title** message in **RED/WHITE** to make it obvious they need to log in.

---

## ⏱️ Reminders & Timeouts

Nagging messages to hurry the player up.

### `prompt-user-register-command-reminder-interval`
* **Short Name:** The "Register Now!" Nag
* **Description:** Periodic reminder for unregistered players.
* **Placeholders:** `%1$s` (Time remaining before kick).
* **Default:** Action Bar (YELLOW)

### `prompt-user-login-command-reminder-interval`
* **Short Name:** The "Login Now!" Nag
* **Description:** Periodic reminder for registered players to authenticate.
* **Placeholders:** `%1$s` (Time remaining before kick).
* **Default:** Action Bar (YELLOW)

### `prompt-user-welcome-lobby-user`
* **Short Name:** The Limbo Welcome
* **Description:** Message displayed immediately upon joining the Limbo/Lobby world.
* **Default:** Title (GREEN)

---

## 🚫 Disconnect & Kick Messages

When a player gets the boot 🥾, these are the messages they see on the dirt screen (the disconnect screen). Most of these support a `delay-sec` option, allowing the player to read the message before the connection is actually severed.

### `prompt-user-proxy-not-allowed`
* **Short Name:** The VPN Hammer
* **Description:** Shown when the server detects a Proxy or VPN connection (if anti-proxy is enabled).
* **Scenario:** Player tries to join using a sketchy public VPN.
* **Default Display:**
    * **Logout Screen:** "Proxy connections are not allowed on the server!" (RED)
* **Configuration Note:** The `delay-sec` defaults to `0` (instant kick).

### `prompt-user-different-ip-login-not-allowed`
* **Short Name:** The IP Lock
* **Description:** Security measure preventing a login attempt from an IP address different than the one that started the session.
* **Scenario:** Session hijacking attempt.
* **Default Display:**
    * **Logout Screen:** "Login from a different IP address is not allowed!" (RED)

### `prompt-user-data-deleted`
* **Short Name:** The Eraser
* **Description:** Shown to a player if their data is deleted while they are online.
* **Scenario:** An admin runs a command to wipe their data.
* **Placeholders:**
    * `%1$s`: Data Source (e.g., "Database", "Cache").
* **Default Display:**
    * **Logout Screen:** "Your Data has been deleted! From the %1$s!" (RED)

### `prompt-user-premium-name-not-allowed`
* **Short Name:** The Imposter
* **Description:** Kicks a cracked player if they try to use a username that belongs to a real Premium Minecraft account (if this restriction is enabled).
* **Scenario:** A cracked player names themselves "Notch".
* **Default Display:**
    * **Logout Screen:** "You are not allowed to use an online-mode username!" (RED)

### `prompt-user-bedrock-players-not-allowed`
* **Short Name:** The Java Purist
* **Description:** Kicks Bedrock/Floodgate players if the server is configured to reject them via AuthCore.
* **Scenario:** A Bedrock player tries to join a Java-only auth lobby.
* **Default Display:**
    * **Logout Screen:** "Bedrock Players are not allowed in the Server!" (RED)

### `prompt-user-un-registered-successfully`
* **Short Name:** The Self-Destruct
* **Description:** Confirmation message shown on disconnect after a user unregisters *themselves*.
* **Scenario:** Player runs `/unregister` and confirms.
* **Default Display:**
    * **Logout Screen:** "You have been unregistered successfully!" (GREEN)

### `prompt-user-cooldown-after-kick-not-expired`
* **Short Name:** The Time-Out Corner
* **Description:** Prevents a player from rejoining immediately after being kicked (Anti-Spam).
* **Scenario:** Player gets kicked and mashes the "Rejoin" button instantly.
* **Placeholders:**
    * `%1$s`: Remaining time (e.g., "5 seconds").
* **Default Display:**
    * **Logout Screen:** "You cannot login until the %1$s cooldown expires!" (RED)

### `prompt-user-max-lobby-users-reached`
* **Short Name:** The Full House
* **Description:** Kicks unauthenticated players when the Limbo/Lobby instance is full.
* **Scenario:** Server is being flooded with bots or is just very popular.
* **Default Display:**
    * **Logout Screen:** "The Queue is full. Maximum number of lobby users reached!" (RED)

### `prompt-user-re-join-after-register`
* **Short Name:** The Hard Reset
* **Description:** Forces a player to disconnect and rejoin to finalize their registration (optional security setting).
* **Scenario:** Player registers, and the config requires a fresh session to log in.
* **Default Display:**
    * **Logout Screen:** "You must re-join the server and login with your credentials!" (GREEN)
    * **Delay:** Defaults to `5` seconds.

### `prompt-user-session-expired`
* **Short Name:** The AFK Boot
* **Description:** Kicks a player who stays in the lobby too long without logging in.
* **Scenario:** Player joins and goes to make a sandwich 🥪 without logging in.
* **Default Display:**
    * **Logout Screen:** "Your session has expired. Please re-login to the server!" (WHITE)
    * **Delay:** Defaults to `5` seconds.

### `prompt-user-authentication-expired-timeout`
* **Short Name:** The Clock Watcher
* **Description:** Similar to session expired, but specifically for the authentication window.
* **Placeholders:**
    * `%1$s`: Duration of the session.
* **Default Display:**
    * **Logout Screen:** "Authentication session has been expired after %1$s!" (RED)

### `prompt-user-not-found-data`
* **Short Name:** The Ghost
* **Description:** Critical error when the player connects but their data cannot be loaded or found.
* **Scenario:** Database connectivity issues or corruption.
* **Default Display:**
    * **Logout Screen:** "Your data could not be found. Please re-login to the server." (RED)

### `prompt-admin-user-not-found`
* **Short Name:** The Admin "Oops"
* **Description:** Feedback to an admin when they try to run a command on a user who doesn't exist.
* **Scenario:** Admin types `/authcore kick Herobrine` (and Herobrine isn't real... right?).
* **Placeholders:**
    * `%1$s`: The Username or UUID entered.
* **Default Display:**
    * **Logout Screen:** "User %1$s's data could not be found..." (RED)

### `prompt-user-kicked-by-admin`
* **Short Name:** The Ban Hammer (Lite)
* **Description:** The message a player sees when manually kicked by an admin via AuthCore commands.
* **Scenario:** Admin runs `/authcore kick <player>`.
* **Default Display:**
    * **Logout Screen:** "Your session has been destroyed by an Admin!" (RED)

### `prompt-user-another-account-session`
* **Short Name:** The Doppelgänger (Login)
* **Description:** Kicks the *current* session if the same account logs in from elsewhere.
* **Scenario:** You are playing at home, and your brother logs into your account from his PC. You get kicked.
* **Default Display:**
    * **Logout Screen:** "Account with your username is already logged in the Server!" (RED)

### `prompt-user-another-account-is-registering`
* **Short Name:** The Doppelgänger (Register)
* **Description:** Rare race condition where two clients try to register the exact same username simultaneously.
* **Scenario:** Two people fighting over the name "BestPlayerEver".
* **Default Display:**
    * **Logout Screen:** "Account with your username is already registering in the Server!" (RED)

### `prompt-admin-user-data-deleted`
* **Short Name:** The Admin Confirm (Wipe)
* **Description:** Feedback message to the admin confirming a user deletion was successful.
* **Placeholders:**
    * `%1$s`: The Username deleted.
* **Default Display:**
    * **Logout Screen:** "User '%1$s' account has been deleted..." (RED) Note: This usually appears as a chat message for the admin, config structure reuses logout block.

### `prompt-user-mode-updated`
* **Short Name:** The Identity Shift
* **Description:** Kicks the player to refresh their state when their account mode (Premium/Cracked) is changed by an admin.
* **Placeholders:**
    * `%1$s`: New Mode (e.g., "online-mode").
* **Default Display:**
    * **Logout Screen:** "Your mode has been changed to %1$s by an Admin!" (YELLOW)

### `prompt-user-premium-different-u-u-i-d`
* **Short Name:** The UUID Mismatch
* **Description:** Kicks a player if they try to join as a Premium player, but the database has a different UUID stored for that username (often happens when switching modes).
* **Scenario:** A cracked player named "Dream" registers, then the *real* Dream joins.
* **Default Display:**
    * **Logout Screen:** "Your Authentication Token is invalid! Player with the same name is already present..." (RED)

### `prompt-user-exceeded-login-attempts`
* **Short Name:** The Brute Force Blocker
* **Description:** Kicks the player after they fail the password too many times.
* **Scenario:** Someone guessing "password", "12345", "qwerty".
* **Placeholders:**
    * `%1$d`: Max attempts allowed.
    * `%2$s`: Cooldown duration.
* **Default Display:**
    * **Logout Screen:** "You have exceeded the maximum login attempts (%1$d). Please re-join the server after %2$s." (RED)

---

## 🛠️ Configuration Structure Tips

Each message block in the config follows this structure. You can edit any part of it!

```yaml
key-name {
    # 1. Chat Message
    message {
        delay=0
        text="Hello World"
        color=GREEN
        # ... font styles (bold, italic, etc)
    }
    # 2. Big Title Screen
    title {
        text="BIG TEXT"
        subtitle="smaller text"
        fade-in-sec=1
        stay-sec=3
        fade-out-sec=1
    }
    # 3. Action Bar (Above hotbar)
    action-bar {
        text="Subtle notification"
        color=RED
    }
    # 4. Disconnect Screen (Only for Kick reasons)
    logout {
        delay-sec=0
        text="You are kicked!"
        color=RED
    }
}