# Background

During my development of this bot, the concept of circular references has been haunting me pretty heavily. Therefore, I tried to separate the project into individual, mostly unrelated modules.

# The bot

Program initializes by running [index.py](../blob/main/src/index.py).

This does multiple things:

1. Opens up the debugger at port 5678.
2. Loads dotenv variables
3. If launched with .env variable "WAIT_DEBUG=TRUE", it waits for the debugger to attach.
4. Initializes, updates and migrates the database tables.
5. Only after all this is the bot actually instatiated and initialized over [bot_init.py](../blob/main/src/bot_init.py)
6. client starts running.

## bot_init.py

The initialization of all global variables and caches is located in a separate unit from the bot itself (making [bot.py](../blob/main/src/bot.py) completely separate from the rest of the code, thus allowing it to be imported anywhere). 

Here, a couple of things are configured:

1. Bot setup_hook is initialized. 
    * This is ran every time the bot actually completely loses connection with discord.
    * This hook is required for loading command groups that are instantiated in the code.
    * This starts the task_loop, which is responsible for running background tasks (TODO: Tasks as a separete wiki page).
2. Reload hook is set, which is ran when the bot is forced to reload the cached data. This also restarts all tasks that are always periodically executed.
3. on_ready: This is executed only when the bot is started for the first time. Currently, the bot just sends a message in all of it's guilds' logging channels, saying it has started.
4. sync: This command is simply ran by writing /sync and it synchronizes the commands of the current guild with the actual bot commands. When using this command, you will need to restart your personal discord client, as commands are cached client side.
5. Task loop: This is a loop enabled by discord which allows executing background tasks. More about this can be found here (TODO: Tasks).

## bot.py

This contains the actual discord bot object. The discord Bot is a bindable singleton, meaning it can be bound to a property in another object, or it can be accessed by just calling the constructor (`Bot()`). Singleton objects cannot be instantiated multiple times, so calling the constructor multiple times is the same as saving it in a variable.

The `Bot` object contains an `_InnerClient`, which is the `discord.py`'s bot class and contains all information you need from the discord API. When any functions from the `_InnerClient` are needed, a wrapper function should be created in the `Bot` class.

# Commands

Discord commands can be found [here](../blob/main/src/commands).

Command groups (COGs) need to be registered in the [setup_hook](#bot_initpy). They require a unique name and a description, as well as at least one command. For detailed information about cogs, check out the discord.py documentation [here](https://discordpy.readthedocs.io/en/stable/ext/commands/cogs.html).

A command in this bot should always do one thing only: create a discord context, deferring the interaction, and pass the parameters to a Service/Worker/Some other class that has the implementation for what the command is supposed to do. This way, the same implementation can be added to the REST-API, allowing the browser version of the bot to execute the same task.

