# SQL injection vulnerability allowing login bypass

> 🇬🇧 [English version](en/README.md)


Lab de **PortSwigger Web Security Academy**.

<img width="885" height="105" alt="image" src="https://github.com/user-attachments/assets/0c76eab7-6e1e-43f4-af1f-dfdbe6507c4d" />


## Objetivo

Iniciar sesión como usuario `administrator` sin conocer su contraseña, aprovechando una inyección SQL en el formulario de login.

## La vulnerabilidad

El formulario de login construye la consulta SQL concatenando directamente el nombre de usuario y la contraseña, sin usar consultas parametrizadas. La consulta tiene una forma parecida a esta:

```sql
SELECT * FROM users WHERE username = '<usuario>' AND password = '<contraseña>'
```

Como la entrada no se sanea, se puede modificar la lógica de la consulta inyectando SQL en el campo de usuario.

## Solución

1. Abrir la página de **login** del lab.
2. En el campo **Username** introducir:

   ```
   administrator'--
   ```

3. En **Password** poner cualquier valor (puede quedar vacío).
4. Enviar el formulario.

## Por qué funciona

- La comilla simple `'` cierra la cadena del nombre de usuario.
- El `--` inicia un **comentario SQL**, por lo que todo lo que viene después (incluida la comprobación `AND password = '...'`) queda anulado.

La consulta resultante queda efectivamente así:

```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = '...'
```

Es decir, el servidor solo evalúa `username = 'administrator'` e ignora la contraseña, permitiendo el acceso como administrador.

## Resultado

Se accede al panel como `administrator` y el lab queda marcado como **Solved**.

## Mitigación

- Usar **consultas parametrizadas / prepared statements** en lugar de concatenar cadenas.
- Validar y sanear la entrada del usuario.
- Aplicar el principio de mínimo privilegio en la cuenta de base de datos.
