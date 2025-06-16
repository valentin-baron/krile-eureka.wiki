# 🎯 Purpose

Running discord commands is quite different than just sending an API request with changes to a table. Discord commands use [Interactions](https://discordpy.readthedocs.io/en/stable/interactions/api.html), which need to be fulfilled.

For this purpose, the [ExecutionContext](../blob/main/src/models/context/__init__.py) class serves as an object that will do multiple things:
* 🔒 Always execute code in a transaction, securing database integrity.
* 🧾 Allow detailed logging of the process.
* 🛡️ Enable validation of user privileges for explicit actions.
* ⚠️ Simplify error-handling, by eliminating its requirement.

# Usage

To obtain a context, call `basic_context()` or `discord_context`. This needs to happen on top-level of the current workflow.

After obtaining it, the workflows will enter the context using `with context:`. This ensures the code is wrapped and prevents exception leakage.

To log anything, simply call:  
`context.log('message')`

To assert minimum permissions:  
`context.assert_permissions(...)`

✔️ When validating code, use [assertions](https://docs.python.org/3/reference/simple_stmts.html#grammar-token-python-grammar-assert_stmt).

## 🧪 How does it work?

Entering and exiting a context recursively does not affect it.

When `context.log(...)` is called, its internal log is appended and flushed upon exit.  

If an error occurs during exit, the last `context.__exit__` will append it to the log.

When flushing, the context will:
- Relay its log to a `Logger` object.
- (If using `discord_context`) respond to the interaction with the same message.