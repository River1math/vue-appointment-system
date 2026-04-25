<template>
  <form class="form" @submit.prevent="handleSubmit">
    <div class="grid">
      <div class="form-control">
        <label for="name">Customer Name</label>
        <input
          id="name"
          type="text"
          v-model.trim="form.name"
          placeholder="Enter customer name"
        />
        <p v-if="errors.name" class="error">{{ errors.name }}</p>
      </div>

      <div class="form-control">
        <label for="phone">Phone</label>
        <input
          id="phone"
          type="text"
          v-model.trim="form.phone"
          placeholder="Enter phone number"
        />
        <p v-if="errors.phone" class="error">{{ errors.phone }}</p>
      </div>

      <div class="form-control">
        <label for="date">Date</label>
        <input id="date" type="date" v-model="form.date" />
        <p v-if="errors.date" class="error">{{ errors.date }}</p>
      </div>

      <div class="form-control">
        <label for="time">Time</label>
        <input id="time" type="time" v-model="form.time" />
        <p v-if="errors.time" class="error">{{ errors.time }}</p>
      </div>

      <div class="form-control">
        <label for="service">Service</label>
        <select id="service" v-model="form.service">
          <option value="">Please choose a service</option>
          <option value="Haircut">Haircut</option>
          <option value="Consultation">Consultation</option>
          <option value="Dental Check">Dental Check</option>
          <option value="Nail Care">Nail Care</option>
          <option value="Massage">Massage</option>
        </select>
        <p v-if="errors.service" class="error">{{ errors.service }}</p>
      </div>

      <div class="form-control">
        <label for="note">Note</label>
        <input
          id="note"
          type="text"
          v-model.trim="form.note"
          placeholder="Any special note"
        />
      </div>
    </div>

    <div class="actions">
      <button type="submit">Add Appointment</button>
      <button type="button" class="secondary" @click="resetForm">Reset</button>
    </div>
  </form>
</template>

<script>
export default {
  emits: ['add-appointment'],
  data() {
    return {
      form: {
        name: '',
        phone: '',
        date: '',
        time: '',
        service: '',
        note: '',
      },
      errors: {
        name: '',
        phone: '',
        date: '',
        time: '',
        service: '',
      },
    }
  },
  methods: {
    validateForm() {
      this.errors = {
        name: '',
        phone: '',
        date: '',
        time: '',
        service: '',
      }

      let isValid = true

      if (!this.form.name) {
        this.errors.name = 'Name is required.'
        isValid = false
      }

      if (!this.form.phone) {
        this.errors.phone = 'Phone is required.'
        isValid = false
      }

      if (!this.form.date) {
        this.errors.date = 'Date is required.'
        isValid = false
      }

      if (!this.form.time) {
        this.errors.time = 'Time is required.'
        isValid = false
      }

      if (!this.form.service) {
        this.errors.service = 'Please choose a service.'
        isValid = false
      }

      return isValid
    },
    handleSubmit() {
      if (!this.validateForm()) {
        return
      }

      this.$emit('add-appointment', {
        ...this.form,
      })

      this.resetForm()
    },
    resetForm() {
      this.form = {
        name: '',
        phone: '',
        date: '',
        time: '',
        service: '',
        note: '',
      }

      this.errors = {
        name: '',
        phone: '',
        date: '',
        time: '',
        service: '',
      }
    },
  },
}
</script>

<style scoped>
.form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

.form-control {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-control label {
  font-weight: 600;
  color: #374151;
}

.form-control input,
.form-control select {
  padding: 12px 14px;
  border: 1px solid #d1d5db;
  border-radius: 12px;
  outline: none;
  font-size: 0.95rem;
  background: #fff;
  transition: 0.2s ease;
}

.form-control input:focus,
.form-control select:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 4px rgba(59, 130, 246, 0.12);
}

.actions {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

button {
  border: none;
  padding: 12px 18px;
  border-radius: 12px;
  cursor: pointer;
  font-weight: 700;
  font-size: 0.95rem;
  background: #2563eb;
  color: white;
  transition: 0.2s ease;
}

button:hover {
  transform: translateY(-1px);
  opacity: 0.95;
}

.secondary {
  background: #e5e7eb;
  color: #111827;
}

.error {
  margin: 0;
  color: #dc2626;
  font-size: 0.88rem;
}

@media (max-width: 700px) {
  .grid {
    grid-template-columns: 1fr;
  }
}
</style>