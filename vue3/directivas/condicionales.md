---
title: Condicionales
parent: Directivas
nav_order: 2
---

# Condicionales: v-show, v-if, v-for

## Indice
{: .no_toc}
- TOC
{:toc}

## Introducción
En Vue.js se puede controlar los elementos que se muestran y como o cuando se muestran utilizando estructuras de control condicional y directivas para listas dinámicas. Son esenciales para crear interfaces dinámicas y adaptables.

## Directiva v-show

Una directiva que segun la condición se muestra el elemento o no lo muestra. El elemento siempre se renderiza, pero mediante esta directiva se utiliza CSS para mostrarlo u oultarlo.

```vue
<div v-show="mostrar">Usando v-show</div>
```

{: .info}
> Con un v-show siempre se crea el elemento en el DOM, pero dependiendo de la condición se le aplicara CSS para mostrarlo u ocultarlo (displya:block / display:none)

## Directiva v-if, v-else, v-else-if

Vue proporciona la directiva `v-if`para mostrar u ocultar elementos de forma condicional. 

```vue
<div v-if="puntuacion >= 90">
  ¡Excelente!
</div>
<div v-else-if="puntuacion >= 70">
  Bien hecho
</div>
<div v-else>
  Sigue practicando
</div>
```

{: .info}
> En este caso, el elemento se renderiza condicionalmente (Se añade o se elimina del DOM).

## Directiva v-for

La directiva `v-for` permite recorrer arrays u objetos y mostrar cada elemento en el DOM.

### Iterar sobre un array

```vue
<ul>
  <li v-for="(tarea, index) in tareas" :key="tarea.id">
    {{ index + 1 }}. {{ tarea.texto }}
  </li>
</ul>
```

### Iterar sobre un objeto

```vue
<ul>
  <li v-for="(valor, clave) in usuario" :key="clave">
    {{ clave }}: {{ valor }}
  </li>
</ul>
```

### Iterar sobre objeto con índice

```vue
<template>
  <div>
    <h3>Información del usuario con índice:</h3>
    <ul>
      <li v-for="(valor, clave, index) in usuario" :key="clave">
        #{{ index + 1 }} - {{ clave }}: {{ valor }}
        <span v-if="index === Object.keys(usuario).length - 1"> (Último elemento)</span>
      </li>
    </ul>
  </div>
</template>

<script setup>
const usuario = {
  nombre: 'Ana',
  edad: 28,
  email: 'ana@ejemplo.com',
  rol: 'desarrolladora',
  activo: true
};
</script>
```

En este ejemplo: `valor`: contiene el valor de cada propiedad; `clave`: contiene el nombre de la propiedad; `index`: contiene el índice de la iteración actual

{: .note-title}
> Nota
>
>Cuando usamos `v-for`es importante dar un valor adecuado a la propiedad `key`, ya que esta propiedad es la que lleva el control de cada elemento de la lista. El valor de key debe de ser único para cada elemento (identificador, nombre de atributo, indice, ...)

### Ejemplo objeto completo

Las listas pueden contener objetos con múltiples propiedades, y podemos mostrar esas propiedades fácilmente.

```vue
<script setup>
const products = [
  { id: 1, name: "Teclado", price: 30 },
  { id: 2, name: "Ratón", price: 20 },
];
</script>

<template>
  <table>
    <thead>
      <tr>
        <th>Producto</th>
        <th>Precio</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="product in products" :key="product.id">
        <td>{{ product.name }}</td>
        <td>{{ product.price }} €</td>
      </tr>
    </tbody>
  </table>
</template>

<style scoped>
table {
  width: 100%;
  border-collapse: collapse;
}
th,
td {
  border: 1px solid #ddd;
  padding: 8px;
}
</style>
```

## Resumen

| Directiva   | Uso                                                                    |
| ----------- | ---------------------------------------------------------------------- |
| `v-show`    | Muestra u oculta elementos según una condición (lo renderiza y oculta por CSS)                        |
| `v-if`      | Muestra u oculta elementos según una condición (lo renderiza o no según su condición)                        |
| `v-else-if` | Encadena condiciones alternativas                                      |
| `v-else`    | Define el bloque final cuando no se cumplen las condiciones anteriores |
| `v-for`     | Recorre arrays u objetos mostrando sus elementos                       |
