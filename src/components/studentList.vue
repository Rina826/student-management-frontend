<script setup>
import axios from 'axios'
import { computed, onMounted, reactive, ref } from 'vue'

const api = axios.create({
  baseURL: 'http://127.0.0.1:8000/api',
})

const students = ref([])
const loading = ref(false)
const error = ref('')
const dialogOpen = ref(false)
const submitting = ref(false)
const formError = ref('')
const formMode = ref('create')

const form = reactive({
  id: null,
  name: '',
  email: '',
  age: '',
})

const pageTitle = computed(() => 'Student List')
const dialogTitle = computed(() => (formMode.value === 'create' ? 'Add Student' : 'Edit Student'))
const dialogButton = computed(() => (formMode.value === 'create' ? 'Save Student' : 'Update Student'))

const normalizeStudents = (payload) => {
  const list = Array.isArray(payload)
    ? payload
    : Array.isArray(payload?.data)
      ? payload.data
      : Array.isArray(payload?.students)
        ? payload.students
        : []

  return list.map((student) => ({
    id: student.id,
    name: student.name ?? student.student_name ?? '',
    email: student.email ?? student.student_email ?? '',
    age: student.age ?? student.student_age ?? '',
  }))
}

const getErrorMessage = (err, fallback) => {
  return err?.response?.data?.message || fallback
}

const resetForm = () => {
  form.id = null
  form.name = ''
  form.email = ''
  form.age = ''
  formError.value = ''
}

const openCreate = () => {
  formMode.value = 'create'
  resetForm()
  dialogOpen.value = true
}

const openEdit = (student) => {
  formMode.value = 'edit'
  form.id = student.id
  form.name = student.name ?? ''
  form.email = student.email ?? ''
  form.age = student.age ?? ''
  formError.value = ''
  dialogOpen.value = true
}

const closeDialog = () => {
  dialogOpen.value = false
  resetForm()
}

const fetchStudents = async () => {
  loading.value = true
  error.value = ''

  try {
    const response = await api.get('/students')
    students.value = normalizeStudents(response.data)
  } catch (err) {
    error.value = getErrorMessage(err, 'Could not load students from the backend.')
  } finally {
    loading.value = false
  }
}

const saveStudent = async () => {
  formError.value = ''

  if (!form.name.trim() || !form.email.trim() || form.age === '') {
    formError.value = 'Please fill in name, email, and age.'
    return
  }

  submitting.value = true

  const payload = {
    name: form.name.trim(),
    email: form.email.trim(),
    age: Number(form.age),
  }

  try {
    if (formMode.value === 'create') {
      await api.post('/students', payload)
    } else {
      await api.put(`/students/${form.id}`, payload)
    }

    await fetchStudents()
    closeDialog()
  } catch (err) {
    formError.value = getErrorMessage(err, 'Could not save the student.')
  } finally {
    submitting.value = false
  }
}

const deleteStudent = async (student) => {
  const confirmed = window.confirm(`Delete ${student.name}?`)
  if (!confirmed) return

  error.value = ''

  try {
    await api.delete(`/students/${student.id}`)
    await fetchStudents()
  } catch (err) {
    error.value = getErrorMessage(err, 'Could not delete the student.')
  }
}

onMounted(fetchStudents)
</script>

<template>
  <section class="page-shell">
    <div class="page-card">
      <div class="page-card__header">
        <div>
          <p class="eyebrow">Students</p>
          <h1>{{ pageTitle }}</h1>
          <p class="page-card__subtitle">Manage student records from your backend.</p>
        </div>

        <button class="primary-button" type="button" @click="openCreate">
          Add Student
        </button>
      </div>

      <div class="table-shell">
        <div v-if="loading" class="table-state">Loading students...</div>

        <div v-else-if="error" class="table-state table-state--error">
          <p>{{ error }}</p>
          <button class="table-state__action" type="button" @click="fetchStudents">Try again</button>
        </div>

        <div v-else>
          <table class="student-table">
            <thead>
              <tr>
                <th>ID</th>
                <th>Name</th>
                <th>Email</th>
                <th>Age</th>
                <th>Action</th>
              </tr>
            </thead>

            <tbody>
              <tr v-for="student in students" :key="student.id">
                <td>{{ student.id }}</td>
                <td>{{ student.name }}</td>
                <td>{{ student.email }}</td>
                <td>{{ student.age }}</td>
                <td>
                  <div class="action-links">
                    <button class="action-link" type="button" @click="openEdit(student)">
                      Edit
                    </button>
                    <button class="action-link action-link--danger" type="button" @click="deleteStudent(student)">
                      Delete
                    </button>
                  </div>
                </td>
              </tr>

              <tr v-if="students.length === 0">
                <td class="student-table__empty" colspan="5">No students found.</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>

    <div v-if="dialogOpen" class="modal-backdrop" @click.self="closeDialog">
      <div class="modal-card" role="dialog" aria-modal="true">
        <div class="modal-card__header">
          <h2>{{ dialogTitle }}</h2>
          <button class="icon-button" type="button" aria-label="Close dialog" @click="closeDialog">
            x
          </button>
        </div>

        <form class="student-form" @submit.prevent="saveStudent">
          <div class="form-grid">
            <label class="field-label">
              <span>Name</span>
              <input v-model="form.name" class="field-input" type="text" placeholder="Enter student name" />
            </label>

            <label class="field-label">
              <span>Email</span>
              <input v-model="form.email" class="field-input" type="email" placeholder="Enter student email" />
            </label>

            <label class="field-label">
              <span>Age</span>
              <input v-model="form.age" class="field-input" type="number" min="1" placeholder="Enter student age" />
            </label>
          </div>

          <p v-if="formError" class="form-error">{{ formError }}</p>

          <div class="modal-actions">
            <button class="secondary-button" type="button" @click="closeDialog">
              Cancel
            </button>
            <button class="primary-button" type="submit" :disabled="submitting">
              {{ submitting ? 'Saving...' : dialogButton }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </section>
</template>
