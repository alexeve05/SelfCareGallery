<template>
  <div class="page">
    <h1 class="page-title">Self Care Gallery</h1>
    <p class="page-subtitle">Click an image to see more details</p>
    <div class="filters">
      <button :class="{ active: selectedFilter === 'all'}"
      @click="selectedFilter = 'all'">All</button>
      <button :class="{ active: selectedFilter === '5'}"
      @click="selectedFilter = '5'">Quick</button>
      <button :class="{ active: selectedFilter === '15'}"
      @click="selectedFilter = '15'">Reset</button>
      <button :class="{ active: selectedFilter === '30+'}"
      @click="selectedFilter = '30+'">Full</button>
    </div>
    <GalleryPage :filter="selectedFilter" @open-modal="(item, i) => {selected = item; selectedIndex = i}"/>
    <Modal :item="selected" :index="selectedIndex" @close="selected = null"/>
  </div>
</template>

<script setup>
import GalleryPage from './components/GalleryPage.vue'
import Modal from './components/Modal.vue'
import {ref} from 'vue'
const selected = ref(null)
const selectedIndex = ref(null)
const selectedFilter = ref('all')
</script>

<style>
.filters{
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}
.filters button{
  padding: 6px 14px;
  border-radius: 20px;
  background: #f1efec;
  font-size: 0.8rem;
  color: #666;
}
.filters button.active{
  background: #e0d4ff;
  color: #4b3f72;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}
</style>