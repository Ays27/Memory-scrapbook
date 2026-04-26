<template>
  <div class="page">
    <h1>Create Outing</h1>

    <div class="form">
      <input v-model="title" placeholder="Outing Title" />
      <input v-model="location" placeholder="Location" />
      <input v-model="date" type="date" />

      <!-- MEMBER SELECT -->
      <div class="members">
        <p>Select Members</p>

        <div
          v-for="m in allMembers"
          :key="m.id"
          class="member"
          @click="toggleMember(m.id)"
          :class="{ active: selectedMembers.includes(m.id) }"
        >
          {{ getInitials(m.name) }}
        </div>
      </div>

      <!-- IMAGE UPLOAD -->
      <input type="file" multiple @change="handleFiles" />

      <button @click="createOuting">Create Outing</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

type Member = {
  id: number
  name: string
}

const title = ref('')
const location = ref('')
const date = ref('')
const images = ref<string[]>([])
const selectedMembers = ref<number[]>([])
const allMembers = ref<Member[]>([])

onMounted(() => {
  const saved = localStorage.getItem('members')
  if (saved) allMembers.value = JSON.parse(saved)
})

const toggleMember = (id: number) => {
  if (selectedMembers.value.includes(id)) {
    selectedMembers.value = selectedMembers.value.filter(i => i !== id)
  } else {
    selectedMembers.value.push(id)
  }
}

const handleFiles = (e: Event) => {
  const files = (e.target as HTMLInputElement).files
  if (!files) return

  Array.from(files).forEach(file => {
    const reader = new FileReader()
    reader.onload = () => images.value.push(reader.result as string)
    reader.readAsDataURL(file)
  })
}

const createOuting = () => {
  if (!title.value || !location.value || !date.value) return

  const existing = JSON.parse(localStorage.getItem('outings') || '[]')

  existing.push({
    id: Date.now(),
    title: title.value,
    location: location.value,
    date: date.value,
    images: images.value,
    members: selectedMembers.value
  })

  localStorage.setItem('outings', JSON.stringify(existing))
  navigateTo('/')
}

const getInitials = (name: string) =>
  name.split(' ').map(n => n[0]).join('').toUpperCase()
</script>

<style scoped>
.page {
  background: #F5EDE6;
  padding: 18px;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.members {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.member {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: #ddd;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

.member.active {
  background: #7A1E3A;
  color: white;
}
</style>