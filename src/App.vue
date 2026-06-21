<script setup>
import { ref, computed } from 'vue'
import jsPDF from 'jspdf'

const tasks = ref([])
const newTask = ref('')
const filter = ref('all')

function addTask() {
  if (newTask.value !== '') {
    tasks.value.push({ text: newTask.value, done: false })
    newTask.value = ''
  }
}

function deleteTask(index) {
  tasks.value.splice(index, 1)
}

const filteredTasks = computed(() => {
  if (filter.value === 'done') {
    return tasks.value.filter(task => task.done)
  } else if (filter.value === 'active') {
    return tasks.value.filter(task => !task.done)
  } else {
    return tasks.value
  }
})

// ฟังก์ชัน export เฉพาะชื่องาน + สถานะงาน
function exportPDF() {
  const doc = new jsPDF()
  doc.setFontSize(18)
  doc.text('Daily routine', 10, 10)

  doc.setFontSize(12)
  filteredTasks.value.forEach((task, i) => {
    const status = task.done ? 'Done' : 'Active'
    doc.text(`${i + 1}. ${task.text} - ${status}`, 10, 20 + i * 10)
  })

  doc.save('daily_routine.pdf')
}
</script>

<template>
  <div class="container">
    <h1>Daily routine</h1>

    <input v-model="newTask" placeholder="To do list" @keyup.enter="addTask" />
    <button @click="addTask">Add Task</button>

    <div>
      <button @click="filter = 'all'">All</button>
      <button @click="filter = 'active'">Active</button>
      <button @click="filter = 'done'">Done</button>
    </div>

    <ul>
      <li v-for="(task, i) in filteredTasks" :key="i">
        <input type="checkbox" v-model="task.done" />
        <span :style="{ textDecoration: task.done ? 'line-through' : 'none' }">
          {{ task.text }}
        </span>
        <button @click="deleteTask(i)">Delete</button>
      </li>
    </ul>

    <!-- ปุ่ม Export PDF -->
    <button @click="exportPDF">Export to PDF</button>
  </div>
</template>
