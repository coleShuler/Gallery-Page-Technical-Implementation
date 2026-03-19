<template>
  <div class="app">
    <h1>Fictional Gallery</h1>

    <div class="gallery">
      <div v-for="item in items" :key="item.title" class="card">
        <img :src="`/images/${item.image}`" :alt="item.title" />
        <h2>{{ item.title }}</h2>
        <p>{{ item.category }}</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      items: []
    }
  },
  async mounted() {
    const res = await fetch('/data.json')
    const data = await res.json()
    this.items = data.items
  }
}
</script>

<style>
.app {
  text-align: center;
  font-family: Arial, sans-serif;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  padding: 20px;
}

.card {
  border: 1px solid #ccc;
  border-radius: 10px;
  padding: 10px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

.card img {
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 8px;
}
</style>
