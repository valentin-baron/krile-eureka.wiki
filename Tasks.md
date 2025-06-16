# Background Tasks

Background tasks are scheduled workflows that allow the bot to automatically execute actions at specific times or intervals. This system ensures that important operations—like sending messages, updating posts, or running maintenance—happen reliably and on schedule.

---

## Types of Background Tasks

There are **two main types** of background tasks:

### 1. Runtime Tasks

- **What are they?**  
  Runtime tasks are tasks that are automatically scheduled by the bot at regular intervals (e.g., every minute) as long as the bot is running.
- **How do they work?**  
  These tasks do **not** require manual scheduling or database entries. Instead, the bot itself ensures they are always scheduled and executed at the correct intervals, even after a restart.
- **Typical use case:**  
  - Updating the bot’s status every minute.

### 2. Normal Tasks

- **What are they?**  
  Normal tasks are persistent and are stored in the database. They are scheduled to run at a specific time, even if the bot restarts.
- **How do they work?**  
  When a normal task is scheduled, an entry is saved in the database with all the information needed for execution.
- **Typical use case:**  
  - Sending event passcodes to party leaders before a scheduled run.

---

## How It Works

- **Scheduling:**  
  Tasks can be scheduled to run at a specific time or at regular intervals.
- **Execution:**  
  The bot continuously checks for tasks that are due and executes them automatically.
- **Persistence:**  
  - **Runtime tasks** are always scheduled by the bot itself and will resume automatically after a restart.
  - **Normal tasks** are saved in the database and survive bot restarts.

---

## Why use background tasks?

- **Automation:**  
  Automate repetitive or time-sensitive actions without manual intervention.
- **Reliability:**  
  Ensure important actions happen on time, every time.
- **Separation of concerns:**  
  Keep scheduled logic separate from command handling and user interactions.

---

**In summary:**  
Background tasks make your bot smarter and more reliable by automating actions at the right time, whether they need to persist across restarts (normal tasks) or are automatically managed by the bot at regular intervals (runtime tasks).