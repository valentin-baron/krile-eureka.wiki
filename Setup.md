# 🚀 Setup & Installation

## 🧱 Requirements

- 🐧 Docker
- 🧪 A Discord Bot Token (from the [Discord Developer Portal](https://discord.com/developers/applications))
- 🔐 A `.env` file or environment variables set for secrets/config

For coding purposes, you may want to install:

- ✅ Python 3.13+ with `pip` 
- 🗃️ PostgreSQL (This is required by the python [psycopg2](https://pypi.org/project/psycopg2/) package.)

---

## 📦 Clone the Repository

```bash
git clone https://github.com/Snowcaloid/krile-eureka.git
cd krile-eureka
```

## Prepare the environment variables:

| Variable | Required? | Description | Values / Remarks |
| -------- | :-------: | ----------- | ------ |
| WAIT_DEBUG | ❌ | Should the program halt at the beginning until a debugger is attached? | True (case-insensitive), everything else = False |
| DISCORD_TOKEN | ✅ | Discord bot's token. | Token from [Discord Developer Portal](https://discord.com/developers/applications) |
| OWNER_ID | ✅ | ID of the discord bot's owner. This person has full access to the bot. | ID can be found by using developer options in the discord client. |
| DB_USER | ✅ | Postgres user name | |
| DB_PASS | ✅ | Postgres user password | |
| PG_EMAIL | ❌ | PgAdmin Login E-Mail (does not have to exist) | |
| PG_PASS | ❌ | PgAdmin Login Password | |
| ASSET_LOADER_BASE_DIR | ✅ | Set this value to `/src` | `/src` |
| WEBSERVER_CLIENT_ID | ✅ | Client ID of the Web application used for discord OAuth. This can be a separate application from the Discord bot which is using the DISCORD_TOKEN. | |
| WEBSERVER_CLIENT_SECRET | ✅ | Client Secret accompanying the WEBSERVER_CLIENT_ID. | |
| WEBSERVER_REDIRECT_URI | ✅ | Management Frontent Redirect URL. | |

## Change local paths of `docker-compose-debug.yaml`.

## Invite the bot into your servers.

## Run the application using F5 in VS Code.

### Troubleshooting

When running pgadmin container, [this problem](https://stackoverflow.com/questions/64781245/permission-denied-var-lib-pgadmin-sessions-in-docker) may occur.