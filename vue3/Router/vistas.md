---
title: Vistas
parent: Router
nav_order: 2
---

# Vistas de rutas (Views)

## Crear vistas

Crea una carpeta `views` dentro de `src` y añade un par de componentes que representarán páginas completas:

`HomeView.vue`

```vue
<script setup></script>

<template>
  <h1>Página de inicio</h1>
</template>

<style scoped>
h1 {
  color: green;
}
</style>
```

`AboutView.vue`

```vue
<script setup></script>

<template>
  <h1>Sobre nosotros</h1>
</template>

<style scoped>
h1 {
  color: blue;
}
</style>
```

## Mostrar las vistas

Vue Router utiliza un componente especial llamado `RouterView` para renderizar el componente de la ruta actual.

`App.vue`

```vue
<script setup></script>

<template>
  <nav>
    <RouterLink to="/">Inicio</RouterLink>
    <RouterLink to="/about">Sobre nosotros</RouterLink>
  </nav>

  <RouterView />
</template>

<style scoped>
nav {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
}
</style>
```

En este ejemplo, en el componente principal de Vue, se carga un menu de navegación (se podría realizar en un compenente independiente y así reutilizarlo en todas las vistas), y mediante `RouterView` se carga el componente correspondiente. En este caso, al estar en el path '/' por ser el inicio, cargaría el componente HomeView.