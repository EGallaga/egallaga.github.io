---
title: Stores
parent: Pinia
nav_order: 1
---

# Creación de un Store

## Introducción

Un **store** es un contenedor centralizado para el estado global. Se define como una función que devuelve un objeto con el estado, acciones y getters.

Los stores son archivos Javascript que, normalmente, se almacenan en la carpeta `stores`.

## Creacion de un store

Ejemplo básico `stores/counter.js`:

```javascript
import { defineStore } from "pinia";

export const useCounterStore = defineStore("counter", {
  state: () => ({
    count: 0,
  }),
  actions: {
    increment() {
      this.count++;
    },
  },
  getters: {
    doubleCount: (state) => state.count * 2,
  },
});
```

Como alternativa, podemos prescindir de usar `state`, `actions` y `getters`, y crear las variables y las funciones diréctamente dentro de la store, como si de un script normal se tratase:

```javascript
import { defineStore } from 'pinia'

// Usando la sintaxis de Composition API (recomendado para Vue 3)
export const useCounterStore = defineStore('counter', () => {
  // Estado reactivo
  const count = ref(0)
  const name = ref('Contador')

  // Getters (computadas)
  const doubleCount = computed(() => count.value * 2)
  const greeting = computed(() => `Hola, ${name.value}. El contador es ${count.value}`)

  // Acciones (métodos)
  function increment() {
    count.value++
  }


  return {
    // Estado
    count,
    name,

    // Getters
    doubleCount,
    greeting,

    // Acciones
    increment,
  }
})
```

{: .info}
> Fijaros que lo que se definia en `state` son los atributos o estados del objeto, lo que se definia en `getters` son las varibales computadas del script y lo que se definia en `actions` son las funciones.

