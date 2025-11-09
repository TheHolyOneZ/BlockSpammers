# BlockSpammers
**BlockSpammers** is a powerful, proprietary Discord cog designed to automatically detect, remove, and act against spam messages — particularly those related to recruitment scams, self-promotion, or malicious links.
> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)
# 🛡️ BlockSpammers Extension

### Discord Spam Detection and Moderation

---

## 📘 Overview

**BlockSpammers** is a powerful, proprietary Discord cog designed to automatically detect, remove, and act against spam messages — particularly those related to recruitment scams, self-promotion, or malicious links.

It uses keyword matching and regular expressions to maintain a clean, safe, and professional server environment.

All configuration is handled through an **interactive Admin Hub**, accessible via slash commands — **no config files or manual edits required.**

---

## 🔑 Key Features

* **Real-time Detection** — Automatically scans all incoming messages for spam patterns.
* **Highly Configurable** — Customize spam keywords, regex patterns, message length, and keyword thresholds.
* **Whitelisting** — Exempt specific users or roles from spam checks.
* **Channel / Role Exclusion** — Specify channels or roles to ignore.
* **Interactive Admin Hub** — Manage everything through a persistent Discord UI with buttons and modals.
* **Automated Strike System** — Define escalating moderation actions (Warn, Timeout, Kick, Ban, Role Management).
* **Strike Decay** — Automatically reduce a user’s strikes after a configurable number of days.
* **Detailed Logging** — Log all spam detections and actions to a designated channel.

---

## 🔒 License and Distribution (Mandatory Reading)

**This Software is released under a CUSTOM LICENSE AGREEMENT FOR BLOCKSPAMMERS.**
By using this software, you agree to the terms outlined in that license.

### ❗ The following actions are **strictly forbidden**:

* **Modification** — Editing, altering, or deleting any code is prohibited.
  (Temporary commenting-out to prevent a crash is allowed, but not for fixes or patches.)
* **Attribution Removal** — You may **not** remove or obscure the names `TheHolyOneZ`, `TheZ`, `zygnalbot`, or `BlockSpammers`.
* **Distribution** — Do **not** share, sell, sub-license, or transfer the files to anyone else.
  You are responsible for keeping your copy secure.

---

1. **Grant Permissions**
   Ensure the bot has all required permissions listed above.
2. **Access the Admin Hub**
   Use `/blockspammers` or `/bsp` in any channel (Administrator or Manager Role required).

---

## ⚙️ The Admin Hub: Interactive Panel Guide

The **Admin Hub** is a persistent Discord message that serves as the central configuration panel for all features.

Access is restricted to:

* Server Administrators, or
* Members with a **Manager Role** defined in Role Management.

---

### 🧭 Main Panel

| Button        | Emoji | Description                                           |
| ------------- | :---: | ----------------------------------------------------- |
| Toggle Status |   🔄  | Enable or disable the spam detection system.          |
| Keywords      |   🔤  | Manage spam keywords and regex patterns.              |
| Channels      |   📺  | Configure included/excluded channels.                 |
| Roles         |   👥  | Manage Manager, Excluded, and Allowed roles.          |
| Whitelist     |   📜  | Exempt specific users or roles.                       |
| Strike System |   ⚡   | Configure automatic moderation for repeated offenses. |
| Advanced      |   ⚙️  | Fine-tune detection logic and logging.                |

---

## 🧩 Detailed Management Panels

### 🔤 Keyword Management

| Button |  Emoji  | Description                     | Usage                                              |
| ------ | :-----: | ------------------------------- | -------------------------------------------------- |
| Add    |    ➕    | Add a new keyword or phrase.    | Enter the text or phrase (e.g., “work from home”). |
| Remove |    ➖    | Remove an existing keyword.     | Enter the exact text to remove.                    |
| < / >  | ◀️ / ▶️ | Navigate through keyword pages. | Useful for long lists.                             |
| Back   |    ↩️   | Return to the Main Panel.       | —                                                  |

---

### 📺 Channel Management

| Button              | Emoji | Description                                     | Usage                            |
| ------------------- | :---: | ----------------------------------------------- | -------------------------------- |
| Add/Remove Excluded |   🚫  | Exclude channels from spam checks.              | Enter the channel ID or mention. |
| Add/Remove Included |   ✅   | Include only specific channels for spam checks. | Enter the channel ID or mention. |
| Clear All           |   🧹  | Reset channel configuration.                    | Clears both lists.               |
| Back                |   ↩️  | Return to Main Panel.                           | —                                |

---

### 👥 Role Management

| Button        | Emoji | Description                                | Usage                                        |
| ------------- | :---: | ------------------------------------------ | -------------------------------------------- |
| Manager Role  |   👑  | Grant Admin Hub access.                    | Add/remove roles that can manage settings.   |
| Excluded Role |   🚫  | Skip spam checks for these roles.          | Ideal for trusted members or bots.           |
| Allowed Role  |   ✅   | Only members with these roles are checked. | Leave empty to check all users.              |
| Clear All     |   🧹  | Reset all role lists.                      | Clears Manager, Excluded, and Allowed roles. |
| Back          |   ↩️  | Return to Main Panel.                      | —                                            |

---

### 📜 Whitelist Management

| Button               | Emoji | Description                       | Usage                            |
| -------------------- | :---: | --------------------------------- | -------------------------------- |
| Add/Remove Whitelist |   ➕   | Exempt a User or Role completely. | Enter the ID or mention.         |
| Clear All            |   🧹  | Reset the whitelist.              | Removes all whitelisted entries. |
| Back                 |   ↩️  | Return to Main Panel.             | —                                |

---

### ⚡ Strike System Management

| Button             | Emoji | Description                                  | Function                                             |
| ------------------ | :---: | -------------------------------------------- | ---------------------------------------------------- |
| Toggle Status      |   🔄  | Enable/disable Strike System.                | If off, spam is deleted but no punishment is issued. |
| Manage Actions     |   🔨  | Configure automatic actions by strike level. | Create/edit actions for each strike.                 |
| Set Strike Decay   |  🗓️  | Define how long strikes persist.             | Enter days (0 = permanent).                          |
| Check User Strikes |   👤  | View or clear user strike history.           | Use for manual moderation.                           |
| Back               |   ↩️  | Return to Main Panel.                        | —                                                    |

#### 🔧 Strike Actions List / Editor

* **Select Strike Level:** Choose existing or create new (e.g., “Strike 3”).
* **Configure Actions:**

  * Toggle **Warn**, **Kick**, or **Ban**.
  * Set **Timeout Duration** (in seconds).
  * Add/Remove **Roles** upon reaching a strike threshold.
* **Delete Strike Level:** Remove any level permanently.

---

### ⚙️ Advanced Settings

| Button                | Emoji | Description                                                         | Usage                                  |
| --------------------- | :---: | ------------------------------------------------------------------- | -------------------------------------- |
| Edit Detection Values |   🔍  | Adjust thresholds: message length, keyword count, and delete delay. | Enter numeric values.                  |
| Set Log Channel       |   📝  | Define where logs are sent.                                         | Enter channel ID or “none” to disable. |
| Toggle DM Users       |   📨  | Enable or disable DM notifications for offenders.                   | —                                      |
| Toggle Case Sensitive |   🔠  | Enable or disable case sensitivity in keyword matching.             | Default: off.                          |
| Back                  |   ↩️  | Return to Main Panel.                                               | —                                      |

---

## 🧾 Credits

Made by **TheHolyOneZ (TheZ)**
© All rights reserved under the **Custom License Agreement for BlockSpammers**.

---
