---
title: Estructura
parent: Componentes
nav_order: 1
---

# Estructura de un componente en VUE3

## Archivo básico

En Vue 3, cada componente se define en un archivo .vue dentro de la carpeta `/components` con la siguiente estructura básica:

```vue
<script setup>
import { ref } from "vue";

const message = ref("Bienvenido al componente");
</script>

<template>
  <div>
    <h1>{{ message }}</h1>
  </div>
</template>

<style scoped>
h1 {
  color: blue;
}
</style>
```
### Explicacion
- `template`: Contiene el HTML del componente.
- `script setup`: Define la lógica del componente utilizando Composition API.
- `style scoped`: Añade estilos locales, aplicables solo al componente.

{: .note-title}
>Nota: 
>
>Si no añadimos el atributo `scoped` en la etiquta `style` los estilos serán aplicables a todos los componentes del proyecto.



