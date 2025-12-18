---
title: Directivas
nav_order: 4
---

# Directivas y variables
En Vue 3, las variables reactivas se crean utilizando `ref()` o `reactive()` dentro de `<script setup>`. Estas variables permiten que la interfaz se actualice automáticamente cuando cambian sus valores. Para utilizar `ref()` hay que importarlo desde el `<script setup>`.

Cuando usamos variables reactivas como `ref()` debemos tener en cuenta que no podemos acceder a su valor directamente como en una variable normal en la parte del `<script setup>` sino que debemos acceder usando la propiedad `.value`.

En la parte del `<template>` sí podemos acceder a su valor directamente sin usar `.value`.

## Interpolar texto
La forma más básica de enlazar datos es usando la sintaxis de interpolación de texto (llamada "Mustache" por las llaves `{{"{{"}} }}`):
{% raw %}
```vue
<template>
  <p>Mensaje: {{ mensaje }}</p>
  <p>Resultado: {{ numero * 2 }}</p>
  <p>¿Es mayor de edad? {{ edad >= 18 ? 'Sí' : 'No' }}</p>
</template>

<script setup>
const mensaje = 'Hola Vue!';
const numero = 5;
const edad = 20;
</script>
```
{% endraw %}

## Ejemplo de uso de `ref()`

{% raw %}
```vue
<script setup>
import { ref } from "vue";

const counter = ref(0);

setInterval(() => {
  counter.value++;
}, 1000);
</script>

<template>
  <p>Contador: {{ counter }}</p>
</template>

<style scoped>
p {
  font-size: 18px;
}
</style>
```
{% endraw %}