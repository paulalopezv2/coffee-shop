<template>
  <div class="carrito">
    <h2>🛒 Carrito</h2>

    <p v-if="carrito.length === 0">Tu carrito está vacío.</p>

    <ul v-else>
      <li v-for="(item, index) in carrito" :key="index" class="item-carrito">
        <span>{{ item.nombre }} - ${{ item.precio }}</span>
        <button @click="$emit('remove-from-cart', index)" class="btn-eliminar">
          Eliminar
        </button>
      </li>
    </ul>

    <h3 class="total">Total: ${{ total }}</h3>
  </div>
</template>

<script setup>
defineProps({
  carrito: Array,
  total: Number
})

defineEmits(['remove-from-cart'])
</script>