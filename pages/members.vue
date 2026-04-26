<template>
  <div class="page">
    <!-- HEADER -->
    <header class="header">
      <h1>Group Members</h1>
      <p>Your private circle</p>
    </header>

    <!-- MEMBERS LIST -->
    <div class="list">
      <div class="member" v-for="m in members" :key="m.id">
        <!-- Avatar -->
        <div class="avatar">
          {{ getInitials(m.name) }}
        </div>

        <!-- Info -->
        <div class="info">
          <p class="name">{{ m.name }}</p>
          <p class="role" :class="m.role">
            {{ m.role }}
          </p>
        </div>

        <!-- Menu -->
        <div class="menu" @click="removeMember(m.id)">
          ⋮
        </div>
      </div>
    </div>

    <!-- ADD MEMBER -->
    <div class="add-box">
      <input v-model="newName" placeholder="Add new member name" />

      <select v-model="newRole">
        <option>Member</option>
        <option>Admin</option>
      </select>

      <button @click="addMember">Add Member</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

type Member = {
  id: number
  name: string
  role: string
}

const members = ref<Member[]>([])

const newName = ref('')
const newRole = ref('Member')

onMounted(() => {
  const saved = localStorage.getItem('members')
  if (saved) {
    members.value = JSON.parse(saved)
  } else {
    // default sample
    members.value = [
      { id: 1, name: "Aynalem", role: "Admin" },
      { id: 2, name: "Sara", role: "Member" },
      { id: 3, name: "Noah", role: "Member" }
    ]
  }
})

const save = () => {
  localStorage.setItem('members', JSON.stringify(members.value))
}

const addMember = () => {
  if (!newName.value) return

  members.value.push({
    id: Date.now(),
    name: newName.value,
    role: newRole.value
  })

  newName.value = ''
  newRole.value = 'Member'
  save()
}

const removeMember = (id: number) => {
  members.value = members.value.filter(m => m.id !== id)
  save()
}

const getInitials = (name: string) => {
  return name
    .split(' ')
    .map(n => n[0])
    .join('')
    .toUpperCase()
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
  color: #4A3F35;
}

.header p {
  margin-top: 4px;
  color: #7A1E3A;
  font-size: 14px;
}

/* LIST */
.list {
  margin-top: 20px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

/* MEMBER ITEM */
.member {
  background: white;
  border-radius: 16px;
  padding: 12px;
  display: flex;
  align-items: center;
  gap: 12px;
  box-shadow: 0 6px 16px rgba(0,0,0,0.05);
}

/* AVATAR */
.avatar {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  background: #7A1E3A;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
}

/* INFO */
.info {
  flex: 1;
}

.name {
  margin: 0;
  color: #4A3F35;
}

.role {
  font-size: 12px;
  margin-top: 2px;
}

.role.Admin {
  color: #7A1E3A;
  font-weight: 600;
}

.role.Member {
  color: #6D597A;
}

/* MENU */
.menu {
  font-size: 20px;
  color: #999;
  cursor: pointer;
}

/* ADD BOX */
.add-box {
  margin-top: 20px;
  background: white;
  padding: 12px;
  border-radius: 16px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.add-box input,
.add-box select {
  padding: 10px;
  border-radius: 10px;
  border: 1px solid #ddd;
}

.add-box button {
  background: #7A1E3A;
  color: white;
  border: none;
  padding: 10px;
  border-radius: 10px;
}
</style>