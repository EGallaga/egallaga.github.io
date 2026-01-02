---
title: Uso de stores
parent: Pinia
nav_order: 2
---

# Uso de Store en un componente

## Uso básico del store

Para acceder al store desde un componente, usamos el composable (objeto) que define el store:

```vue
<script setup>
import { useCounterStore } from "../stores/counter";

const counterStore = useCounterStore();
</script>

<template>
  <div>
    <p>Contador: {{ counterStore.count }}</p>
    <button @click="counterStore.increment">Incrementar</button>
  </div>
</template>

<style scoped>
button {
  padding: 8px 16px;
}
</style>
```

Viendo este ejemplo, se puede observar que podemnos importar varios stores diferentes y gestionar los estados de los diferentes stores por separado. Por ejemplo:

* `userStore`: Maneja datos del usuario.
* `cartStore`: Maneja datos del carrito de compras.
* `productStore`: Maneja datos del catálogo de procductos.

Esto nos permite mantener el código modular y escalable.

## Desestructuración reactiva

Con los stores podemos manjear diferentes estados, entonces si queremos desestructurarlo y mantener la reactividad, hay que usar `storeToRefs`:

```javascript
<script setup>
import { storeToRefs } from 'pinia'
import { useCounterStore } from '@/stores/counter'

const store = useCounterStore()
// Esto mantendrá la reactividad
const { count, name } = storeToRefs(store)
// Las acciones pueden ser desestructuradas directamente
const { increment } = store
</script>
```

## Subscripción a cambios

En Vue3, y con Pinia, puedes *vigilar* un store y comprobar si hay cambios en alguno de sus estados y de esa manera ejecutar alguna función.

```
store.$subscribe((mutation, state) => {
  // Se ejecuta después de cada cambio
  console.log('Cambio detectado:', mutation, state)
})
```

## Resumen

| Concepto | Descripción                                        |
| -------- | -------------------------------------------------- |
| Pinia    | Librería oficial de estado global para Vue 3       |
| Store    | Objeto centralizado con estado, acciones y getters |
| Uso      | Importar el store en cualquier componente          |

