# PortSwigger Web Security Academy

> 🇪🇸 [Versión en español](../README.md) · 📁 Part of my [cybersecurity portfolio](https://github.com/nievesnu/cybersecurity-portfolio)

Write-ups of the [PortSwigger Web Security Academy](https://portswigger.net/web-security) labs I complete. Each write-up explains the vulnerability, the payload used, why it works and how to mitigate it.

## Notes

- [SQL injection](../sql-injection/en/README.md): detection, attack types, prevention and lab path.
- [Cross-site scripting (XSS)](../xss/en/README.md): types (reflected, stored and DOM), how to find it, prevention and lab path.
- [Authentication](../authentication/en/README.md): factors, how flaws arise, where to look for them, how to defend and lab path.

## Progress

Lab progress is tracked in a single place: the [Progreso table in the Spanish index](../README.md#progreso). There, *Pendiente* means pending and *Completado* means completed.

## Structure

```
projects/portswigger/
├── README.md          # index and progress (Spanish)
├── en/
│   └── README.md      # this index, in English
├── authentication/
│   ├── README.md      # authentication notes (Spanish)
│   ├── en/
│   │   └── README.md  # authentication notes, in English
│   └── labs/          # authentication lab write-ups (Spanish)
├── xss/
│   ├── README.md      # XSS notes (Spanish)
│   ├── en/
│   │   └── README.md  # XSS notes, in English
│   └── labs/          # XSS lab write-ups (Spanish)
└── sql-injection/
    ├── README.md      # SQL injection notes (Spanish)
    ├── en/
    │   └── README.md  # SQL injection notes, in English
    ├── lab1/
    │   └── README.md  # write-up: hidden data in the WHERE clause (Spanish)
    ├── lab2/
    │   └── README.md  # write-up: login bypass (Spanish)
    └── lab3/
        └── README.md  # write-up: database type and version on Oracle (Spanish)
```

## Ethics

I only attack PortSwigger's labs, which are built for practice. PortSwigger publishes the solutions to its labs; here I document my own process.
