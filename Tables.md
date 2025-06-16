# Database Tables Documentation

## Table of Contents

- [api_users](#api_users)
- [buttons](#buttons)
- [channel_assignments](#channel_assignments)
- [docs](#docs)
- [event_templates](#event_templates)
- [event_users](#event_users)
- [events](#events)
- [faq](#faq)
- [message_assignments](#message_assignments)
- [role_assignments](#role_assignments)
- [tasks](#tasks)
- [trackers](#trackers)

---

## api_users

> ℹ️ This table is not yet in use

**Description:**  
Stores API user session information.

| Name          | Type        | Unique | Primary Key | Description                        |
|---------------|-------------|--------|-------------|------------------------------------|
| id            | BIGINT      | Yes    | Yes         | Unique identifier for the API user |
| name          | VARCHAR(50) |        |             | Username or display name           |
| user_token    | TEXT        |        |             | API token for authentication       |
| session_token | TEXT        |        |             | Session token for active sessions  |

---

## buttons

**Description:**  
The UI buttons for saving and restoring the functionality of buttons after the bot restarts.

| Name        | Type        | Unique | Primary Key | Description                                 |
|-------------|-------------|--------|-------------|---------------------------------------------|
| button_id   | VARCHAR(50) | Yes    | Yes         | Unique identifier for the button            |
| button_type | VARCHAR(30) |        |             | Defines what the button actually does       |
| channel_id  | BIGINT      |        |             | Discord channel ID where message is posted  |
| channel_name| VARCHAR(100)|        |             | Name of the discord channel                 |
| message_id  | BIGINT      |        |             | Associated message ID                       |
| emoji       | VARCHAR(2)  |        |             | Emoji displayed on the button               |
| label       | VARCHAR(50) |        |             | Displayed text                              |
| style       | VARCHAR(30) |        |             | Button style / color                        |
| row         | INTEGER     |        |             | Row position in the UI                      |
| index       | INTEGER     |        |             | Index within the row                        |
| role        | BIGINT      |        |             | Role associated with the button             |
| party       | INTEGER     |        |             | Party indicator for event recruitment       |
| event_id    | INTEGER     |        |             | Linked event ID                             |

---

## channel_assignments

**Description:**  
Assigns channels to specific event types, categories, and functions.

| Name             | Type         | Unique | Primary Key | Description                                   |
|------------------|--------------|--------|-------------|-----------------------------------------------|
| id               | SERIAL       | Yes    |             | Unique identifier for the assignment          |
| guild_id         | BIGINT       |        |             | Discord guild ID                              |
| guild_name       | VARCHAR(100) |        |             | Name of the guild                             |
| channel_id       | BIGINT       |        |             | Channel ID                                    |
| channel_name     | VARCHAR(100) |        |             | Name of the channel                           |
| function         | VARCHAR(30)  |        |             | Function or purpose of the channel            |
| denominator      | VARCHAR(30)  |        |             | Decides which field is used to be paired with the function. |
| event_type       | VARCHAR(30)  |        |             | Denominator field: Type of event                                 |
| event_category   | VARCHAR(30)  |        |             | Denominator field: Category of the event                         |
| notorious_monster| VARCHAR(30)  |        |             | Denominator field: Name of the notorious monster |
| eureka_instance  | VARCHAR(30)  |        |             | Denominator field: Eureka instance identifier                    |

---

## docs

> ℹ️ This table is not yet in use

**Description:**  
Stores documentation for a guild.

| Name     | Type   | Unique | Primary Key | Description                       |
|----------|--------|--------|-------------|-----------------------------------|
| id       | SERIAL | Yes    |             | Unique document ID                |
| guild_id         | BIGINT       |        |             | Discord guild ID                              |
| guild_name       | VARCHAR(100) |        |             | Name of the guild                             |
| name     | VARCHAR(50) |   |             | Documentation piece name          |
| data     | JSON   |        |             | Document data in JSON format      |

---

## event_templates

**Description:**  
Guild specific event types.

| Name      | Type        | Unique | Primary Key | Description                      |
|-----------|-------------|--------|-------------|----------------------------------|
| guild_id  | BIGINT      |        |             | Discord guild/server ID          |
| event_type| VARCHAR(30) |        |             | Type of event                    |
| data      | JSON        |        |             | Template data in JSON format     |

### Event Template Data:

| Field                          | Type                | Default / Example                                      | Description                                                                                      |
|---------------------------------|---------------------|--------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| `type`                         | string              | "CUSTOM"                                               | The type name of event (e.g., BA, BARC, BASPEC).                                                       |
| `description`                   | string              | "Custom run"                                           | Full description of the event.                                                                   |
| `short_description`             | string              | "Custom run"                                           | Short description of the event.                                                                  |
| `category`                      | string (enum)       | "CUSTOM"                                               | Event category (e.g., BA, FT, CUSTOM, CHAOTIC, DRS, BOZJA).                                      |
| `use_recruitment_posts`         | boolean             | false                                                  | Whether to use recruitment posts for this event type.                                                 |
| `use_passcodes`                 | boolean             | false                                                  | Whether to use passcodes for this event type.                                                         |
| `recruitment_post_title`        | string              | `%time ST (%localtime LT): %description Party Leader Recruitment` | Template for the recruitment post title. Supports `%time`, `%localtime`, `%description`.         |
| `recruitment_post_text`         | string              | See code default                                       | Template for the recruitment post body. Supports placeholders for party leaders, support, etc.   |
| `party_descriptions`            | array of string     | ["1", "2", "3", "4", "5", "6", "Support"]              | List of descriptions for each party (6 main + support).                                          |
| `use_recruitment_post_threads`  | boolean             | false                                                  | Whether to use threads for recruitment posts.                                                    |
| `delete_recruitment_posts`      | boolean             | true                                                   | Whether to delete recruitment posts after the run is over.                                  |
| `recruitment_post_thread_title` | string              | "%time {description}"                                  | Template for the recruitment post thread title. Supports `%time`, `%description`.                |
| `use_support`                   | boolean             | false                                                  | Whether to use a support party.                                                                  |
| `main_passcode_text`            | string              | See code default                                       | Template for the main passcode message. Supports `%rl`, `%passcode`.                             |
| `support_passcode_text`         | string              | See code default                                       | Template for the support party passcode message. Supports `%rl`, `%passcode`.                    |
| `dm_title`                      | string              | "%time ST (%localtime LT) %description Passcode Notification" | Template for the DM title sent to users. Supports `%time`, `%localtime`, `%description`.         |
| `party_leader_dm_text`          | string              | See code default                                       | Template for the DM sent to party leaders. Supports `%party`, `%passcode`.                       |
| `support_party_leader_dm_text`  | string              | See code default                                       | Template for the DM sent to support party leaders. Supports `%passcode`.                         |
| `raid_leader_dm_text`           | string              | See code default                                       | Template for the DM sent to raid leaders. Supports `%passcode_main`, `%passcode_support`, `%support`, `%support=`, `%!support=`. |
| `pl_passcode_delay`             | integer (minutes)   | 30                                                     | Delay before sending the party leader passcode in minutes.                                                  |
| `support_passcode_delay`        | integer (minutes)   | 20                                                     | Delay before sending the support passcode in minutes.                                                       |
| `main_passcode_delay`           | integer (minutes)   | 15                                                     | Delay before sending the main passcode in minutes.                                                          |
| `schedule_entry_text`           | string              | See code default                                       | Template for schedule entry text. Supports `%time`, `%localtime`, `%description`, `%rl`, `%type`, `%support`, `%support=`, `%!support=`. |
| `passcode_post_title`           | string              | "%time ST (%localtime LT): %description Passcode"      | Template for the passcode post title. Supports `%time`, `%localtime`, `%description`.            |
| `is_signup`                     | boolean             | false                                                  | Whether this event is a signup event.                                                            |

---

## event_users

> ℹ️ This table is not yet in use

**Description:**  
Tracks users participating in events, including their roles and party assignments.

| Name           | Type         | Unique | Primary Key | Description                                 |
|----------------|--------------|--------|-------------|---------------------------------------------|
| id             | SERIAL       |        | Yes         | Unique identifier for the event user        |
| event_id       | INTEGER      |        |             | Associated event ID                         |
| user_id        | BIGINT       |        |             | User's Discord ID                           |
| user_name      | VARCHAR(100) |        |             | User's display name                         |
| is_party_leader| BOOLEAN      |        |             | Whether the user is a party leader          |
| party          | INTEGER      |        |             | Party number                                |
| slot           | INTEGER      |        |             | Slot number within the party                |
| slot_name      | VARCHAR(50)  |        |             | Name of the slot or role                    |

---

## events

**Description:**  
Stores information about scheduled events.

| Name                | Type         | Unique | Primary Key | Description                                 |
|---------------------|--------------|--------|-------------|---------------------------------------------|
| id                  | SERIAL       | Yes    | Yes         | Unique event ID                             |
| guild_id            | BIGINT       |        |             | Discord guild/server ID                     |
| guild_name          | VARCHAR(100) |        |             | Name of the guild/server                    |
| event_type          | VARCHAR(30)  |        |             | Type of event, has to match an event template type name. |
| timestamp           | TIMESTAMP    |        |             | Scheduled time of the event                 |
| custom_description  | VARCHAR(100) |        |             | Custom description for the event            |
| raid_leader         | BIGINT       |        |             | Discord User ID of the raid leader          |
| raid_leader_name    | VARCHAR(100) |        |             | Name of the raid leader                     |
| disable_support     | BOOLEAN      |        |             | Whether support is disabled                 |
| passcode_main       | INTEGER      |        |             | Main party passcode                         |
| passcode_support    | INTEGER      |        |             | Support party passcode                      |
| recruitment_post_id | BIGINT       |        |             | Recruitment post message ID                 |
| finished            | BOOLEAN      |        |             | Whether the event is finished               |
| canceled            | BOOLEAN      |        |             | Whether the event is canceled               |
| is_signup           | BOOLEAN      |        |             | Whether the event is a signup event         |

---

## faq

> ℹ️ This table is not yet in use

**Description:**  
Stores frequently asked questions and their answers for each guild.

| Name     | Type         | Unique | Primary Key | Description                       |
|----------|--------------|--------|-------------|-----------------------------------|
| id       | SERIAL       | Yes    |             | Unique FAQ entry ID               |
| guild_id | BIGINT       |        |             | Discord guild/server ID           |
| pattern  | VARCHAR(100) |        |             | REGEX Pattern or keyword for the FAQ |
| data     | JSON         |        |             | FAQ answer or data in JSON format |

---

## message_assignments

> ℹ️ This table is yet to be migrated

**Description:**  
Dynamic and stored messages.

| Name          | Type         | Unique | Primary Key | Description                                 |
|---------------|--------------|--------|-------------|---------------------------------------------|
| id            | SERIAL       | Yes    | Yes         | Unique assignment ID                        |
| guild_id      | BIGINT       |        |             | Discord guild ID                            |
| guild_name    | VARCHAR(100) |        |             | Name of the guild                           |
| channel_id    | BIGINT       |        |             | Discord Channel ID                          |
| channel_name  | VARCHAR(100) |        |             | Name of the channel                         |
| message_id    | BIGINT       |        |             | Discord Message ID                          |
| function      | VARCHAR(30)  |        |             | Function or purpose of the message          |
| denominator   | VARCHAR(30)  |        |             | Decides which field is used to be paired with the function. |
| event_type    | VARCHAR(30)  |        |             | Denominator field: Type of event                               |
| event_category| VARCHAR(30)  |        |             | Denominator field: Category of the event                       |

---

## role_assignments

> ℹ️ This table is yet to be migrated

**Description:**  
Assigns roles to users or events, including event categories and special functions.

| Name                | Type         | Unique | Primary Key | Description                                 |
|---------------------|--------------|--------|-------------|---------------------------------------------|
| id                  | SERIAL       | Yes    | Yes         | Unique assignment ID                        |
| guild_id            | BIGINT       |        |             | Discord guild/server ID                     |
| role_id             | BIGINT       |        |             | Role ID                                     |
| event_category      | VARCHAR(15)  |        |             | Category of the event                       |
| event_type          | VARCHAR(15)  |        |             | Type of event                               |
| function            | INTEGER      |        |             | Function or purpose of the role             |
| denominator         | INTEGER      |        |             | Additional grouping or filtering value      |
| notorious_monster   | VARCHAR(30)  |        |             | Name of the notorious monster (if applicable)|
| eureka_instance     | INTEGER      |        |             | Eureka instance number                      |
| eureka_instance_name| VARCHAR(50)  |        |             | Name of the Eureka instance                 |

---

## tasks

**Description:**  
Stores scheduled tasks for automation, including execution time and task data.

| Name           | Type         | Unique | Primary Key | Description                                 |
|----------------|--------------|--------|-------------|---------------------------------------------|
| id             | SERIAL       |        |             | Task ID                                     |
| execution_time | TIMESTAMP    |        |             | When the task should be executed            |
| task_type      | VARCHAR(30)  |        |             | Type of task                                |
| data           | JSON         |        |             | Task data in JSON format                    |

---

## trackers

**Description:**  
Assigns trackers to Eureka Instances.

| Name      | Type        | Unique | Primary Key | Description                       |
|-----------|-------------|--------|-------------|-----------------------------------|
| url       | VARCHAR(35) |        |             | URL of the tracker                |
| timestamp | TIMESTAMP   |        |             | Assignment time of the tracker    |
| zone      | VARCHAR(30) |        |             | Eureka Zone                       |