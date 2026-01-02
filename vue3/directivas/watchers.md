---
title: Observadores
parent: Directivas
nav_order: 5
---

# Watchers

## Indice
{: .no_toc}
- TOC
{:toc}

## Introducción

Los observadores o `watchers` permiten ejecutar una función personalizada cada vez que cambia una varibale reactiva concreta.

## Watch (Observadores)

Es el ejemplo básico de un observador: se observa una variable reactiva y cuando cambia se ejecuta una función. A esta función puede recibir dos argumentos: el valor nuevo de la varibale y el valor antiguo de la variable.

### Ejemplo

```vue
<script setup>
import { ref, watch } from "vue";

const age = ref(18);

watch(age, (newAge, oldAge) => {
  console.log(`La edad ha cambiado de ${oldAge} a ${newAge}`);
});
</script>

<template>
  <p>Edad: {{ age }}</p>
  <button @click="age++">Cumplir años</button>
</template>

<style scoped>
button {
  margin-top: 8px;
}
</style>
```

En este ejemplo, hay un boton para incrementar la varibale `age`. Además, cada vez que se incremente la variable, se activará el watcher y se escribirá en el log el cambio de la variable.

## WatchEffect (Efectos reactivos)

Es muy similar al anterior, `watchEffect` es una función que se ejecuta inmediatamente y reacciona automáticamente a cualquier dato reactivo que use dentro de ella, sin necesidad de declararlos explícitamente. No se define ni la variable ni la función, simplemente se implementa la funcion a ejecutar y si alguna de las variables que contiene cambia, se ejecuta automáticamente su efecto.

### Ejemplo

```vue
<script setup>
import { ref, watchEffect } from "vue";

const message = ref("Hola");

watchEffect(() => {
  console.log(`El mensaje actual es: ${message.value}`);
});
</script>

<template>
  <input v-model="message" placeholder="Escribe algo" />
</template>

<style scoped>
input {
  padding: 6px;
}
</style>
```

### Diferencias entre computed y watchers

| Herramienta | Uso principal                                   | Reacciona a                |
| ----------- | ----------------------------------------------- | -------------------------- |
| computed    | Calcular un valor derivado                      | Dependencias específicas   |
| watch       | Ejecutar lógica cuando cambie un valor concreto | Variables observadas       |
| watchEffect | Ejecutar lógica al usar cualquier dato reactivo | Todas las reactivas usadas |

### Resumen práctico

| Caso                                                     | Recomendación |
| -------------------------------------------------------- | ------------- |
| Mostrar un valor calculado en el template                | computed      |
| Ejecutar un proceso tras un cambio concreto              | watch         |
| Sincronizar automáticamente con cualquier reactivo usado | watchEffect   |
