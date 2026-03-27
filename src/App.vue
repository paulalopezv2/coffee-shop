<template>
  <main class="contenedor">
    <section class="hero">
      <h1>☕ Coffee Shop</h1>
      <p>Tu tienda de café favorita</p>
    </section>

    <section class="productos">
      <h2>Nuestros cafés</h2>

      <div class="grid-productos">
        <ProductoCard
          v-for="producto in productos"
          :key="producto.id"
          :producto="producto"
          @add-to-cart="agregarAlCarrito"
        />
      </div>
    </section>

    <Carrito
      :carrito="carrito"
      :total="total"
      @remove-from-cart="eliminarDelCarrito"
    />
  </main>
</template>

<script setup>
import { ref, computed } from 'vue'
import ProductoCard from './components/ProductoCard.vue'
import Carrito from './components/Carrito.vue'

const productos = ref([
  {
    id: 1,
    nombre: 'Espresso',
    descripcion: 'Café intenso y aromático.',
    precio: 2500,
    imagen: 'https://images.unsplash.com/photo-1511920170033-f8396924c348?auto=format&fit=crop&w=600&q=80'
  },
  {
    id: 2,
    nombre: 'Latte',
    descripcion: 'Suave mezcla de café y leche.',
    precio: 3200,
    imagen: 'https://images.unsplash.com/photo-1509042239860-f550ce710b93?auto=format&fit=crop&w=600&q=80'
  },
  {
    id: 3,
    nombre: 'Capuccino',
    descripcion: 'Espuma cremosa y sabor delicioso.',
    precio: 3500,
    imagen: 'https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?auto=format&fit=crop&w=600&q=80'
  }
])

const carrito = ref([])

const agregarAlCarrito = (producto) => {
  carrito.value.push(producto)
}

const eliminarDelCarrito = (index) => {
  carrito.value.splice(index, 1)
}

const total = computed(() => {
  return carrito.value.reduce((acc, item) => acc + item.precio, 0)
})
</script>

<style>
body {
  margin: 0;
  font-family: 'Poppins', sans-serif;
  background: #f9f4f4;
  color: #2e2e2e;
}

.contenedor {
  max-width: 1200px;
  margin: 0 auto;
  padding: 30px 20px;
}

.hero {
  text-align: center;
  padding: 40px 20px;
  background: linear-gradient(180deg, #f3d9db 0%, #f9f4f4 100%);
  border-radius: 24px;
  margin-bottom: 40px;
}

.hero h1 {
  margin: 0;
  font-size: 2.5rem;
}

.hero p {
  color: #666;
}

.productos h2 {
  margin-bottom: 20px;
}

.grid-productos {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
  margin-bottom: 40px;
}

.producto-card {
  background: white;
  border-radius: 20px;
  padding: 18px;
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.08);
  text-align: center;
}

.producto-img {
  width: 100%;
  height: 180px;
  object-fit: cover;
  border-radius: 16px;
}

.descripcion {
  color: #666;
  font-size: 14px;
}

.precio {
  font-weight: bold;
  margin: 12px 0;
}

.btn-agregar,
.btn-eliminar {
  border: none;
  background: #e8c1c5;
  color: #1c1c1c;
  padding: 10px 16px;
  border-radius: 999px;
  cursor: pointer;
  font-weight: 600;
}

.btn-agregar:hover,
.btn-eliminar:hover {
  background: #d89ca3;
}

.carrito {
  background: white;
  border-radius: 24px;
  padding: 24px;
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.08);
}

.item-carrito {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  gap: 12px;
}

.total {
  margin-top: 20px;
}
</style>