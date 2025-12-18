---
title: Creacion componente
parent: Componentes
nav_order: 2
---

# Creacion de un componente

Para crear un componente llamado `MyComponent.vue`, basta con crear el archivo dentro de `src/components`:

Los nombres de los componentes deben empezar en mayúsculas y usar PascalCase (Todas las palabras del nombre empiezan en mayúsculas).

{: .info-title}
> Ruta  
>
>src/components/MyComponent.vue

## Contenido del componente
```vue
<script setup>
import { ref } from "vue";

const message = ref("Este es mi componente");
</script>

<template>
  <div>
    <p>{{ message }}</p>
  </div>
</template>

<style scoped>
p {
  font-size: 18px;
}
</style>
```

{: .note-title}
>Nota
> 
>En este ejemplo se usa `ref()` para crear una variable reactiva, esto lo veremos más adelante.


## Uso de un componente dentro de otro
Una vez creado, podemos importar y usar el componente dentro de `App.vue` u otros componentes.

Ejemplo en `App.vue`:

```vue
<script setup>
import MyComponent from "./components/MyComponent.vue";
</script>

<template>
  <div>
    <MyComponent />
  </div>
</template>
```
