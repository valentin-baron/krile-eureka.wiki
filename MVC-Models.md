# MVC Model for Database Tables

This project uses a clear separation of concerns for handling database data, inspired by the MVC (Model-View-Controller) pattern. The three main components are **Structs**, **Providers**, and **Writers**. This approach ensures robust type safety, validation, and maintainability when working with database-backed objects.

---

## 🧩 Structs

**Structs** are Python data classes that represent a single row from a database table.  
- Each struct is strongly typed and only manages its own data.
- Structs are responsible for converting and correcting primitive types when reading from the database.
- Every field in a struct defaults to `Unassigned`, a special sentinel value.  
  - This makes it easy to distinguish between a field that is intentionally set to `None` (null in the database) and a field that is not referenced at all.
- **Structs are used as "template parameters" for both Providers and Writers:**  
  - To search for records, you pass a Struct with the desired fields set:  
    `SomeProvider().find(SomeStruct(guild_id=5))`
  - To write or update records, you pass a Struct with the fields you want to set:  
    `SomeWriter().write(SomeStruct(guild_id=5, myvalue='testing', some_field_i_want_to_set_to_null=None))`

---

## 🔍 Providers

**Providers** are responsible for reading and filtering data from the database.
- They offer methods like `find` and `find_all` to retrieve data.
- When a provider fetches data, it caches the result set for efficient re-use.
- Providers never modify the database—they are strictly for reading and filtering.
- **Providers use Structs as templates** to specify search criteria.

---

## ✍️ Writers

**Writers** handle all database write operations.
- Writers validate data before writing, ensuring that all changes are allowed and consistent.
- They enforce permissions and perform sanity checks, especially when data integrity depends on other tables.
- Writers are the only component allowed to modify the database.
- **Writers use Structs as templates** to specify which fields to write or update.

---

## Why This Separation?

- **Clarity:** Each component has a single responsibility, making the codebase easier to understand and maintain.
- **Safety:** Validation and permission checks are centralized in Writers, reducing the risk of accidental or unauthorized changes.
- **Performance:** Providers can cache query results, reducing redundant database access.
- **Flexibility:** Structs can be easily extended or adapted for new tables or fields without affecting database logic.

---

**In summary:**  
- Use **Structs** for representing and manipulating single rows of data.
- Use **Providers** for reading and filtering data from the database, passing Structs as search templates.
- Use **Writers** for validating and writing data to the database, passing Structs as write templates.

This model helps keep your data layer robust, maintainable, and secure.