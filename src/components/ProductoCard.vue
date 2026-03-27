<template>
  <div class="producto-card">
    <img :src="producto.imagen" :alt="producto.nombre" class="producto-img" />

    <h3>{{ producto.nombre }}</h3>
    <p class="descripcion">{{ producto.descripcion }}</p>
    <p class="precio">${{ producto.precio }}</p>

    <button @click="$emit('add-to-cart', producto)" class="btn-agregar">
      Agregar
    </button>
  </div>
</template>

<script setup>
defineProps({
  producto: Object
})

defineEmits(['add-to-cart'])
</script>