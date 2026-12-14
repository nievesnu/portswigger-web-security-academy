# SQL Injection (SQLi): apuntes de PortSwigger Web Security Academy

> 🇬🇧 [English version](en/README.md)

Resumen de estudio del tema **SQL injection** de la [Web Security Academy](https://portswigger.net/web-security/sql-injection).
Úsalo como guía rápida y como checklist mientras haces los labs.

> ⚠️ Practica **solo** en los labs de PortSwigger o en entornos propios. Probar esto contra sitios reales sin permiso es ilegal.

---

## 1. ¿Qué es?

Una SQLi ocurre cuando la aplicación mete lo que escribe el usuario directamente dentro de una consulta SQL. Así el atacante puede **cambiar la consulta** que la app lanza contra su base de datos.

**Qué se puede conseguir:**
- Leer datos que no te tocan (contraseñas, tarjetas, datos personales de otros usuarios).
- Modificar o borrar datos.
- En algunos casos, comprometer el servidor o provocar una denegación de servicio.
- Dejar una puerta trasera que pase desapercibida mucho tiempo.

---

## 2. Cómo detectarla (checklist)

Prueba en **cada punto de entrada** (parámetros de URL, formularios, cookies, cabeceras, JSON/XML…):

| Prueba | Qué buscar |
|---|---|
| Comilla simple `'` | Errores o comportamiento raro |
| Sintaxis SQL que devuelva el valor original vs. otro distinto | Diferencias sistemáticas en la respuesta |
| `OR 1=1` vs `OR 1=2` | Respuestas distintas según la condición |
| Payloads de retardo (time delay) | La respuesta tarda más |
| Payloads OAST (out-of-band) | Interacciones DNS/HTTP hacia un servidor tuyo |

También se puede automatizar con **Burp Scanner** (Burp Suite Professional).

### Dónde puede aparecer
Lo típico es la cláusula `WHERE` de un `SELECT`, pero también:
- `UPDATE` → en los valores o en el `WHERE`
- `INSERT` → en los valores insertados
- `SELECT` → en el nombre de tabla/columna
- `SELECT` → en `ORDER BY`

---

## 3. Tipos de ataque y ejemplos

### 3.1 Recuperar datos ocultos
URL normal:
```
/products?category=Gifts
→ SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```
Ataque con comentario `--` (anula el resto de la consulta):
```
/products?category=Gifts'--
→ SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1
```
Ahora salen también los productos no publicados. Para ver todas las categorías:
```
/products?category=Gifts'+OR+1=1--
```
> 💡 Cuidado con `OR 1=1`: si ese mismo input acaba en un `UPDATE` o `DELETE`, puedes borrar o machacar datos sin querer.

🧪 **Lab (Apprentice):** *SQL injection vulnerability in WHERE clause allowing retrieval of hidden data*

### 3.2 Alterar la lógica de la aplicación (bypass de login)
```
SELECT * FROM users WHERE username = 'wiener' AND password = 'bluecheese'
```
Usuario `administrator'--` y contraseña vacía:
```
SELECT * FROM users WHERE username = 'administrator'--' AND password = ''
```
La comprobación de la contraseña desaparece → entras como admin.

🧪 **Lab (Apprentice):** *SQL injection vulnerability allowing login bypass*

### 3.3 Ataques UNION (leer otras tablas)
Si la app muestra los resultados de la consulta, puedes añadir otra con `UNION`:
```
' UNION SELECT username, password FROM users--
```
Requisitos: mismo número de columnas y tipos compatibles (se ve en detalle en la sección *UNION attacks*).

### 3.4 SQLi ciega (blind)
La app no devuelve los resultados ni los errores. Técnicas:
- **Boolean-based:** la respuesta cambia según una condición sea verdadera o falsa (o forzando un error condicional, p. ej. división por cero).
- **Time-based:** se provoca un retardo condicional y se mide el tiempo de respuesta.
- **Out-of-band (OAST):** se fuerza una petición de red (p. ej. DNS a un dominio tuyo) y se puede exfiltrar información por ese canal. Funciona cuando lo demás falla.

### 3.5 SQLi de segundo orden (stored)
- **Primer orden:** el input de la petición se usa de forma insegura directamente en la consulta.
- **Segundo orden:** el input se guarda (de forma segura) y **más tarde** otra parte de la app lo recupera y lo usa sin protección, porque lo considera "de confianza".

---

## 4. Examinar la base de datos

Cada motor tiene diferencias (concatenación de strings, comentarios, consultas apiladas, APIs propias, mensajes de error). Consulta el **SQL injection cheat sheet** de PortSwigger.

Útil una vez confirmada la SQLi:
```sql
-- Versión (Oracle)
SELECT * FROM v$version

-- Listar tablas (la mayoría de motores)
SELECT * FROM information_schema.tables
```
Saber qué consulta de versión funciona te dice qué motor hay detrás.

---

## 5. SQLi en otros contextos (JSON / XML) y bypass de WAF

Cualquier input que acabe en una consulta vale, no solo la query string. Algunos filtros buscan palabras clave literales; codificar caracteres puede saltárselos. Ejemplo con entidad XML (`&#x53;` = `S`):
```xml
<stockCheck>
  <productId>123</productId>
  <storeId>999 &#x53;ELECT * FROM information_schema.tables</storeId>
</stockCheck>
```
El servidor lo decodifica antes de pasarlo al intérprete SQL.

🧪 **Lab (Practitioner):** *SQL injection with filter bypass via XML encoding*
(Pista: la extensión **Hackvertor** de Burp ayuda a codificar el payload.)

---

## 6. Cómo prevenirla

✅ **Consultas parametrizadas (prepared statements)** en lugar de concatenar strings.

❌ Vulnerable:
```java
String query = "SELECT * FROM products WHERE category = '" + input + "'";
Statement statement = connection.createStatement();
ResultSet resultSet = statement.executeQuery(query);
```
✅ Seguro:
```java
PreparedStatement statement = connection.prepareStatement(
    "SELECT * FROM products WHERE category = ?");
statement.setString(1, input);
ResultSet resultSet = statement.executeQuery();
```

**Reglas clave:**
- El string de la consulta parametrizada debe ser **siempre una constante fija**, sin datos variables de ningún origen.
- No decidas "caso por caso" qué datos son de fiar: es fácil equivocarse.
- Los parámetros **no sirven** para nombres de tabla/columna ni para `ORDER BY`. Ahí usa una **lista blanca** de valores permitidos o cambia la lógica.

---

## 7. ¿Y ahora qué hago? (ruta recomendada)

1. ☐ Lee este README / la página una vez entera.
2. ☐ Instala **Burp Suite Community** y configura el navegador con su proxy (o usa el navegador integrado de Burp).
3. ☐ Haz los 2 labs *Apprentice*: **hidden data** y **login bypass**.
4. ☐ Pasa a la sección **SQL injection UNION attacks** y sus labs (determinar nº de columnas → columna de texto → extraer datos).
5. ☐ Sección **Examining the database** (versión del motor, listar tablas/columnas).
6. ☐ Sección **Blind SQL injection** (boolean, errores condicionales, time delays, OAST).
7. ☐ Lab de **filter bypass via XML encoding**.
8. ☐ Ten siempre abierto el **SQL injection cheat sheet**.

### Mi progreso
El progreso de los labs está en un solo sitio: la tabla de [Progreso del índice de PortSwigger](../README.md#progreso).

---

## Enlaces
- Tema: https://portswigger.net/web-security/sql-injection
- Todos los labs de SQLi: https://portswigger.net/web-security/all-labs#sql-injection
- Cheat sheet: https://portswigger.net/web-security/sql-injection/cheat-sheet
