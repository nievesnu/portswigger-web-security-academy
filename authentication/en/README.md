# Authentication vulnerabilities: PortSwigger Web Security Academy notes

> 🇪🇸 [Versión en español](../README.md)

Study summary of the **authentication vulnerabilities** topic from the [Web Security Academy](https://portswigger.net/web-security/authentication).
Use it as a quick guide and as a checklist while you do the labs.

> ⚠️ Practice **only** in PortSwigger's labs or in your own environments. Trying this against real sites without permission is illegal.

---

## 1. What is authentication?

It's the process of **verifying the identity** of a user or client. Since any website is exposed to the whole internet, robust authentication is essential to its security.

### The three factors

| Factor | What it is | Examples |
|---|---|---|
| **Something you know** (knowledge factor) | A secret | Password, answer to a security question |
| **Something you have** (possession factor) | A physical object | Phone, security token |
| **Something you are or do** (inherence factor) | A personal trait | Biometrics, behavior patterns |

Authentication mechanisms use different technologies to verify one or more of these factors.

### Authentication vs. authorization

- **Authentication:** are you who you say you are? (is the person logging in as `Carlos123` really the one who created that account?)
- **Authorization:** are you allowed to do this? (once authenticated, can `Carlos123` view other users' data or delete accounts?)

---

## 2. Why they're so critical

They're conceptually easy to understand, but they're usually **critical** because authentication is the gateway to everything else.

**Impact:**
- If the attacker bypasses the login or guesses someone else's password, they get **everything that account has**: data and functionality.
- With a privileged account (e.g. an administrator) they can **control the whole application** and even reach internal infrastructure.
- Even a low-privileged account can give access to data it shouldn't (sensitive business information) or to **internal pages** that widen the attack surface. Many high-severity attacks aren't possible from public pages, but they are from the inside.

---

## 3. How they arise

Almost always for one of these two reasons:

1. **Weak mechanism:** it doesn't protect properly against **brute-force attacks**.
2. **Logic or implementation flaws:** they let the attacker **bypass authentication** entirely. This is called *broken authentication*.

Elsewhere in a website a logic flaw might just be odd behavior, but in authentication it almost certainly becomes a security issue.

---

## 4. Where to look for vulnerabilities

An authentication system usually has several distinct mechanisms. Some flaws show up in all of them; others are specific to each feature. PortSwigger splits them into three blocks, each with its own labs:

| Block | What gets attacked (typical examples) |
|---|---|
| **Password-based login** | Username enumeration through differences in responses, brute force, flawed brute-force protection (lockouts, attempt limits) |
| **Multi-factor authentication (MFA)** | Skipping the second step, flawed verification logic, brute-forcing codes |
| **Other mechanisms** | "Stay logged in", password reset and password change |

> 💡 Several labs require **enumerating usernames** and **brute-forcing passwords**. PortSwigger provides short lists of candidate usernames and passwords to use in the labs.

### Third-party authentication

Once you finish the main block, the next step is the **OAuth authentication** labs.

---

## 5. How to secure your own authentication

PortSwigger has a dedicated page (*How to secure your authentication mechanisms*). General ideas to keep in mind:

- Take care of credentials: always send them over HTTPS and never leak them anywhere.
- Don't rely on users choosing well: enforce an effective password policy.
- Prevent **username enumeration**: same messages, status codes and response times whether the user exists or not.
- **Robust** brute-force protection (a per-IP attempt limit that's hard to bypass, CAPTCHA after several failures).
- Thoroughly review the **verification logic** of every step.
- Don't forget "secondary" features (password reset or change), which are just as attackable.
- Implement **MFA** properly.

---

## 6. What now? (recommended path)

1. ☐ Read this README / the page once, all the way through.
2. ☐ Keep PortSwigger's **candidate usernames and passwords** lists at hand.
3. ☐ **Password-based login** section and its labs (username enumeration and brute force, with Burp Intruder).
4. ☐ **Multi-factor authentication** section and its labs.
5. ☐ **Other authentication mechanisms** section and its labs ("stay logged in" cookie, password reset and change).
6. ☐ Read **How to secure your authentication mechanisms**.
7. ☐ Next topic: **OAuth authentication**.

### My progress

Lab progress is kept in a single place: the [Progreso table in the PortSwigger index](../../README.md#progreso) (in Spanish). My write-ups go in the [labs/](../labs/README.md) folder.

---

## Links
- Topic: https://portswigger.net/web-security/authentication
- All authentication labs: https://portswigger.net/web-security/all-labs#authentication
- Candidate usernames: https://portswigger.net/web-security/authentication/auth-lab-usernames
- Candidate passwords: https://portswigger.net/web-security/authentication/auth-lab-passwords
- Securing authentication: https://portswigger.net/web-security/authentication/securing
