---
title: Formularios 
parent: Directivas
nav_order: 6
---

# Formularios y sus inputs

## Indice
{: .no_toc}
- TOC
{:toc}

## Introducción

Los formularios son un elemento fundamental en cualquier aplicación web, y en Vue.js podemos gestionarlos de forma reactiva y sencilla. Usando la directiva `v-model`, podemos conectar cada campo de un formulario directamente con una propiedad reactiva. Además, con el evento `@submit.prevent`, controlamos el envío del formulario evitando el comportamiento por defecto.

Veremos como montar un formulario en Vue3 usando lo siguiente:

- Crear formularios con `v-model`
- Validar formularios de forma sencilla
- Mostrar mensajes de error reactivos
- Para input de texto o textArea: usa el `value` y el evento `input`
- Para el checkbox y radio: usa el `checked` y el evento `change`
- Para el select: usa el `value` y el evento `change`

Es recomendable ignorar los valores HTML iniciales (value, checked, selected) y utilizar el estado JS como la 'fuente de la verdad': inicializa los datos en JS (por ejemplo con `ref`).

## Elementos básicos

### 1. Input de texto

Sincroniza en tiempo real.

```vue
<input v-model="message" placeholder="edit me" />
<p>Message: {{ message }}</p>
```

### 2. Textarea

No se recomienda usar interpolación `{{ }}` dentro de `<textarea>`

{% raw %}
```vue
<textarea v-model="message"></textarea>
<p style="white-space: pre-line;">{{ message }}</p>
```
{% endraw %}

### 3. Checkbox

- Simple (boolean):
  
```vue
<input type="checkbox" v-model="checked" />
<p>Checked: {{ checked }}</p>
```

- Multiples: Vincula un array de valores seleccionados.

{% raw %}
```vue
<label><input type="checkbox" value="Jack" v-model="checkedNames" /> Jack</label>
<label><input type="checkbox" value="John" v-model="checkedNames" /> John</label>
<label><input type="checkbox" value="Mike" v-model="checkedNames" /> Mike</label>
<p>Seleccionados: {{ checkedNames.join(', ') }}</p>
```
{% endraw %}

### 4. Radio

```vue
<label><input type="radio" value="One" v-model="picked" /> One</label>
<label><input type="radio" value="Two" v-model="picked" /> Two</label>
<p>Elegido: {{ picked }}</p>
```

### 5. Select

- Simple:

{% raw %}
```vue
<select v-model="selected">
  <option disabled value="">Elige una opción</option>
  <option>A</option>
  <option>B</option>
  <option>C</option>
</select>
<p>Seleccionado: {{ selected }}</p>
```
{% endraw %}
- Multiple: agrega `multiple` y vincula un array

{% raw %}
```vue
<select v-model="selectedMany" multiple size="4">
  <option value="a">A</option>
  <option value="b">B</option>
  <option value="c">C</option>
  <option value="d">D</option>
</select>
<p>Seleccionados: {{ selectedMany.join(', ') }}</p>
```
{% endraw %}

- Dinámico (v-for y objetos {text, value}):

{% raw %}
```vue
<select v-model="country">
  <option value="">Selecciona país</option>
  <option v-for="opt in countries" :key="opt.value" :value="opt.value">
    {{ opt.text }}
  </option>
</select>

<script setup>
const countries = ref([
      { text: 'España', value: 'es' },
      { text: 'Francia', value: 'fr' },
      { text: 'Italia', value: 'it' }
    ])
const country = ref('')
</script>
```
{% endraw %}

### 6. Vinculación de valores

- Checkbox con valores personalizados: `true-value` y `false-value`:

```vue
<input type="checkbox" v-model="agree" true-value="yes" false-value="no" />
<p>Acepta: {{ agree }}</p>
```

## Creación de formularios con v-model

`v-model` crea un binding bidireccional, lo que significa que el valor del input siempre reflejará el valor de la variable, y cualquier cambio en el input actualizará automáticamente la variable.
Como el comportamiento por defecto del evento `submit` es recargar la página debemos prevenirlo. Esto se puede conseguir añadiendo `.prevent` al event listener. Quedando así: `@submit.prevent`.

### Ejemplo básico

{% raw %}
```vue
<script setup>
import { ref } from "vue";

const formData = ref({
  name: "",
  email: "",
});

function handleSubmit() {
  console.log("Formulario enviado:", formData.value);
}
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <label for="name">Nombre:</label>
    <input id="name" v-model="formData.name" type="text" />

    <label for="email">Email:</label>
    <input id="email" v-model="formData.email" type="email" />

    <button>Enviar</button>
  </form>
</template>

<style scoped>
form {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
input,
button {
  padding: 8px;
}
</style>
```
{% endraw %}

## Validación de formularios básica

En Vue podemos validar los formularios directamente en el método `handleSubmit`, o incluso con propiedades computadas.

### Ejemplo

{% raw %}
```vue
<script setup>
import { ref } from "vue";

const formData = ref({
  name: "",
  email: "",
});

const errors = ref([]);

function validateForm() {
  errors.value = [];

  if (!formData.value.name) {
    errors.value.push("El nombre es obligatorio.");
  }

  if (!formData.value.email.includes("@")) {
    errors.value.push("El email debe ser válido.");
  }
}

function handleSubmit() {
  validateForm();

  if (errors.value.length === 0) {
    console.log("Formulario válido:", formData.value);
  }
}
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <label for="name">Nombre:</label>
    <input id="name" v-model="formData.name" type="text" />

    <label for="email">Email:</label>
    <input id="email" v-model="formData.email" type="email" />

    <ul v-if="errors.length">
      <li v-for="(error, index) in errors" :key="index">{{ error }}</li>
    </ul>

    <button type="submit">Enviar</button>
  </form>
</template>

<style scoped>
form {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
input,
button {
  padding: 8px;
}
ul {
  color: red;
  margin: 0;
  padding: 0;
  list-style: none;
}
</style>
```
{% endraw %}

## Manejar el estado de envío
Es habitual deshabilitar el botón de enviar mientras el formulario es inválido o está procesando.

### Ejemplo

{% raw %}
```vue
<script setup>
import { ref, computed } from "vue";

const formData = ref({
  name: "",
  email: "",
});

const isFormValid = computed(() => {
  return formData.value.name && formData.value.email.includes("@");
});

function handleSubmit() {
  console.log("Formulario enviado:", formData.value);
}
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <label for="name">Nombre:</label>
    <input id="name" v-model="formData.name" type="text" />

    <label for="email">Email:</label>
    <input id="email" v-model="formData.email" type="email" />

    <button type="submit" :disabled="!isFormValid">Enviar</button>
  </form>
</template>

<style scoped>
button:disabled {
  background-color: lightgray;
  cursor: not-allowed;
}
</style>
```
{% endraw %}

## Validación en tiempo real

Podemos observar los cambios de los campos y validar automáticamente con `watch`.

### Ejemplo

{% raw %}
```vue
<script setup>
import { ref, watch } from "vue";

const email = ref("");
const emailError = ref("");

watch(email, (newValue) => {
  if (!newValue.includes("@")) {
    emailError.value = "El email debe ser válido";
  } else {
    emailError.value = "";
  }
});
</script>

<template>
  <div>
    <label>Email:</label>
    <input v-model="email" type="email" />
    <p v-if="emailError" class="error">{{ emailError }}</p>
  </div>
</template>

<style scoped>
.error {
  color: red;
}
</style>
```
{% endraw %}

## Resumen

| Técnica           | Propósito                                                          |
| ----------------- | ------------------------------------------------------------------ |
| `v-model`         | Conectar inputs con variables reactivas                            |
| `@submit.prevent` | Controlar el envío manualmente previniendo la recarga de la página |
| `computed`        | Calcular validez de formulario                                     |
| `watch`           | Validar en tiempo real                                             |