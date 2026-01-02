---
title: Uso Fetch
parent: Peticiones HTTP
nav_order: 1
---

# Uso del Fetch

## Introducción

La API Fetch es la forma nativa de realizar peticiones HTTP en JavaScript moderno. Es compatible con todos los navegadores actuales y no requiere dependencias adicionales.

En un componente Vue, las peticiones suelen hacerse al **montarse** el componente, es decir, cuando el componente ya está en el DOM. En Vue 3 con Composition API, lo más común es hacer el fetch dentro de `onMounted()`.

{: .note}
> `onMounted()` es uno de los hooks (métodos) del ciclo de vida de los componentes. Es similar a los eventos de JS en los que esperabamos a que se cargara el DOM. En este caso, esta función se ejecutará al montarse el componente y cargar sus elementos.

## Petición GET

```vue
<script setup>
import { ref, onMounted } from "vue";

const posts = ref([]);

async function fetchPosts() {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts");
  posts.value = await response.json();
}

onMounted(() => {
  fetchPosts();
});
</script>

<template>
  <ul>
    <li v-for="post in posts" :key="post.id">{{ post.title }}</li>
  </ul>
</template>
```

## Manejar estado de carga y errores

Es importante mostrar un indicador de carga o un mensaje de error si la petición falla. Haciendo uso de las propiedades de Vue, podemos mostrar información dependiendo de la situacion de los datos: *cargando*, *lista de datos*, *no hay datos* o *error de carga*.

### Ejemplo de gestión de estados

```vue
<script setup>
import { ref, onMounted } from "vue";

const posts = ref([]);
const isLoading = ref(true);
const error = ref(null);

async function fetchPosts() {
  isLoading.value = true;
  error.value = null;

  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/posts");
    if (!response.ok) {
      throw new Error("Error al obtener los posts");
    }
    posts.value = await response.json();
  } catch (err) {
    error.value = err.message;
  } finally {
    isLoading.value = false;
  }
}

onMounted(fetchPosts);
</script>

<template>
  <div>
    <p v-if="isLoading">Cargando posts...</p>
    <p v-else-if="error">Error: {{ error }}</p>
    <ul v-else>
      <li v-for="post in posts" :key="post.id">{{ post.title }}</li>
    </ul>
  </div>
</template>
```

## Envio de datos(POST, PUT, DELETE)

Ejemplo de como se puede mandar información de una petición HTTP:

```javascript
async function postData(url, data) {
  try {
    const response = await fetch(url, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(data)
    })

    if (!response.ok) {
      throw new Error(`Error: ${response.status}`)
    }

    return await response.json()
  } catch (error) {
    console.error('Error al enviar datos:', error)
    throw error
  }
}
```

A pesar de estar en Vue, la información se envia de la misma manera que en Javascript

