# SQL injection in the WHERE clause allowing retrieval of hidden data

> 🇪🇸 [Versión en español](../README.md)

**Platform:** PortSwigger Web Security Academy
**Level:** Apprentice
**Status:** ✅ Solved
<img width="879" height="113" alt="image" src="https://github.com/user-attachments/assets/6c895680-89c7-450e-aec7-9a6cc4ae595b" />

## Goal

The shop filters products by category and only shows released ones (`released = 1`). The goal is to make the application show **all** products, including unreleased ones.

## Analysis

When you click a category, the URL looks like this:

```
/filter?category=Gifts
```

The backend most likely builds a query similar to this one:

```sql
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```

The `category` parameter goes straight into the query without sanitization, so it is injectable.

## Exploitation

1. **Check the injection:** adding a single quote (`'`) to the `category` parameter causes an error, which confirms the input breaks the SQL query.
2. **Final payload:** change the parameter like this:

   ```
   /filter?category=Gifts'+OR+1=1--
   ```

3. The resulting query looks like this:

   ```sql
   SELECT * FROM products WHERE category = 'Gifts' OR 1=1--' AND released = 1
   ```

   - `OR 1=1` makes the condition always true → it returns every product in every category.
   - `--` comments out the rest of the query, removing the `AND released = 1` filter → hidden products show up too.

4. The page shows all products and the lab is solved.

## Mitigation

- Use **parameterized queries / prepared statements** instead of concatenating user input.
- Validate input against an allowlist (for example, only valid categories).
- Apply the principle of least privilege to the database account.
