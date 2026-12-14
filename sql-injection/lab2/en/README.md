# SQL injection vulnerability allowing login bypass

> 🇪🇸 [Versión en español](../README.md)

**PortSwigger Web Security Academy** lab.

<img width="885" height="105" alt="image" src="https://github.com/user-attachments/assets/0c76eab7-6e1e-43f4-af1f-dfdbe6507c4d" />


## Goal

Log in as the `administrator` user without knowing their password, by abusing a SQL injection in the login form.

## The vulnerability

The login form builds the SQL query by directly concatenating the username and password, without parameterized queries. The query looks something like this:

```sql
SELECT * FROM users WHERE username = '<username>' AND password = '<password>'
```

Since the input is not sanitized, the query logic can be changed by injecting SQL into the username field.

## Solution

1. Open the lab's **login** page.
2. In the **Username** field enter:

   ```
   administrator'--
   ```

3. In **Password** enter any value (it can be left empty).
4. Submit the form.

## Why it works

- The single quote `'` closes the username string.
- `--` starts a **SQL comment**, so everything after it (including the `AND password = '...'` check) is ignored.

The resulting query is effectively:

```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = '...'
```

In other words, the server only evaluates `username = 'administrator'` and ignores the password, granting access as the administrator.

## Result

You get into the panel as `administrator` and the lab is marked as **Solved**.

## Mitigation

- Use **parameterized queries / prepared statements** instead of concatenating strings.
- Validate and sanitize user input.
- Apply the principle of least privilege to the database account.
