---
title: Router
nav_order: 5
---

# Router

## Introducción

Vue Router es la biblioteca oficial de enrutamiento para Vue.js. Permite crear aplicaciones de una sola página (SPA) con múltiples vistas y navegación entre ellas sin recargar la página.

Con Vue Router, podemos:

* Definir rutas y asociarlas a componentes (views).
* Crear enlaces navegables con RouterLink.
* Controlar el historial de navegación.
* Aplicar rutas anidadas y dinámicas.

## Conceptos claves

* **Rutas**: Mapean URLs a componentes
* **Vistas**: Componentes que se muestran según la ruta
* **Navegación**: Movimiento entre diferentes rutas
* **Parámetros**: Datos pasados a través de la URL
* **Anidación**: Jerarquía de rutas

## Instalación de Vue Router

Si no has creado el proyecto con la opción de router habilitada, puedes añadir Vue Router manualmente:

```
npm install vue-router@4
```

## Componentes básicos

Vue Router proporciona dos componentes principales:

1. `<router-link>`: Para la navegación entre rutas
2. `<router-view>`: Muestra el componente correspondiente a la ruta actual.
Generalmente este lo pondemos en nuestra primera página, y Router se encargará de ir sustituyendo el componente por el correspondiente a la ruta de router-link.