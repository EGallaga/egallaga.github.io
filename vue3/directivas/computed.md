---
title: Propiedades computadas
parent: Directivas
nav_order: 4
---

# Propiedades computadas

## Indice
{: .no_toc}
- TOC
{:toc}

## Introducción

Una propiedad computada es un valor calculado automáticamente a partir de otras variables reactivas. Vue se encarga de actualizar el valor computado cuando cambian sus dependencias.

{ .note}
> Si guardamos en una variable el resultado de una operación de otra varibale reactiva, aunque se use el `ref` o el `reactive` solo se ejecuta al cargar el scrip. Por ello, si se quiere que se calculo se haga cada vez que la varible cambie, tiene que declararse como `computed`.

### Ejemplo

```vue
<script setup>
import { ref, computed } from "vue";

const firstName = ref("María");
const lastName = ref("Pérez");

const fullName = computed(() => `${firstName.value} ${lastName.value}`);
</script>

<template>
  <p>Nombre completo: {{ fullName }}</p>
</template>

<style scoped>
p {
  font-weight: bold;
}
</style>
```

Las varibales `firstName` y `lastName` son varibales reactivas, y cuando alguna cambie de valor, se volverá a calcular el contenido de la variable `fullName`. Esta última, al crearla como computed, no hay que usar el `ref` para que se actualiza.

## Características

Las propiedades computadas almacenan en caché sus resultados y solo se vuelven a calcular cuando alguna de sus dependencias reactivas cambia.

### Ejemplo

```vue
const ahora = computed(() => {
  // Esta propiedad se recalculará solo cuando se acceda a ella
  // y alguna de sus dependencias haya cambiado
  return new Date().toLocaleTimeString();
});
```

Si no se accede a la variable ahora, no se va a actulizar. Solo se actualiza cuando se use la varible y su contenido haya cambiado.

## Buenas prácticas

1. *Evitar efectos secundarios:* Las propiedades computadas no deben tener efectos secundarios. No hagas peticiones asíncronas ni modifiques el DOM dentro de ellas.

2. *No modificar datos:* No modifiques el estado dentro de una propiedad computada. Usa métodos o watchers para eso.

3. *Mantén la simplicidad:* Si una propiedad computada se vuelve demasiado compleja, considera dividirla en propiedades computadas más pequeñas.

## Recursos

- [Documentación oficial de Propiedades Computadas][DocVue]
- [Guía de Reactividad en Profundidad][GuiaVue]

[DocVue]: https://vuejs.org/guide/essentials/computed.html
[GuiaVue]: https://vuejs.org/guide/extras/reactivity-in-depth.html

