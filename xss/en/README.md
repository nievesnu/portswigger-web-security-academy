# Cross-site scripting (XSS): PortSwigger Web Security Academy notes

> 🇪🇸 [Versión en español](../README.md)

Study summary of the **cross-site scripting** topic from the [Web Security Academy](https://portswigger.net/web-security/cross-site-scripting).
Use it as a quick guide and as a checklist while you do the labs.

> ⚠️ Practice **only** in PortSwigger's labs or in your own environments. Trying this against real sites without permission is illegal.

---

## 1. What is it?

XSS happens when a vulnerable site ends up **serving the attacker's JavaScript** to other users. That code runs in the victim's browser as if it came from the site itself, so it bypasses the **same-origin policy** (the rule that keeps sites apart from each other).

**What can be achieved:**
- Impersonating the victim and doing anything they can do.
- Reading any data the victim can access.
- Capturing their login credentials.
- Virtually defacing the site or injecting trojan functionality into it.
- If the victim is an administrator, taking control of the whole application.

### Impact by context

| Application | Typical impact |
|---|---|
| Brochure site, anonymous users and everything public | Low |
| Sensitive data (banking, email, healthcare records) | Serious |
| The victim has elevated privileges | Critical: full control of the app and of every user |

---

## 2. Proof of concept (PoC)

To confirm an XSS, it's enough to make **your own browser** run some JavaScript:

```html
<script>alert(1)</script>
```

- `alert()` is the classic choice: short, harmless and easy to spot. Most labs are solved by calling it in the simulated victim's browser.
- Since **Chrome 92** (July 2021), cross-origin iframes can't call `alert()`. In those cases use **`print()`** as the PoC; the affected labs accept it.

---

## 3. XSS types

| Type | Where the script comes from | Where the flaw is |
|---|---|---|
| **Reflected** | The current HTTP request | Server |
| **Stored** (persistent or second-order) | The site's database | Server |
| **DOM-based** | A source read by client-side JavaScript | Client |

### 3.1 Reflected XSS

The simplest one. The app takes data from the request and puts it **as is** into the immediate response.

Normal use:
```
https://insecure-website.com/status?message=All+is+well.
→ <p>Status: All is well.</p>
```
Attack:
```
https://insecure-website.com/status?message=<script>/*+Bad+stuff+here...+*/</script>
→ <p>Status: <script>/* Bad stuff here... */</script></p>
```
The attacker has to get the victim to **visit their URL**. The script then runs inside the victim's session.

### 3.2 Stored XSS

The app stores data from an untrusted source and **later** includes it in its responses without protecting it. There's no need to trick the victim with a link: visiting the page is enough.

Typical sources:
- Blog comments, chat nicknames, contact details on an order.
- Other external sources: emails received over SMTP in a webmail app, social media posts in a marketing app, network traffic in a monitoring tool.

Example on a message board:
```html
<p>Hello, this is my message!</p>
<p><script>/* Bad stuff here... */</script></p>
```

### 3.3 DOM-based XSS

The flaw is in **client-side JavaScript**: it reads untrusted data (*source*) and writes it unsafely into the DOM (*sink*).

```javascript
var search = document.getElementById('search').value;
var results = document.getElementById('results');
results.innerHTML = 'You searched for: ' + search;
```
If the attacker controls `search`:
```html
You searched for: <img src=1 onerror='/* Bad stuff here... */'>
```
The value usually comes from the URL (e.g. the query string), so it's delivered just like a reflected XSS: with a malicious link.

---

## 4. How to find it (checklist)

**Reflected and stored:**
1. Submit a simple, unique value (e.g. `xss1234abc`) at **every entry point**.
2. Find **where** that value shows up in the HTTP responses.
3. For each location, check the **context** (between HTML tags, inside an attribute, inside a JavaScript string…) and try a payload that fits that context.

**DOM (from URL parameters):**
1. Put a unique value in the parameter.
2. Search for it in the DOM with the browser's **developer tools**.
3. Test each location.

**DOM (other sources and sinks):** if the source isn't the URL (e.g. `document.cookie`) or the sink isn't HTML (e.g. `setTimeout`), you have to **review the JavaScript** by hand. It's slow.

**Burp Scanner** (Burp Suite Professional) automates most of it, including static and dynamic analysis of JavaScript for DOM XSS.

---

## 5. Related defenses and techniques

- **Content Security Policy (CSP):** a browser mechanism that limits the impact of XSS. It can hinder or block exploitation, although it can often be bypassed.
- **Dangling markup injection:** a technique to steal data cross-domain when a full XSS isn't possible (because of filters or other defenses). It can be used, for example, to capture CSRF tokens and act on the victim's behalf.

---

## 6. How to prevent it

Usually several measures need to be **combined**:

| Measure | What it means |
|---|---|
| **Filter input** | When data arrives, validate it as strictly as possible against what's expected. |
| **Encode output** | When returning user-controllable data, encode it so it isn't interpreted as code. Depending on the context: HTML, URL, JavaScript or CSS (or several at once). |
| **Response headers** | For responses that shouldn't contain HTML or JS, use `Content-Type` and `X-Content-Type-Options` so the browser interprets them correctly. |
| **CSP** | Last line of defense, to reduce the severity of any XSS that slips through. |

**By language:**
- **PHP:** filter with a whitelist of characters and enforce types; in HTML contexts escape with `htmlentities` and `ENT_QUOTES`; in JavaScript contexts, Unicode escapes.
- **Java:** filter with a whitelist; encode HTML output with a library (e.g. Google Guava); in JavaScript contexts, Unicode escapes.

---

## 7. FAQ

- **Is it common?** Very: it's probably the most frequent web vulnerability. Even so, it seems to be exploited less than others.
- **XSS vs. CSRF:** XSS makes the site return malicious JavaScript; CSRF tricks the victim into performing actions they didn't intend.
- **XSS vs. SQL injection:** XSS is **client-side** and targets other users; SQLi is **server-side** and targets the database.

---

## 8. What now? (recommended path)

1. ☐ Read this README / the page once, all the way through.
2. ☐ *Apprentice* labs for reflected and stored XSS into an HTML context with nothing encoded.
3. ☐ **DOM XSS** labs (sinks such as `document.write` and `innerHTML`).
4. ☐ **Cross-site scripting contexts** section and its labs (attributes, JavaScript strings, templates).
5. ☐ **Exploiting XSS** section (stealing cookies, capturing passwords, performing CSRF via XSS).
6. ☐ **Content security policy** and **Dangling markup injection** sections.
7. ☐ Always keep the **XSS cheat sheet** open.

### My progress

Lab progress is kept in a single place: the [Progreso table in the PortSwigger index](../../README.md#progreso) (in Spanish). My write-ups go in the [labs/](../labs/README.md) folder.

---

## Links
- Topic: https://portswigger.net/web-security/cross-site-scripting
- All XSS labs: https://portswigger.net/web-security/all-labs#cross-site-scripting
- Cheat sheet: https://portswigger.net/web-security/cross-site-scripting/cheat-sheet
