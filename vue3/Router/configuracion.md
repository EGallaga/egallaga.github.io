---
title: Configuración
parent: Router
nav_order: 1
---

# Configuración de rutas

## Indice
{: .no_toc}

- TOC
{:toc}

## Archivo de rutas

Dentro de la carpeta `src`, crea un archivo llamado `router.js` o `router/index.js`.

```javascript
import { createRouter, createWebHistory } from "vue-router";
import HomeView from "../views/HomeView.vue";
import AboutView from "../views/AboutView.vue";

const routes = [
  { path: "/", component: HomeView },
  { path: "/about", component: AboutView },
];

const router = createRouter({
  history: createWebHistory(),
  routes,
});

export default router;
```

En este ejemplo se crean dos rutas, y se crean con el objeto createRouter. Por ultimo es necesario exportar este objeto para que se pueda utilizar en el resto de la aplicación.

## Integrar el router en la aplicacion

En `main.js`, importa el router y añádelo a la app.

```javascript
import { createApp } from "vue";
import App from "./App.vue";
import router from "./router";

const app = createApp(App);
app.use(router);
app.mount("#app");
```

Y ya estaría, no es necesario configurar mas. Ahora toca utilizar estar rutas en nuestros componentes.
