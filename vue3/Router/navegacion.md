---
title: Navegación
parent: Router
nav_order: 3
---

# Navegación programática


## Introducción

Además de usar `<router-link>`, puedes navegar mediante código utilizando el objeto `router` de Vue Router. Esto es especialmente útil cuando necesitas navegar después de ciertas acciones del usuario o condiciones lógicas.

## Navegación básica

Podemos usar las funciones `push`, `go`, `replace`, ... del objeto `router` para navegar entre las páginas por código.

```vue
<script setup>
import { useRouter } from "vue-router";

const router = useRouter();

function goToHome() {
  router.push("/");
}

function goBack() {
    router.go(-1);
}

function replaceroute() {
    router.replace('/about');
}

</script>

<template>
  <button @click="goToHome">Ir a Inicio</button>
</template>
```

## Parámetros en las rutas

Vue Router permite definir rutas dinámicas para aceptar parámetros variables:

```javascript
{ path: '/user/:id', component: UserProfile }
```

Para acceder al parámetro `id`:

```vue
<script setup>
import { useRoute } from "vue-router";

const route = useRoute();
const userId = route.params.id;
</script>

<template>
  <p>ID del usuario: {{ userId }}</p>
</template>
```
{: .warning}
> Nota: No confundir `useRoute` con `useRouter`

## Resumen

| Elemento     | Función                                 |
| ------------ | --------------------------------------- |
| `RouterLink` | Crear enlaces internos                  |
| `RouterView` | Mostrar el componente de la ruta actual |
| `useRouter`  | Navegar programáticamente               |
| `useRoute`   | Obtener información de la ruta actual   |

