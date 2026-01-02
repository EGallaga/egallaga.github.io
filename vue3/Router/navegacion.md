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

{: .warning-title}
> Ojo
> 
> No confundir `useRoute` con `useRouter`

Aunque en el ejemplo solo se use un parametro, podemos definir todos los que necesitemos. La manera de acceder a ellos es la misma, del objeto `route.paramas` accederemos a cada atributo mediante su nombre como un atributo del objeto.

## Rutas con query params

Las *querys* o parametros de consulta son pares de clave=valor que se añaden al final de la URL despues de un `?`.
Se suelen usar para filtros y ordenaciones, estados de vista (grid, tabs, ..), búsquedas...

### Definir ruta

Al ser la query un añadido de la ruta, no hay que hacer nada especial: cualquier ruta puede recibir *query params*.

```javascript
const routes = [
  {
    path: '/products',
    name: 'products',
    component: ProductsView
  }
];
```

### Acceder a los parametros

Haciendo uso del objeto `route.query` podemos acceder a todos los paramteros que se hayan enviado.

```vue
<template>
  <div>
    <h1>Listado de productos</h1>
    <p>Página actual: {{ currentPage }}</p>
    <p>Categoría: {{ currentCategory ?? 'todas' }}</p>
  </div>
</template>

<script setup>
import { computed } from 'vue';
import { useRoute } from 'vue-router';

const route = useRoute();

// Los valores de query SIEMPRE son strings (o arrays de strings)
const currentPage = computed(() => Number(route.query.page ?? 1));
const currentCategory = computed(() => route.query.category ?? null);
</script>
```

Y para usar las querys con `router-link`, no hay que hacer nada diferente, definir la ruta, y si queremos enviar algún parametro en la query.

```vue
<template>
  <nav>
    <!-- Pasando la query como string -->
    <router-link to="/products?page=1">Página 1</router-link>
    <router-link to="/products?page=2">Página 2</router-link>

    <!-- Usando objeto, combinando nombre de ruta y querys -->
    <router-link :to="{ name: 'products', query: { page: 3, category: 'books' } }">
      Libros página 3
    </router-link>
  </nav>
</template>
```

## Rutas Anidadas

Las rutas anidadas permiten crear jerarquías de componentes:

```javascript
const routes = [
  {
    path: '/settings',
    component: SettingsLayout,
    children: [
      {
        path: 'profile',
        component: UserProfile
      },
      {
        path: 'account',
        component: UserAccount
      },
      {
        path: 'privacy',
        component: PrivacySettings
      },
      // Ruta vacía que coincide con /settings
      { path: '', redirect: 'profile' }
    ]
  }
];
```

En el componente `NavComponent.vue`:

```vue
<template>
  <div class="settings-layout">
    <nav>
      <router-link to="/settings/profile">Perfil</router-link>
      <router-link to="/settings/account">Cuenta</router-link>
      <router-link to="/settings/privacy">Privacidad</router-link>
    </nav>
    <div class="settings-content">
      <router-view />
    </div>
  </div>
</template>
```

## Resumen

| Elemento     | Función                                 |
| ------------ | --------------------------------------- |
| `RouterLink` | Crear enlaces internos                  |
| `RouterView` | Mostrar el componente de la ruta actual |
| `useRouter`  | Navegar programáticamente               |
| `useRoute`   | Obtener información de la ruta actual   |

