# SQL Injection (SQLi): PortSwigger Web Security Academy notes

> 🇪🇸 [Versión en español](../README.md)

Study summary of the **SQL injection** topic from the [Web Security Academy](https://portswigger.net/web-security/sql-injection).
Use it as a quick guide and as a checklist while you do the labs.

> ⚠️ Practice **only** in PortSwigger's labs or in your own environments. Trying this against real sites without permission is illegal.

---

## 1. What is it?

SQLi happens when the application puts what the user types directly into an SQL query. That lets the attacker **change the query** the app runs against its database.

**What can be achieved:**
- Reading data you shouldn't see (passwords, card numbers, other users' personal data).
- Modifying or deleting data.
- In some cases, compromising the server or causing a denial of service.
- Leaving a backdoor that goes unnoticed for a long time.

---

## 2. How to detect it (checklist)

Test at **every entry point** (URL parameters, forms, cookies, headers, JSON/XML…):

| Test | What to look for |
|---|---|
| Single quote `'` | Errors or odd behavior |
| SQL syntax that returns the original value vs. a different one | Systematic differences in the response |
| `OR 1=1` vs `OR 1=2` | Different responses depending on the condition |
| Time delay payloads | The response takes longer |
| OAST (out-of-band) payloads | DNS/HTTP interactions with a server you control |

It can also be automated with **Burp Scanner** (Burp Suite Professional).

### Where it can appear
Typically in the `WHERE` clause of a `SELECT`, but also:
- `UPDATE` → in the values or in the `WHERE`
- `INSERT` → in the inserted values
- `SELECT` → in the table/column name
- `SELECT` → in `ORDER BY`

---

## 3. Attack types and examples

### 3.1 Retrieving hidden data
Normal URL:
```
/products?category=Gifts
→ SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```
Attack with the `--` comment (it cancels the rest of the query):
```
/products?category=Gifts'--
→ SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1
```
Now unreleased products show up too. To see every category:
```
/products?category=Gifts'+OR+1=1--
```
> 💡 Careful with `OR 1=1`: if that same input ends up in an `UPDATE` or a `DELETE`, you can accidentally delete or overwrite data.

🧪 **Lab (Apprentice):** *SQL injection vulnerability in WHERE clause allowing retrieval of hidden data*

### 3.2 Subverting application logic (login bypass)
```
SELECT * FROM users WHERE username = 'wiener' AND password = 'bluecheese'
```
Username `administrator'--` and an empty password:
```
SELECT * FROM users WHERE username = 'administrator'--' AND password = ''
```
The password check disappears → you log in as admin.

🧪 **Lab (Apprentice):** *SQL injection vulnerability allowing login bypass*

### 3.3 UNION attacks (reading other tables)
If the app shows the query results, you can append another query with `UNION`:
```
' UNION SELECT username, password FROM users--
```
Requirements: the same number of columns and compatible types (covered in detail in the *UNION attacks* section).

### 3.4 Blind SQLi
The app returns neither the results nor the errors. Techniques:
- **Boolean-based:** the response changes depending on whether a condition is true or false (or by forcing a conditional error, e.g. division by zero).
- **Time-based:** you trigger a conditional delay and measure the response time.
- **Out-of-band (OAST):** you force a network request (e.g. DNS to a domain you control) and can exfiltrate data through that channel. It works when everything else fails.

### 3.5 Second-order (stored) SQLi
- **First-order:** input from the request is used unsafely, directly in the query.
- **Second-order:** the input is stored (safely) and **later** another part of the app retrieves it and uses it unsafely, because it considers it "trusted".

---

## 4. Examining the database

Each engine has its differences (string concatenation, comments, batched queries, platform-specific APIs, error messages). Check PortSwigger's **SQL injection cheat sheet**.

Useful once the SQLi is confirmed:
```sql
-- Version (Oracle)
SELECT * FROM v$version

-- List tables (most engines)
SELECT * FROM information_schema.tables
```
Knowing which version query works tells you which engine is behind it.

---

## 5. SQLi in other contexts (JSON / XML) and WAF bypass

Any input that ends up in a query counts, not just the query string. Some filters look for literal keywords; encoding characters can get past them. Example with an XML entity (`&#x53;` = `S`):
```xml
<stockCheck>
  <productId>123</productId>
  <storeId>999 &#x53;ELECT * FROM information_schema.tables</storeId>
</stockCheck>
```
The server decodes it before passing it to the SQL interpreter.

🧪 **Lab (Practitioner):** *SQL injection with filter bypass via XML encoding*
(Tip: Burp's **Hackvertor** extension helps encode the payload.)

---

## 6. How to prevent it

✅ **Parameterized queries (prepared statements)** instead of string concatenation.

❌ Vulnerable:
```java
String query = "SELECT * FROM products WHERE category = '" + input + "'";
Statement statement = connection.createStatement();
ResultSet resultSet = statement.executeQuery(query);
```
✅ Secure:
```java
PreparedStatement statement = connection.prepareStatement(
    "SELECT * FROM products WHERE category = ?");
statement.setString(1, input);
ResultSet resultSet = statement.executeQuery();
```

**Key rules:**
- The parameterized query string must **always be a hard-coded constant**, with no variable data from any source.
- Don't decide "case by case" which data can be trusted: it's easy to get it wrong.
- Parameters **don't work** for table/column names or for `ORDER BY`. There, use a **whitelist** of allowed values or change the logic.

---

## 7. What now? (recommended path)

1. ☐ Read this README / the page once, all the way through.
2. ☐ Install **Burp Suite Community** and set up your browser to use its proxy (or use Burp's built-in browser).
3. ☐ Do the 2 *Apprentice* labs: **hidden data** and **login bypass**.
4. ☐ Move on to the **SQL injection UNION attacks** section and its labs (find the number of columns → find a text column → extract data).
5. ☐ **Examining the database** section (engine version, listing tables/columns).
6. ☐ **Blind SQL injection** section (boolean, conditional errors, time delays, OAST).
7. ☐ The **filter bypass via XML encoding** lab.
8. ☐ Always keep the **SQL injection cheat sheet** open.

### My progress
Lab progress is kept in a single place: the [Progreso table in the PortSwigger index](../../README.md#progreso) (in Spanish).

---

## Links
- Topic: https://portswigger.net/web-security/sql-injection
- All SQLi labs: https://portswigger.net/web-security/all-labs#sql-injection
- Cheat sheet: https://portswigger.net/web-security/sql-injection/cheat-sheet
