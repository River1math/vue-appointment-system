<template>
  <div class="page">
    <header class="hero">
      <h1>Appointment Booking System</h1>
      <p class="subtitle">
        A beginner-friendly Vue 3 project with form handling, list rendering,
        filtering, localStorage, props, emits, and computed logic.
      </p>
    </header>

    <main class="container">
      <section class="card">
        <h2>Create Appointment</h2>
        <AppointmentForm @add-appointment="addAppointment" />
      </section>

      <section class="card">
        <div class="top-row">
          <div>
            <h2>Appointments</h2>
            <p class="muted">
              Total: {{ appointments.length }} |
              Pending: {{ pendingCount }} |
              Completed: {{ completedCount }}
            </p>
          </div>

          <div class="filter-box">
            <label for="filter">Filter:</label>
            <select id="filter" v-model="filterStatus">
              <option value="all">All</option>
              <option value="pending">Pending</option>
              <option value="completed">Completed</option>
            </select>
          </div>
        </div>

        <AppointmentList
          :appointments="filteredAppointments"
          @delete-appointment="deleteAppointment"
          @toggle-status="toggleStatus"
        />
      </section>
    </main>
  </div>
</template>

<script>
import AppointmentForm from './components/AppointmentForm.vue'
import AppointmentList from './components/AppointmentList.vue'

export default {
  components: {
    AppointmentForm,
    AppointmentList,
  },
  data() {
    return {
      appointments: [],
      filterStatus: 'all',
    }
  },
  computed: {
    filteredAppointments() {
      if (this.filterStatus === 'pending') {
        return this.appointments.filter((item) => !item.completed)
      }

      if (this.filterStatus === 'completed') {
        return this.appointments.filter((item) => item.completed)
      }

      return this.appointments
    },
    pendingCount() {
      return this.appointments.filter((item) => !item.completed).length
    },
    completedCount() {
      return this.appointments.filter((item) => item.completed).length
    },
  },
  methods: {
    addAppointment(appointmentData) {
      const newAppointment = {
        id: Date.now(),
        ...appointmentData,
        completed: false,
        createdAt: new Date().toLocaleString(),
      }

      this.appointments.unshift(newAppointment)
      this.saveToLocalStorage()
    },
    deleteAppointment(id) {
      this.appointments = this.appointments.filter((item) => item.id !== id)
      this.saveToLocalStorage()
    },
    toggleStatus(id) {
      const target = this.appointments.find((item) => item.id === id)

      if (target) {
        target.completed = !target.completed
        this.saveToLocalStorage()
      }
    },
    saveToLocalStorage() {
      localStorage.setItem('appointments', JSON.stringify(this.appointments))
    },
    loadFromLocalStorage() {
      const storedAppointments = localStorage.getItem('appointments')

      if (storedAppointments) {
        this.appointments = JSON.parse(storedAppointments)
      }
    },
  },
  mounted() {
    this.loadFromLocalStorage()
  },
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: linear-gradient(180deg, #f5f7fb 0%, #edf2f7 100%);
  color: #1f2937;
}

.hero {
  max-width: 1100px;
  margin: 0 auto;
  padding: 48px 20px 24px;
}

.hero h1 {
  margin: 0 0 12px;
  font-size: 2.2rem;
  line-height: 1.2;
}

.subtitle {
  max-width: 760px;
  color: #4b5563;
  line-height: 1.7;
  margin: 0;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 20px 40px;
  display: grid;
  gap: 24px;
}

.card {
  background: #ffffff;
  border-radius: 18px;
  padding: 24px;
  box-shadow: 0 10px 30px rgba(15, 23, 42, 0.08);
  border: 1px solid #e5e7eb;
}

.card h2 {
  margin-top: 0;
  margin-bottom: 16px;
  font-size: 1.4rem;
}

.top-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
}

.muted {
  color: #6b7280;
  margin: 6px 0 0;
}

.filter-box {
  display: flex;
  align-items: center;
  gap: 10px;
}

.filter-box select {
  padding: 10px 12px;
  border-radius: 10px;
  border: 1px solid #d1d5db;
  background: #fff;
  font-size: 0.95rem;
}

@media (max-width: 640px) {
  .hero h1 {
    font-size: 1.8rem;
  }

  .card {
    padding: 18px;
  }
}
</style>
