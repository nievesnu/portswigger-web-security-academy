# PortSwigger Web Security Academy

> 🇪🇸 [Versión en español](../README.md) · 📁 Part of my [cybersecurity portfolio](https://github.com/nievesnu/cybersecurity-portfolio)

Write-ups of the [PortSwigger Web Security Academy](https://portswigger.net/web-security) labs I complete. Each write-up explains the vulnerability, the payload used, why it works and how to mitigate it.

## Notes

- [SQL injection](../sql-injection/en/README.md): detection, attack types, prevention and lab path.
- [Cross-site scripting (XSS)](../xss/en/README.md): types (reflected, stored and DOM), how to find it, prevention and lab path.
- [Authentication](../authentication/en/README.md): factors, how flaws arise, where to look for them, how to defend and lab path.

## Progress

### SQL injection

| # | Lab | Level | Status | Write-up |
|---|-----|-------|--------|----------|
| 1 | SQL injection vulnerability in WHERE clause allowing retrieval of hidden data | Apprentice | ✅ Solved | [English](../sql-injection/lab1/en/README.md) · [Español](../sql-injection/lab1/README.md) |
| 2 | SQL injection vulnerability allowing login bypass | Apprentice | ✅ Solved | [English](../sql-injection/lab2/en/README.md) · [Español](../sql-injection/lab2/README.md) |
| 3 | SQL injection attack, querying the database type and version on Oracle | Practitioner | ✅ Solved | [English](../sql-injection/lab3/en/README.md) · [Español](../sql-injection/lab3/README.md) |

The full list, including pending XSS and authentication labs, is in the [Progreso table of the Spanish index](../README.md#progreso) (*Pendiente* = pending, *Completado* = completed).

## Structure

```
portswigger-web-security-academy/
├── README.md          # index and progress (Spanish)
├── en/
│   └── README.md      # this index, in English
├── authentication/
│   ├── README.md      # authentication notes (Spanish)
│   ├── en/README.md   # authentication notes, in English
│   └── labs/          # authentication lab write-ups
├── xss/
│   ├── README.md      # XSS notes (Spanish)
│   ├── en/README.md   # XSS notes, in English
│   └── labs/          # XSS lab write-ups
└── sql-injection/
    ├── README.md      # SQL injection notes (Spanish)
    ├── en/README.md   # SQL injection notes, in English
    ├── lab1/          # write-up: hidden data in the WHERE clause (ES + en/)
    ├── lab2/          # write-up: login bypass (ES + en/)
    └── lab3/          # write-up: database type and version on Oracle (ES + en/)
```

## Ethics

I only attack PortSwigger's labs, which are built for practice. PortSwigger publishes the solutions to its labs; here I document my own process.
