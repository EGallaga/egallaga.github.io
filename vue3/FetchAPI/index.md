---
title: Peticiones HTTP
nav_order: 7
---

# Peticiones HTTP

En muchas aplicaciones web es necesario obtener datos desde un servidor o API externa. En Vue.js, la forma más recomendada y moderna de hacerlo es utilizando `fetch` combinado con la sintaxis de async/await. Esto permite escribir código asíncrono más claro y fácil de leer.

Las peticiones HTTP son importantes en nuestras aplicaciones porque nos permiten:
- Obtener datos de un servidor: GET
- Enviar datos para ser procesados: POST
- Actualizar datos existentes: PUT / PATCH
- Eliminar recursos: DELETE
- Mantener la interfaz de usuario sincronizada con los datos del servidor

## Conceptos básicos

`fetch()` es una función nativa de JavaScript que permite realizar peticiones HTTP.

Ejemplo básico:

```
const response = await fetch("https://jsonplaceholder.typicode.com/posts");
const data = await response.json();
```

`fetch` devuelve una promesa, por lo que podemos usar `await` para esperar la respuesta y después convertirla en JSON con `.json()`.