---
title: Eventos
parent: Directivas
nav_order: 3
---

# Eventos en Vue3

## Indice
{: .no_toc}
- TOC
{:toc}

## Conceptos básicos

Los eventos permiten que el usuario interactúe con la aplicación de manera declarativa. Los eventos se capturan directamente en el template usando la directiva `v-on`, o en su versión resumida: el prefijo `@`.

### Ejemplo manejar clicks.

```vue
<script setup>
import { ref } from "vue";

const message = ref("Haz clic en el botón");

function changeMessage() {
  message.value = "¡Has hecho clic!";
}
</script>

<template>
  <div>
    <p>{{ message }}</p>
    <button @click="changeMessage">Haz clic</button>
  </div>
</template>

<style scoped>
button {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 10px 20px;
  cursor: pointer;
}
</style>
```

### Ejemplos básicos de eventos

```vue
<template>
  <div>
    <!-- Usando v-on -->
    <button v-on:click="contador++">Contador: {{ contador }}</button>

    <!-- Usando el atajo @ -->
    <button @click="contador = 0">Reiniciar</button>

    <!-- Llamando a un método -->
    <button @click="saludar">Saludar</button>

    <!-- Con argumentos -->
    <button @click="saludarConNombre('Juan')">Saludar a Juan</button>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const contador = ref(0);
const nombre = ref('Visitante');

function saludar() {
  alert(`¡Hola, ${nombre.value}!`);}

function saludarConNombre(nombre) {
  alert(`¡Hola, ${nombre}!`);
}
</script>
```

{: .note}
> En el argumento del evento se puede poner o un nombre de función como siempre con argumentos o sin ellos, o una accion a realizar directamente (sumar al contador, o resetear una variable)

### Modificador de evento

Vue proporciona modificadores de eventos para tareas comunes:

#### 1. Modificadores de evento

Al ejecutar un evento se puede modificar, para influir en su comportamiento:

```vue
<!-- El evento submit ya no recargará la página -->
<form @submit.prevent="enviarFormulario">
  <button type="submit">Enviar</button>
</form>

<!-- Detiene la propagación del evento -->
<div @click="alerta('div')">
  <button @click.stop="alerta('botón')">Haz clic</button>
</div>

<!-- El evento solo se activará una vez -->
<button @click.once="hacerAlgo">Solo una vez</button>

<!-- El evento solo se activará con el botón izquierdo -->
<button @click.left="izquierdo">Izquierdo</button>
```

#### 2. Modificadores de teclado

Se puede modificar la acción que realiza la tecla pulsado.

```vue
<!-- Solo se activa con Enter -->
<input @keyup.enter="enviar" placeholder="Presiona Enter">

<!-- Con teclas específicas -->
<input 
  @keyup.enter="enviar"
  @keyup.esc="cancelar"
  @keyup.space="espacio"
  placeholder="Prueba Enter, Esc o Espacio">

<!-- Con códigos de tecla -->
<input @keyup.page-down="siguientePagina">

<!-- Combinación de teclas -->
<input @keyup.ctrl.enter="enviar" placeholder="Ctrl+Enter para enviar">
```

#### 3. Modificadores de ratón

De la misma manera, se puede modificar las acciones que realiza el ratón.

```vue
<button 
  @click.right.prevent="menuContextual"
  @click.middle="accionBotonMedio"
>
  Haz clic derecho o con la rueda
</button>
```

