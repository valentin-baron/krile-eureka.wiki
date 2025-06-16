# ⚙️ Server Configuration Overview

For most bot commands to function correctly, **per-server configuration** is required. This ensures that messages are posted in the right channels and the appropriate roles are notified.

All setup is handled using the `/config` commands.

---

## 📝 Basic Configuration

### 🔧 Set a Logging Channel

Assign a channel to log bot activity:
```
/config channel_assign channel:#my-log-channel function:Logging
```
---

## 🧵 Dynamic Message Setup

Create a persistent post using: `/config dynamic_message`
This will generate a single dynamic message per server with:

- 📆 Schedule
- 📍 Eureka Trackers
- 🌤️ Eureka Weather

> ℹ️ *Only one dynamic message can exist per server.*

---

## 🎭 Event Types Configuration

Each event type requires multiple configuration steps:

### 🛰️ Channel Assignment

Use `/config channel_assign` to assign channels for:

- Recruitment posts  
- Passcode (and support passcode) messages  
- Event notifications  

### 🧑‍🤝‍🧑 Role Assignment

Use `/config role_assign` to assign roles for:

- Recruitment post pings  
- Passcode post pings (and optionally support passcode pings)  
- General event notifications  

---

## 🐉 Eureka Pings Configuration

You can configure **Notorious Monster alerts** and **Eureka Tracker updates** using:

- `/config channel_assign`
- `/config role_assign`

---

## 🖥️ Advanced Configuration

Newer customization options are only available through the **Management UI**.

---