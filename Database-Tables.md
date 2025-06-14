# Format

The database tables are written as a .yaml file in the following format:
```yaml
name: pg_table_name(string)
columns: (array of objects)
- name: pg_column_name(string)
  type: pg_column_type(string)
  primary_key: bool(optional)
  unique: bool(optional)
```

# Deciding on the [data type](https://www.postgresql.org/docs/current/datatype.html)

* **Datetime values**: `TIMESTAMP`. Make sure that the value python-side is in UTC.
* **Discord Snowflakes (IDs of any kind)**: `BIGINT`
    * When saving Discord Snowflakes for **named types (Channels, Guilds, Users, Roles)**, add a `VARCHAR(50)` field, saving the name of the said snowflake, to be able to more easily distinguish the data directly in the database.
* **Internal IDs**: `SERIAL` with `primary_key:true`
* **Dictionaries / JSON-Structures**: `JSON`
* **Enumerations**: `VARCHAR(30)`. Make enumerations readable. The performance gained through numeric Enumerations is so little that it's not worth it for the scope of this bot.
* Avoid `TEXT` type. I still have yet to see a benefit for it, the type seems rather slow to work with.
