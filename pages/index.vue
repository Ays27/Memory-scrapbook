<template>
  <div class="page">

    <!-- 🧠 NO GROUP → CREATE GROUP -->
    <div v-if="!group" class="group-setup">
      <h1>Create Your Group</h1>

      <input
        v-model="groupName"
        placeholder="Group name"
      />

      <div class="members-input">
        <input v-model="newMember" placeholder="Add member" />
        <button @click="addMember">Add</button>
      </div>

      <div class="members-list">
        <div v-for="m in members" :key="m.id" class="member">
          {{ m.name }}
        </div>
      </div>

      <button class="primary" @click="createGroup">
        Create Group
      </button>
    </div>

    <!-- ✅ GROUP EXISTS -->
    <div v-else>

      <!-- HEADER -->
      <header class="header">
        <h1>{{ group.name }}</h1>
        <p>Squad Adventures</p>
      </header>

      <!-- 🧼 EMPTY STATE -->
      <div v-if="outings.length === 0" class="empty-state">
        <h2>No memories yet</h2>
        <p>Start your first outing ✨</p>
      </div>

      <!-- EVENT CARDS -->
      <div class="grid" v-else>
        <div
          class="card"
          v-for="item in outings"
          :key="item.id"
          @click="goToDetail(item.id)"
        >
          <div class="images">
            <img v-for="img in item.images" :key="img" :src="img" />
          </div>

          <div class="content">
            <h2>{{ item.title }}</h2>

            <p class="meta">📍 {{ item.location }}</p>
            <p class="meta">📅 {{ formatDate(item.date) }}</p>

            <p class="members">
              👥 {{ item.members?.length || 0 }} members
            </p>
          </div>
        </div>
      </div>

      <!-- FAB -->
      <button class="fab" @click="goCreate">＋</button>

    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

type Member = {
  id: number
  name: string
}

type Group = {
  name: string
  members: Member[]
}

type Outing = {
  id: number
  title: string
  location: string
  date: string
  images: string[]
  members?: number[]
}

const outings = ref<Outing[]>([])
const group = ref<Group | null>(null)

const groupName = ref('')
const newMember = ref('')
const members = ref<Member[]>([])

onMounted(() => {
  loadGroup()
  loadOutings()
})

const loadGroup = () => {
  const saved = localStorage.getItem('group')
  if (saved) group.value = JSON.parse(saved)
}

const loadOutings = () => {
  const saved = localStorage.getItem('outings')
  if (saved) outings.value = JSON.parse(saved)
}

const addMember = () => {
  if (!newMember.value) return

  members.value.push({
    id: Date.now(),
    name: newMember.value
  })

  newMember.value = ''
}

const createGroup = () => {
  if (!groupName.value || members.value.length === 0) return

  const newGroup = {
    name: groupName.value,
    members: members.value
  }

  localStorage.setItem('group', JSON.stringify(newGroup))
  localStorage.setItem('members', JSON.stringify(members.value))

  group.value = newGroup
}

const goCreate = () => navigateTo('/create')
const goToDetail = (id: number) => navigateTo(`/outing/${id}`)

const formatDate = (date: string) => {
  return new Date(date).toLocaleDateString('en-US', {
    month: 'long',
    day: 'numeric',
    year: 'numeric'
  })
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: #F5EDE6;
  padding: 18px;
  font-family: system-ui;
}

/* HEADER */
.header h1 {
  margin: 0;
  font-size: 26px;
  color: #4A3F35;
}

.header p {
  margin-top: 4px;
  color: #7A1E3A;
}

/* EMPTY */
.empty-state {
  margin-top: 60px;
  text-align: center;
  color: #6D597A;
}

/* GRID */
.grid {
  margin-top: 20px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

/* CARD */
.card {
  background: white;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 8px 24px rgba(0,0,0,0.06);
}

/* IMAGES */
.images {
  display: flex;
  gap: 6px;
  overflow-x: auto;
  padding: 8px;
}

.images img {
  height: 140px;
  border-radius: 12px;
  object-fit: contain;
  background: #eee;
}

/* CONTENT */
.content {
  padding: 12px;
}

.meta {
  font-size: 13px;
  color: #6D597A;
}

.members {
  font-size: 12px;
  color: #7A1E3A;
}

/* FAB */
.fab {
  position: fixed;
  bottom: 20px;
  right: 20px;
  width: 58px;
  height: 58px;
  border-radius: 50%;
  border: none;
  background: #7A1E3A;
  color: white;
  font-size: 28px;
}

/* GROUP SETUP */
.group-setup input {
  width: 100%;
  padding: 10px;
  margin-top: 10px;
  border-radius: 10px;
}

.members-input {
  display: flex;
  gap: 8px;
  margin-top: 10px;
}

.member {
  background: #7A1E3A;
  color: white;
  padding: 6px 10px;
  border-radius: 10px;
  display: inline-block;
  margin: 4px;
}

.primary {
  margin-top: 16px;
  width: 100%;
  padding: 12px;
  background: #7A1E3A;
  color: white;
  border: none;
  border-radius: 12px;
}
</style>