# What Are Workflows?

Workflows are a way to organize and execute complex, multi-step processes in the bot.  
Instead of scattering logic across many files or functions, each workflow is encapsulated in its own class or object, making the codebase cleaner, more maintainable, and easier to understand.

---

## Why Use Workflows?

Whenever a user action triggers a series of related operations—especially when those operations involve multiple systems or steps—a workflow ensures everything happens in the correct order and context.

---

## Example: Notorious Monster Ping

When a user runs `/ping spawn` to notify others about a notorious monster spawn, the **EurekaPingWorkflow** handles the process:

1. **Find the correct channel** for the notification.
2. **Gather all roles** that should be pinged.
3. **Create the notification message.**
4. **Send the message** to the appropriate channel.
5. **Respond to the user** and log the action.

All these steps are wrapped in a single workflow, making the process robust and easy to extend.

---

## Example: Scheduling an Event

When a raid leader uses `/schedule add`, a workflow might:

1. **Add the event** to the database using a [Data Writer](MVC-Models).
2. **Update the schedule post** in the relevant channel.
3. **Post the party leader message.**
4. **Schedule any related tasks** (like reminders).
5. **Send notifications** to the appropriate users or roles.
6. **Respond to the user** with a confirmation.

---

## Benefits

- **Clarity:** Each workflow encapsulates all logic for a specific process.
- **Reusability:** Workflows can be reused in different contexts or triggered by different commands.
- **Context Management:** Workflows can be executed within different [Execution Contexts](Execution-Context), allowing for better logging, error handling, and permission checks.

---

**In summary:**  
Workflows make it easy to manage and extend complex bot actions, ensuring all necessary steps are performed reliably and in the right order.