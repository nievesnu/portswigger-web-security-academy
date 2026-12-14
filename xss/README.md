# Cross-site scripting (XSS): apuntes de PortSwigger Web Security Academy

> 🇬🇧 [English version](en/README.md)

Resumen de estudio del tema **cross-site scripting** de la [Web Security Academy](https://portswigger.net/web-security/cross-site-scripting).
Úsalo como guía rápida y como checklist mientras haces los labs.

> ⚠️ Practica **solo** en los labs de PortSwigger o en entornos propios. Probar esto contra sitios reales sin permiso es ilegal.

---

## 1. ¿Qué es?

Un XSS ocurre cuando una web vulnerable acaba **devolviendo JavaScript del atacante** a otros usuarios. Ese código se ejecuta en el navegador de la víctima como si fuera de la propia web, así que se salta la **same-origin policy** (la regla que separa unos sitios de otros).

**Qué se puede conseguir:**
- Hacerse pasar por la víctima y hacer cualquier cosa que ella pueda hacer.
- Leer cualquier dato al que la víctima tenga acceso.
- Capturar sus credenciales de login.
- Desfigurar la web (*defacement* virtual) o meterle funcionalidad troyana.
- Si la víctima es administradora, tomar el control de toda la aplicación.

### Impacto según el contexto

| Aplicación | Impacto típico |
|---|---|
| Web informativa, usuarios anónimos y todo público | Bajo |
| Datos sensibles (banca, correo, historiales médicos) | Grave |
| La víctima tiene privilegios elevados | Crítico: control total de la app y de todos los usuarios |

---

## 2. Prueba de concepto (PoC)

Para confirmar un XSS basta con hacer que **tu propio navegador** ejecute algo de JavaScript:

```html
<script>alert(1)</script>
```

- `alert()` es lo clásico: corto, inofensivo y se ve enseguida. La mayoría de labs se resuelven llamándolo en el navegador de la víctima simulada.
- Desde **Chrome 92** (julio 2021) los iframes de otro origen no pueden llamar a `alert()`. En esos casos usa **`print()`** como PoC; los labs afectados lo aceptan.

---

## 3. Tipos de XSS

| Tipo | De dónde sale el script | Dónde está el fallo |
|---|---|---|
| **Reflejado** (*reflected*) | De la petición HTTP actual | Servidor |
| **Almacenado** (*stored*, persistente o de segundo orden) | De la base de datos de la web | Servidor |
| **Basado en DOM** (*DOM-based*) | De una fuente que lee el JavaScript del cliente | Cliente |

### 3.1 XSS reflejado

El más sencillo. La app recibe un dato en la petición y lo mete **tal cual** en la respuesta inmediata.

Uso normal:
```
https://insecure-website.com/status?message=All+is+well.
→ <p>Status: All is well.</p>
```
Ataque:
```
https://insecure-website.com/status?message=<script>/*+Bad+stuff+here...+*/</script>
→ <p>Status: <script>/* Bad stuff here... */</script></p>
```
El atacante tiene que conseguir que la víctima **visite su URL**. Entonces el script corre dentro de la sesión de la víctima.

### 3.2 XSS almacenado

La app guarda un dato que viene de una fuente no fiable y **más tarde** lo incluye en sus respuestas sin protegerlo. No hace falta engañar a la víctima con un enlace: basta con que visite la página.

Fuentes típicas:
- Comentarios de un blog, nicks en un chat, datos de contacto de un pedido.
- Otras fuentes externas: correos recibidos por SMTP en un webmail, posts de redes sociales en una app de marketing, tráfico de red en una herramienta de monitorización.

Ejemplo en un tablón de mensajes:
```html
<p>Hello, this is my message!</p>
<p><script>/* Bad stuff here... */</script></p>
```

### 3.3 XSS basado en DOM

El fallo está en el **JavaScript del cliente**: lee un dato no fiable (*source*) y lo escribe de forma insegura en el DOM (*sink*).

```javascript
var search = document.getElementById('search').value;
var results = document.getElementById('results');
results.innerHTML = 'You searched for: ' + search;
```
Si el atacante controla `search`:
```html
You searched for: <img src=1 onerror='/* Bad stuff here... */'>
```
Normalmente el valor viene de la URL (p. ej. la query string), así que se entrega igual que un XSS reflejado: con un enlace malicioso.

---

## 4. Cómo encontrarlo (checklist)

**Reflejado y almacenado:**
1. Mete un valor único y simple (p. ej. `xss1234abc`) en **cada punto de entrada**.
2. Localiza **dónde** aparece ese valor en las respuestas HTTP.
3. Para cada sitio, mira el **contexto** (entre etiquetas HTML, dentro de un atributo, dentro de un string de JavaScript…) y prueba un payload adecuado a ese contexto.

**DOM (desde parámetros de la URL):**
1. Pon un valor único en el parámetro.
2. Búscalo en el DOM con las **herramientas de desarrollador** del navegador.
3. Prueba cada ubicación.

**DOM (otras fuentes y sinks):** si la fuente no es la URL (p. ej. `document.cookie`) o el sink no es HTML (p. ej. `setTimeout`), toca **revisar el JavaScript** a mano. Es lento.

**Burp Scanner** (Burp Suite Professional) automatiza la mayoría, incluido el análisis estático y dinámico del JavaScript para DOM XSS.

---

## 5. Defensas y técnicas relacionadas

- **Content Security Policy (CSP):** mecanismo del navegador que limita el impacto del XSS. Puede dificultar o impedir la explotación, aunque a menudo se puede saltar.
- **Dangling markup injection:** técnica para robar datos de otro dominio cuando no se puede hacer un XSS completo (por filtros u otras defensas). Sirve, por ejemplo, para capturar tokens CSRF y actuar en nombre de la víctima.

---

## 6. Cómo prevenirlo

Normalmente hace falta **combinar** varias medidas:

| Medida | En qué consiste |
|---|---|
| **Filtrar la entrada** | Al recibir el dato, validarlo de la forma más estricta posible según lo que se espera. |
| **Codificar la salida** | Al devolver datos controlables por el usuario, codificarlos para que no se interpreten como código. Según el contexto: HTML, URL, JavaScript o CSS (o varios a la vez). |
| **Cabeceras de respuesta** | En respuestas que no deberían llevar HTML ni JS, usar `Content-Type` y `X-Content-Type-Options` para que el navegador las interprete como toca. |
| **CSP** | Última línea de defensa para reducir la gravedad de los XSS que se escapen. |

**Por lenguaje:**
- **PHP:** filtrar con lista blanca de caracteres y forzar tipos; en contexto HTML escapar con `htmlentities` y `ENT_QUOTES`; en contexto JavaScript, escapes Unicode.
- **Java:** filtrar con lista blanca; codificar la salida HTML con una librería (p. ej. Google Guava); en contexto JavaScript, escapes Unicode.

---

## 7. Preguntas frecuentes

- **¿Es común?** Muchísimo: probablemente es la vulnerabilidad web más frecuente. Aun así, parece que se explota menos que otras.
- **XSS vs. CSRF:** el XSS hace que la web devuelva JavaScript malicioso; el CSRF engaña a la víctima para que haga acciones que no quería hacer.
- **XSS vs. SQL injection:** el XSS es de **cliente** y ataca a otros usuarios; la SQLi es de **servidor** y ataca a la base de datos.

---

## 8. ¿Y ahora qué hago? (ruta recomendada)

1. ☐ Lee este README / la página una vez entera.
2. ☐ Labs *Apprentice* de XSS reflejado y almacenado en contexto HTML sin codificar.
3. ☐ Labs de **DOM XSS** (sinks como `document.write` e `innerHTML`).
4. ☐ Sección **Cross-site scripting contexts** y sus labs (atributos, strings de JavaScript, plantillas).
5. ☐ Sección **Exploiting XSS** (robar cookies, capturar contraseñas, hacer CSRF con XSS).
6. ☐ Secciones **Content security policy** y **Dangling markup injection**.
7. ☐ Ten siempre abierto el **XSS cheat sheet**.

### Mi progreso

El progreso de los labs está en un solo sitio: la tabla de [Progreso del índice de PortSwigger](../README.md#progreso). Mis write-ups van en la carpeta [labs/](labs/README.md).

---

## Enlaces
- Tema: https://portswigger.net/web-security/cross-site-scripting
- Todos los labs de XSS: https://portswigger.net/web-security/all-labs#cross-site-scripting
- Cheat sheet: https://portswigger.net/web-security/cross-site-scripting/cheat-sheet
