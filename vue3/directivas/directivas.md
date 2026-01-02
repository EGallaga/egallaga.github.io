---
title: Interpolacion y directivas
parent: Directivas
nav_order: 1
---

# Interpolación de texto y sus directivas

## Indice
{: .no_toc}
- TOC
{:toc}

Además de mostrar un dato directamente mediante `{{"{{"}} }}`, exiten varias etiquetas con diferentes matices que veremos a continuación.

## Directiva v-text

Es la alternativa directa a usar `{{"{{"}} }}`. Podemos usar directamente una varibale o incluir variable y texto plano:
```vue
<template>
  <p v-text="'Hola ' + nombre"></p>
</template>

<script setup>
const nombre = 'Usuario';
</script>
```

## Directiva v-html

Para insertar HTML sin tener que escapar:
```vue
<template>
  <div v-html="htmlEnBruto"></div>
</template>

<script setup>
import { ref } from 'vue';

const htmlEnBruto = ref('<span style="color: red">Texto en rojo</span>');
</script>
```

{: .caution-title}
> Atención
> 
> Es peligroso usar esta directiva y dejar al usuario que introduzca el código que quiera. Se podría dar el caso de introducri codigo malicioso en formato HTML

## Directiva v-bind

El binding permite enlazar atributos HTML o propiedades de componentes al valor de variables reactivas. Se usa la directiva `v-bind` o directamente `:` como atajo.

```vue
<template>
  <div :class="{ activo: esActivo }">
    Contenido dinámico
  </div>
  <img :src="urlImagen" :alt="textoAlternativo">
</template>

<script setup>
const esActivo = true;
const urlImagen = '/ruta/a/imagen.jpg';
const textoAlternativo = 'Descripción de la imagen';
</script>
```

{: .note-title}
>Nota: 
> 
> Con la directiva `v-bind`, podemos pasar el valor de una variable a un atributo de una etiqueta HTML.
> 
> De la misma forma, nos permite enlazar clases y estilos a un elemento: bien pasando el nombre de la clase por variable, o bien activando o desactivando una clase por variable.

## Directiva v-model
`v-model` es una directiva que crea un binding bidireccional entre una variable y un input, es decir, el valor del input se actualiza automáticamente cuando la variable cambia, y viceversa.

### Ejemplo de input conectado a una varibale
```vue
<script setup>
import { ref } from "vue";

const name = ref("");
</script>

<template>
  <div>
    <label>Nombre:</label>
    <input v-model="name" />
    <p>Hola, {{ name }}</p>
  </div>
</template>

<style scoped>
label {
  display: block;
  margin-bottom: 4px;
}
input {
  padding: 8px;
}
</style>
```

## Resumen
{% raw %}
| Concepto      | Sintaxis            | Ejemplo |
|:--------------|:--------------------|:--------|
| mostrar texto | `v-text` // `{{ }}` | `<p v-text="nombre">` |
| mostrar HTML  | `v-html`   | `<div v-html="htmlEnBruto"></div>`   |
| Binding de atributo   | `v-bind:` // `:atributo`  | `<img :src='imageUrl'>`   |
| Binding bidireccional | `v-model` | `<input v-model='name'>`  |
{% endraw %}



