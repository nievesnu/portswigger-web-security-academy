# PortSwigger Web Security Academy

> 🇬🇧 [English version](en/README.md) · 📁 Parte de mi [portfolio de ciberseguridad](https://github.com/nievesnu/cybersecurity-portfolio)

Write-ups de los labs de [PortSwigger Web Security Academy](https://portswigger.net/web-security) que voy completando. Cada write-up explica la vulnerabilidad, el payload usado, por qué funciona y cómo se mitiga.

## Apuntes

- [SQL injection](sql-injection/README.md): detección, tipos de ataque, prevención y ruta de labs.
- [Cross-site scripting (XSS)](xss/README.md): tipos (reflejado, almacenado y DOM), cómo encontrarlo, prevención y ruta de labs.
- [Autenticación](authentication/README.md): factores, cómo surgen los fallos, dónde buscarlos, cómo protegerse y ruta de labs.

## Progreso

Este es el único sitio donde llevo el progreso de los labs.

### SQL injection

| # | Lab | Nivel | Estado | Write-up |
|---|-----|-------|--------|----------|
| 1 | SQL injection vulnerability in WHERE clause allowing retrieval of hidden data | Apprentice | Completado | [Lab 1](sql-injection/lab1/README.md) |
| 2 | SQL injection vulnerability allowing login bypass | Apprentice | Completado | [Lab 2](sql-injection/lab2/README.md) |
| 3 | SQL injection attack, querying the database type and version on Oracle | Practitioner | Completado | [Lab 3](sql-injection/lab3/README.md) |
| 4 | UNION attacks (varios) | Practitioner | Pendiente | - |
| 5 | Examining the database (resto) | Practitioner | Pendiente | - |
| 6 | Blind SQL injection (varios) | Practitioner | Pendiente | - |
| 7 | SQL injection with filter bypass via XML encoding | Practitioner | Pendiente | - |

### Cross-site scripting (XSS)

Write-ups en [xss/labs/](xss/labs/README.md).

| # | Lab | Nivel | Estado | Write-up |
|---|-----|-------|--------|----------|
| 1 | XSS reflejado y almacenado (Apprentice) | Apprentice | Pendiente | - |
| 2 | DOM XSS (varios) | Apprentice / Practitioner | Pendiente | - |
| 3 | Contextos de XSS (varios) | Practitioner | Pendiente | - |
| 4 | Explotar XSS (cookies, contraseñas, CSRF) | Practitioner | Pendiente | - |
| 5 | Content security policy y dangling markup | Practitioner / Expert | Pendiente | - |

### Autenticación

Write-ups en [authentication/labs/](authentication/labs/README.md).

| # | Lab | Nivel | Estado | Write-up |
|---|-----|-------|--------|----------|
| 1 | Login con contraseña (varios) | Apprentice / Practitioner | Pendiente | - |
| 2 | Autenticación multifactor (varios) | Apprentice / Practitioner | Pendiente | - |
| 3 | Otros mecanismos (varios) | Apprentice / Practitioner | Pendiente | - |

## Estructura

```
projects/portswigger/
├── README.md          # este índice y el progreso
├── en/
│   └── README.md      # este índice, en inglés
├── authentication/
│   ├── README.md      # apuntes de autenticación
│   ├── en/
│   │   └── README.md  # apuntes de autenticación, en inglés
│   └── labs/          # write-ups de los labs de autenticación
├── xss/
│   ├── README.md      # apuntes de XSS
│   ├── en/
│   │   └── README.md  # apuntes de XSS, en inglés
│   └── labs/          # write-ups de los labs de XSS
└── sql-injection/
    ├── README.md      # apuntes de SQL injection
    ├── en/
    │   └── README.md  # apuntes de SQL injection, en inglés
    ├── lab1/
    │   └── README.md  # write-up: datos ocultos en la cláusula WHERE
    ├── lab2/
    │   └── README.md  # write-up: bypass del login
    └── lab3/
        └── README.md  # write-up: tipo y versión de la base de datos (Oracle)
```

## Ética

Solo ataco los laboratorios de PortSwigger, que están hechos para practicar. PortSwigger publica las soluciones de sus labs; aquí documento mi propio proceso.
