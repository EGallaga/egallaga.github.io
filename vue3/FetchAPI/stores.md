---
title: Fetch en un Store
parent: Peticiones HTTP
nav_order: 2
---

# Fetch dentro de una acción de un store

Muchas veces, nos interesa tanto los datos que se cargan como las llamadas tenerlas compartidas entre diferentes componentes de nuestra aplicación: Lista de productos, usuarios, carrito de la compra...

Por ello, si la aplicación necesita compartir los datos entre múltiples componentes, es mejor hacer el fetch dentro de un store de Pinia.

## Ejemplo de un store

```javascript
import { defineStore } from "pinia";

export const usePostStore = defineStore("post", {
  state: () => ({
    posts: [],
    isLoading: false,
    error: null,
  }),
  actions: {
    async fetchPosts() {
      this.isLoading = true;
      this.error = null;
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/posts",
        );
        if (!response.ok) {
          throw new Error("Error al cargar los posts");
        }
        this.posts = await response.json();
      } catch (err) {
        this.error = err.message;
      } finally {
        this.isLoading = false;
      }
    },
  },
});
```

De esta manera, podemos mantener la misma información y las mismas llamadas entre componentes. Además si en los componentes recuperamos los estados mediante `storeToRefs()` si algun compenente realiza un cambio, este se verá reflejado en todos los componentes.

## Resumen

| Tarea                                           | Mejor lugar                   |
| ----------------------------------------------- | ----------------------------- |
| Cargar datos al montar el componente            | `onMounted()`                 |
| Mostrar carga y errores                         | Variables reactivas (`ref()`) |
| Reutilizar la lógica de fetch entre componentes | Acciones de un store (Pinia)  |