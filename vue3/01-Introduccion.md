---
title: Introduccion
parent: README.md
layout: page
nav_order:1
---

# Introduccion a Vue3
[volver](./README.md)

## 1. ¿Que es Vue.js?
Vue es un framework progrsivo para construir interfaces de usuario. Vue está diseñado desde cero para ser adoptable de forma incremental. Destaca por:
- Simplicidad y curva de aprendizaje suave.
- Enfoque basado en componentes reutilizables.
- Reactividad declarativa que actualiza la interfaz automaticamente.
- Flexibilidad para integrarse en proyectos nuevos o existentes.
- Ligereza en tamaño y rapidez en ejecución.

Caracterisitcas de Vue3:
- **Composition API**: Una forma más lóigca de organizar el código.
- **Mejor reactividad** basada en Proxy
- **Soporte para TypeScript**
- **Suspense**: Soporte para componentes asincronos

## 2. Instalacion de Node.js
Vue requiere Node.js para gestionar dependencias y ejecutar scripts. Descarga Node.js desde [nodejs.org](https://nodejs.org/).

Para verificar la instalación:

```sh
node -v
npm -v
```

## 3. Crear un nuevo proyecto Vue con Vite
**Vite** es un gestor de proyectos. Vue recomienda utilizar **Vite** como herramienta de desarrollo por su rapidez y configuración sencilla.

Para crear un nuevo proyecto Vue con Vite, ejecuta:

```sh
npm create vue@latest
```

### Proceso de Creación

1. El asistente te preguntará el nombre del proyecto. Por ejemplo:

```
Project name: my-vue-project
```

2. Selecciona las funcionalidades opcionales (pinia, router, testing, etc.) o deja las opciones por defecto para comenzar.

3. Accede al directorio del proyecto:

- Mediante terminal:

```sh
cd my-vue-project
```

- O moviéndote diréctamente a la carpeta: file -> open folder -> my-vue-project

4. Instala las dependencias:

```sh
npm install
```
## 4. Estructura de carpetas de un proyecto Vue con Vite

Un proyecto Vue creado con Vite tendrá esta estructura:

```
my-vue-project/
│── node_modules/        # Dependencias
│── public/              # Recursos estáticos
│── src/                 # Código fuente
│   ├── assets/          # Imágenes y otros assets
│   ├── components/      # Componentes reutilizables
│   ├── App.vue          # Componente principal
│   └── main.js          # Punto de entrada
│── .gitignore           # Ignora ficheros en el repositorio
│── index.html           # HTML del proyecto
│── package.json         # Configuración del proyecto
│── README.md            # Documentación inicial
│── vite.config.js       # Configuración de Vite
```

---

## 5. Levantar el servidor de desarrollo

Para iniciar el servidor de desarrollo, ejecuta:

```sh
npm run dev
```

La aplicación estará disponible en:

```
http://localhost:5173/
```

---

## 6. Composición básica de un componente en Vue

Vue utiliza un formato llamado **Single File Component (SFC)**, que combina lógica (JavaScript), template (HTML) y estilos (CSS) en un solo archivo `.vue`.

Ejemplo:

```vue
<script setup>
let message = "Hola desde Vue!";
</script>

<template>
  <p>{{ message }}</p>
</template>

<style scoped>
p {
  color: green;
}
</style>
```
