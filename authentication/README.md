# Vulnerabilidades de autenticación: apuntes de PortSwigger Web Security Academy

> 🇬🇧 [English version](en/README.md)

Resumen de estudio del tema **authentication vulnerabilities** de la [Web Security Academy](https://portswigger.net/web-security/authentication).
Úsalo como guía rápida y como checklist mientras haces los labs.

> ⚠️ Practica **solo** en los labs de PortSwigger o en entornos propios. Probar esto contra sitios reales sin permiso es ilegal.

---

## 1. ¿Qué es la autenticación?

Es el proceso de **comprobar la identidad** de un usuario o cliente. Como cualquier web está expuesta a todo internet, una autenticación robusta es básica para la seguridad.

### Los tres factores

| Factor | Qué es | Ejemplos |
|---|---|---|
| **Algo que sabes** (*knowledge factor*) | Un secreto | Contraseña, respuesta a una pregunta de seguridad |
| **Algo que tienes** (*possession factor*) | Un objeto físico | Móvil, token de seguridad |
| **Algo que eres o haces** (*inherence factor*) | Un rasgo propio | Biometría, patrones de comportamiento |

Los mecanismos de autenticación usan distintas tecnologías para verificar uno o varios de estos factores.

### Autenticación vs. autorización

- **Autenticación:** ¿eres quien dices ser? (¿el que entra como `Carlos123` es de verdad quien creó esa cuenta?)
- **Autorización:** ¿tienes permiso para hacer esto? (una vez autenticado, ¿puede `Carlos123` ver datos de otros usuarios o borrar cuentas?)

---

## 2. Por qué son tan críticas

Conceptualmente son fáciles de entender, pero suelen ser **críticas** porque la autenticación es la puerta de entrada a todo lo demás.

**Impacto:**
- Si el atacante se salta el login o adivina la contraseña de otro, tiene **todo lo que tiene esa cuenta**: datos y funciones.
- Con una cuenta privilegiada (p. ej. un administrador) puede **controlar toda la aplicación** e incluso llegar a la infraestructura interna.
- Incluso una cuenta de bajo privilegio puede dar acceso a datos que no debería (información sensible del negocio) o a **páginas internas** que amplían la superficie de ataque. Muchos ataques graves no se pueden hacer desde páginas públicas, pero sí desde dentro.

---

## 3. Cómo surgen

Casi siempre por uno de estos dos motivos:

1. **Mecanismo débil:** no protege bien contra **ataques de fuerza bruta**.
2. **Fallos de lógica o de implementación:** permiten **saltarse la autenticación** por completo. A esto se le llama *broken authentication*.

En otras partes de una web un fallo de lógica puede ser solo un comportamiento raro, pero en la autenticación casi seguro que se convierte en un problema de seguridad.

---

## 4. Dónde buscar vulnerabilidades

Un sistema de autenticación suele tener varios mecanismos distintos. Algunos fallos aparecen en todos; otros son propios de cada funcionalidad. PortSwigger los divide en tres bloques, cada uno con sus labs:

| Bloque | Qué se ataca (ejemplos típicos) |
|---|---|
| **Login con contraseña** | Enumeración de usuarios por diferencias en las respuestas, fuerza bruta, protecciones contra fuerza bruta mal hechas (bloqueos, límites de intentos) |
| **Autenticación multifactor (MFA)** | Saltarse el segundo paso, lógica de verificación defectuosa, fuerza bruta de códigos |
| **Otros mecanismos** | "Recuérdame" (*stay logged in*), recuperación y cambio de contraseña |

> 💡 Varios labs piden **enumerar usuarios** y **hacer fuerza bruta de contraseñas**. PortSwigger da unas listas cortas de usuarios y contraseñas candidatos para usar en los labs.

### Autenticación de terceros

Cuando termines el bloque principal, el siguiente paso son los labs de **OAuth authentication**.

---

## 5. Cómo proteger tu propia autenticación

PortSwigger tiene una página dedicada (*How to secure your authentication mechanisms*). Ideas generales a tener en cuenta:

- Cuidar las credenciales: enviarlas siempre por HTTPS y no filtrarlas en ningún sitio.
- No depender de que el usuario elija bien: aplicar una política de contraseñas eficaz.
- Evitar la **enumeración de usuarios**: mismos mensajes, códigos de estado y tiempos de respuesta tanto si el usuario existe como si no.
- Protección **robusta** contra fuerza bruta (límite de intentos por IP difícil de saltar, CAPTCHA tras varios fallos).
- Revisar a fondo la **lógica de verificación** de cada paso.
- No olvidar las funciones "secundarias" (recuperar o cambiar contraseña), que son igual de atacables.
- Implementar bien la **MFA**.

---

## 6. ¿Y ahora qué hago? (ruta recomendada)

1. ☐ Lee este README / la página una vez entera.
2. ☐ Ten a mano las listas de **usuarios y contraseñas candidatos** de PortSwigger.
3. ☐ Sección **Password-based login** y sus labs (enumeración de usuarios y fuerza bruta, con Burp Intruder).
4. ☐ Sección **Multi-factor authentication** y sus labs.
5. ☐ Sección **Other authentication mechanisms** y sus labs (cookie "recuérdame", reseteo y cambio de contraseña).
6. ☐ Lee **How to secure your authentication mechanisms**.
7. ☐ Siguiente tema: **OAuth authentication**.

### Mi progreso

El progreso de los labs está en un solo sitio: la tabla de [Progreso del índice de PortSwigger](../README.md#progreso). Mis write-ups van en la carpeta [labs/](labs/README.md).

---

## Enlaces
- Tema: https://portswigger.net/web-security/authentication
- Todos los labs de autenticación: https://portswigger.net/web-security/all-labs#authentication
- Usuarios candidatos: https://portswigger.net/web-security/authentication/auth-lab-usernames
- Contraseñas candidatas: https://portswigger.net/web-security/authentication/auth-lab-passwords
- Cómo asegurar la autenticación: https://portswigger.net/web-security/authentication/securing
