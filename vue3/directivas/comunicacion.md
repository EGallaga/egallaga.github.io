---
title: Comunicacion entre componentes 
parent: Directivas
nav_order: 7
---

# Comunicación entre componentes

## Indice
{: .no_toc}
- TOC
{:toc}

# Introducción

En aplicaciones Vue, la comunicación entre componentes es clave para que la información fluya correctamente. En Vue 3, esto se gestiona principalmente con:

- **Props:** Para pasar datos de un componente padre a un componente hijo.
- **Emits (Component Events):** Para que un hijo notifique eventos al padre.
- **Slots:** Para que un componente padre inserte contenido personalizado dentro de un componente hijo.

## Props: Pasar datos de padre a hijo

`defineProps()` permite a un componente hijo recibir datos desde su componente padre. La información se pasará del componente padre al componente mediante un atributo.

### Ejemplo

#### ChildComponent.vue

{% raw %}
```vue
<script setup>
const props = defineProps({
  title: String,
});
</script>

<template>
  <h2>{{ props.title }}</h2>
</template>
```

#### Uso en el componente padre:

```vue
<ChildComponent title="Bienvenido" />
```

#### Variable desde el componente padre:

```vue
<ChildComponent :title="titleVariable" />
```
{% endraw %}

## Emits: Emitir eventos del hijop al padre

`defineEmits()` permite a un componente hijo emitir eventos personalizados que el componente padre puede escuchar. Con los eventos puede viajar información del componente hijo al componente padre.

### Ejemplo

#### ChildComponent.vue

{% raw %}
```vue
<script setup>
const emit = defineEmits(["sendMessage"]);

function notify() {
  emit("sendMessage", "Hola desde el hijo");
}
</script>

<template>
  <button @click="notify">Enviar mensaje</button>
</template>
```

#### Uso en el componente padre:

```vue
<ChildComponent @sendMessage="handleMessage" />
```

```vue
function handleMessage(msg) {
  console.log(msg);
}
```
{% endraw %}

## Slots: Personalizar el contenido de un componente hijo

Los `slots` permiten que el componente padre inserte contenido arbitrario dentro del componente hijo.

### Ejemplo

#### ChildComponent.vue (Card.vue)

{% raw %}
```vue
<template>
  <div class="card">
    <slot></slot>
  </div>
</template>

<style scoped>
.card {
  border: 1px solid #ddd;
  padding: 16px;
  border-radius: 8px;
}
</style>
```

#### Componente padre

```vue
<Card>
  <p>Este es el contenido personalizado del slot.</p>
</Card>
```
{% endraw %}

## Slots con nombre

Los slots pueden tener nombres para permitir múltiples zonas personalizables dentro de un componente.

### Ejemplo

#### ChildComponent.vue (Modal.vue)

{% raw %}
```vue
<template>
  <div class="modal">
    <header><slot name="header"></slot></header>
    <main><slot></slot></main>
    <footer><slot name="footer"></slot></footer>
  </div>
</template>
```

#### Componente padre

```vue
<Modal>
  <template #header>
    <h2>Título del Modal</h2>
  </template>
  <p>Contenido principal</p>
  <template #footer>
    <button>Cerrar</button>
  </template>
</Modal>
```
{% endraw %}

## Resumen

| Técnica | Dirección     | Uso                             |
| ------- | ------------- | ------------------------------- |
| Props   | Padre ➡️ Hijo | Enviar datos al hijo            |
| Emits   | Hijo ➡️ Padre | Notificar eventos al padre      |
| Slots   | Padre ➡️ Hijo | Personalizar contenido del hijo |