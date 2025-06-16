# Discord Bot Commands

This document describes the available Discord slash commands for the bot, grouped by category.

---

## 🛠️ Admin Commands

**Group:** `admin`  
**Description:** Bot administrator commands.

| Command         | Arguments                                                                 | Description                                              | Permissions         |
|-----------------|--------------------------------------------------------------------------|----------------------------------------------------------|---------------------|
| `/admin query`  | `table` (str), `fields` (str, optional, default: '*'), `filter` (str, optional), `order` (str, optional) | Does a select query over a table and returns the result. It will fail if the message body is over 2000 characters long. | Admin only          |
| `/admin reload` | *(none)*                                                                 | Loads all bot data from the database again.              | Owner only          |

---

## 📅 Schedule Commands

**Group:** `schedule`  
**Description:** Commands regarding scheduling events.

| Command             | Arguments                                                                                                                        | Description                                 | Permissions      |
|---------------------|----------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------|------------------|
| `/schedule add`     | `event_type` (str), `event_date` (str), `event_time` (str), `description` (str, optional), `auto_passcode` (bool, optional), `use_support` (bool, optional) | Add an entry to the schedule.               | Raid Leader      |
| `/schedule cancel`  | `event_id` (int)                                                                                                                 | Cancel a schedule entry.                    | Raid Leader      |
| `/schedule edit`    | `event_id` (int), `event_type` (str, optional), `raid_leader` (str, optional), `event_date` (str, optional), `event_time` (str, optional), `description` (str, optional), `auto_passcode` (bool, optional), `use_support` (bool, optional) | Edit an entry from the schedule.            | Raid Leader      |

---

## 📝 Embed Commands

**Group:** `embed`  
**Description:** Commands for creating an embed.

| Command           | Arguments                                 | Description                                         | Permissions      |
|-------------------|-------------------------------------------|-----------------------------------------------------|------------------|
| `/embed create`   | *(none)*                                  | Initialize creation process of an embed.            | Admin only       |
| `/embed load`     | `channel` (TextChannel), `message_id` (str)| Load an embed for editing/creation process.         | Admin only       |

---

## 📋 Copy Commands

**Group:** `copy`  
**Description:** Copy commands.

| Command             | Arguments                                   | Description                                         | Permissions      |
|---------------------|---------------------------------------------|-----------------------------------------------------|------------------|
| `/copy message`     | `channel` (TextChannel), `message_id` (str) | Copy a message posted by anyone.                    | Admin only       |
| `/copy post`        | `channel` (TextChannel, optional)           | Post the copied message in a channel.               | Admin only       |
| `/copy replace`     | `channel` (TextChannel), `message_id` (str) | Replace a message with the copied message.          | Admin only       |

---

## ⚙️ Config Commands

**Group:** `config`  
**Description:** Configuration commands.
### ⚙️ Config Commands (Planned/Upcoming)

**Group:** `config`  
**Description:** Configuration commands for roles, channels, and dynamic messages.

| Command                        | Arguments                                                                                                                        | Description                                                                                                   | Permissions      |
|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|------------------|
| `/config dynamic_message`       | `channel` (TextChannel), `type` (Schedule Post / Eureka Info Post)                                                              | Create or update a dynamic message (e.g., schedule or eureka info post) in the specified channel.             | Admin only       |
| `/config dynamic_message_remove`| `type` (Schedule Post / Eureka Info Post)                                                                                                                         | Remove a dynamic message (schedule or eureka info post) from the server.                                      | Admin only       |
| `/config role_assign`           | `role` (Role), `function` (Admin / Developer / Raid Leader / Main Passcode Ping / Support Passcode Ping / Recruitment Post Ping / Run notification / Eureka Tracker Notification / Notorious Monster Notification), `denominator` (optional, depends on function: Event Type, Event Category, Notorious Monster, Eureka Zone) | Assign a role to a specific function, with an optional denominator for more specific targeting.                | Admin only       |
| `/config role_remove`           | `role` (Role), `function` (same as above), `denominator` (optional, same as above)                                              | Remove a role assignment for a specific function and denominator.                                              | Admin only       |
| `/config channel_assign`        | `channel` (TextChannel), `function` (Main Passcodes / Support Passcodes / Logging / Recruitment / Event Notifications / Eureka Tracker Notifications / Notorious Monster Pings), `denominator` (optional, depends on function: Event Type, Event Category, Notorious Monster, Eureka Zone) | Assign a channel to a specific function, with an optional denominator for more specific targeting.             | Admin only       |
| `/config channel_remove`        | `channel` (TextChannel), `function` (Main Passcodes / Support Passcodes / Logging / Recruitment / Event Notifications / Eureka Tracker Notifications / Notorious Monster Pings), `denominator` (optional, depends on function: Event Type, Event Category, Notorious Monster, Eureka Zone) | Remove a channel assignment for a specific function and denominator.                                            | Admin only       |

**Notes:**
- The `denominator` argument is optional and its meaning depends on the selected function (e.g., Event Type, Event Category, Notorious Monster, Eureka Zone).

---

## 🏰 Eureka Commands

**Group:** `eureka`  
**Description:** Eureka commands.

| Command           | Arguments                       | Description                 | Permissions      |
|-------------------|---------------------------------|-----------------------------|------------------|
| `/eureka weather` | `share_with_others` (bool, optional) | Get weather information.    |                  |

---

## 🏰 BA Commands

**Group:** `ba`  
**Description:** Baldesion Arsenal commands.

| Command           | Arguments | Description                        | Permissions      |
|-------------------|-----------|------------------------------------|------------------|
| `/ba portals`     |           | BA Map with portals macro          |                  |
| `/ba rooms`       |           | BA Rooms Image                     |                  |
| `/ba raiden`      |           | BA Raiden Waymarks                 |                  |
| `/ba av`          |           | BA AV Waymarks                     |                  |
| `/ba ozma`        |           | BA Ozma help post                  |                  |
| `/ba fairy`       |           | Hydatos Fairy guide                |                  |
| `/ba trapping`    |           | BA trapping guide                  |                  |
| `/ba entrance`    |           | BA entrance guide                  |                  |

---

## 🧪 Logos Commands

**Group:** `logos`  
**Description:** Logos action commands.

| Command           | Arguments | Description                                   | Permissions      |
|-------------------|-----------|-----------------------------------------------|------------------|
| `/logos crafting` |           | Guide to crafting logos actions               |                  |
| `/logos wisdoms`  |           | Spirit of the remembered + Wisdom explanations|                  |
| `/logos actions`  |           | Logos action detailed explanations            |                  |
| `/logos tank`     |           | Tank logos actions                            |                  |
| `/logos healer`   |           | Healer logos actions                          |                  |
| `/logos melee`    |           | Melee logos actions                           |                  |
| `/logos ranged`   |           | Ranged/Mage logos actions                     |                  |
| `/logos mage`     |           | Ranged/Mage logos actions                     |                  |
| `/logos utility`  |           | Utility logos actions                         |                  |
| `/logos website`  |           | [Logograms website](https://ffxiv-eureka.com/logograms)            |                  |

---

## 🔔 Ping Commands

**Group:** `ping`  
**Description:** Ping people for notorious monster spawns.

| Command           | Arguments                       | Description                                 | Permissions      |
|-------------------|---------------------------------|---------------------------------------------|------------------|
| `/ping spawn`     | `notorious_monster` (str), `text` (str) | Ping a Eureka NM.                           |                  |

---

## 📝 Note
- Most commands support autocomplete for arguments (e.g., event types, roles, monsters).
- For full argument details and advanced usage, see the code.