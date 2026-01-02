---
title: Pinia
nav_order: 6
---

# Pinia y gestión de estados

En aplicaciones complejas es habitual que múltiples componentes necesiten acceder o modificar el mismo estado. Pinia es la solución oficial de Vue para la gestión de estado. Pinia es sencilla, flexible y compatible con Composition API, lo que la hace perfecta para proyectos modernos de Vue 3.

## Ventajas de Pinia

- **Tipado mejorado**: Soporte de TypeScript de primera clase
- **API más simple**: Menos código repetitivo
- **Módulos por defecto**: No necesita módulos anidados
- **DevTools**: Integración con Vue DevTools
- **Composable API**: Diseñado para trabajar con la Composition API
- **Ligero**: Muy pequeño en tamaño
- **Reactividad completa**: Los stores son completamente reactivos

## Instalacion

Si Pinia no se instaló al crear el proyecto, puedes añadirla fácilmente:

```
npm install pinio
```

Luego, en `main.js`, debes registrar Pinia en la aplicación:

```
import { createApp } from "vue";
import { createPinia } from "pinia";
import App from "./App.vue";

const app = createApp(App);
app.use(createPinia());
app.mount("#app");
```

