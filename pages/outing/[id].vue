<template>
  <div class="page" v-if="outing">

    <button class="back" @click="navigateTo('/')">← Back</button>

    <h1>{{ outing.title }}</h1>
    <p class="meta">{{ outing.location }} • {{ formatDate(outing.date) }}</p>

    <!-- IMAGES -->
    <div class="images">
      <img
        v-for="(img, index) in outing.images || []"
        :key="index"
        :src="img"
        @click="openViewer(index)"
      />
    </div>

    <!-- VIEWER -->
    <div
      v-if="viewerOpen"
      class="viewer"
      @touchstart="handleTouchStart"
      @touchend="handleTouchEnd"
    >
      <img :src="outing.images?.[currentIndex]" />

      <button class="close" @click="viewerOpen = false">✕</button>

      <button
        class="download"
        @click="downloadImage(outing.images?.[currentIndex], currentIndex)"
      >
        ⬇
      </button>

      <button class="nav left" @click="prevImage">‹</button>
      <button class="nav right" @click="nextImage">›</button>
    </div>

  </div>

  <!-- SAFE FALLBACK -->
  <div v-else class="page">
    <p>Loading outing...</p>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()

const outing = ref<any | null>(null)

const viewerOpen = ref(false)
const currentIndex = ref(0)

let startX = 0

onMounted(() => {
  try {
    const saved = JSON.parse(localStorage.getItem('outings') || '[]')
    outing.value = saved.find(
      (o: any) => o.id === Number(route.params.id)
    )
  } catch (e) {
    console.error('Failed loading outing', e)
  }
})

const openViewer = (index: number) => {
  currentIndex.value = index
  viewerOpen.value = true
}

const nextImage = () => {
  if (!outing.value?.images) return
  currentIndex.value =
    (currentIndex.value + 1) % outing.value.images.length
}

const prevImage = () => {
  if (!outing.value?.images) return
  currentIndex.value =
    (currentIndex.value - 1 + outing.value.images.length) %
    outing.value.images.length
}

const handleTouchStart = (e: TouchEvent) => {
  startX = e.touches[0].clientX
}

const handleTouchEnd = (e: TouchEvent) => {
  const endX = e.changedTouches[0].clientX

  if (startX - endX > 50) nextImage()
  if (endX - startX > 50) prevImage()
}

const downloadImage = (img: string, index: number) => {
  if (!img) return

  const link = document.createElement('a')
  link.href = img
  link.download = `memory-${index + 1}.jpg`
  document.body.appendChild(link)
  link.click()
  document.body.removeChild(link)
}

const formatDate = (date: string) => {
  return new Date(date).toLocaleDateString()
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: #F5EDE6;
  padding: 18px;
}

.back {
  background: none;
  border: none;
  color: #7A1E3A;
}

.meta {
  color: #6D597A;
}

.images {
  display: flex;
  gap: 8px;
  overflow-x: auto;
}

.images img {
  height: 160px;
  border-radius: 12px;
  cursor: pointer;
}

/* VIEWER */
.viewer {
  position: fixed;
  inset: 0;
  background: black;
  display: flex;
  align-items: center;
  justify-content: center;
}

.viewer img {
  max-width: 90%;
  max-height: 90%;
}

/* CONTROLS */
.close,
.download {
  position: absolute;
  color: white;
  font-size: 20px;
}

.close {
  top: 20px;
  right: 20px;
}

.download {
  bottom: 20px;
  right: 20px;
}

.nav {
  position: absolute;
  top: 50%;
  color: white;
  font-size: 30px;
}

.nav.left {
  left: 10px;
}

.nav.right {
  right: 10px;
}
</style>