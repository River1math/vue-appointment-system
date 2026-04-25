<template>
  <div>
    <div v-if="appointments.length === 0" class="empty-state">
      No appointments found. Please create one first.
    </div>

    <ul v-else class="list">
      <li
        v-for="appointment in appointments"
        :key="appointment.id"
        class="item"
        :class="{ completed: appointment.completed }"
      >
        <div class="item-header">
          <div>
            <h3>{{ appointment.name }}</h3>
            <p class="service">{{ appointment.service }}</p>
          </div>

          <span class="badge" :class="appointment.completed ? 'done' : 'pending'">
            {{ appointment.completed ? 'Completed' : 'Pending' }}
          </span>
        </div>

        <div class="details">
          <p><strong>Phone:</strong> {{ appointment.phone }}</p>
          <p><strong>Date:</strong> {{ appointment.date }}</p>
          <p><strong>Time:</strong> {{ appointment.time }}</p>
          <p><strong>Note:</strong> {{ appointment.note || 'None' }}</p>
          <p><strong>Created At:</strong> {{ appointment.createdAt }}</p>
        </div>

        <div class="item-actions">
          <button class="toggle-btn" @click="$emit('toggle-status', appointment.id)">
            {{ appointment.completed ? 'Mark as Pending' : 'Mark as Completed' }}
          </button>

          <button class="delete-btn" @click="$emit('delete-appointment', appointment.id)">
            Delete
          </button>
        </div>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  props: {
    appointments: {
      type: Array,
      required: true,
    },
  },
  emits: ['delete-appointment', 'toggle-status'],
}
</script>

<style scoped>
.empty-state {
  padding: 24px;
  border-radius: 14px;
  background: #f9fafb;
  border: 1px dashed #d1d5db;
  color: #6b7280;
  text-align: center;
}

.list {
  list-style: none;
  padding: 0;
  margin: 18px 0 0;
  display: grid;
  gap: 16px;
}

.item {
  border: 1px solid #e5e7eb;
  background: #fff;
  border-radius: 16px;
  padding: 18px;
  transition: 0.2s ease;
}

.item.completed {
  background: #f0fdf4;
  border-color: #bbf7d0;
}

.item-header {
  display: flex;
  justify-content: space-between;
  align-items: start;
  gap: 16px;
  margin-bottom: 14px;
}

.item-header h3 {
  margin: 0 0 6px;
  font-size: 1.15rem;
}

.service {
  margin: 0;
  color: #6b7280;
}

.badge {
  font-size: 0.8rem;
  font-weight: 700;
  padding: 8px 12px;
  border-radius: 999px;
}

.pending {
  background: #fef3c7;
  color: #92400e;
}

.done {
  background: #dcfce7;
  color: #166534;
}

.details {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 10px 16px;
  margin-bottom: 16px;
}

.details p {
  margin: 0;
  color: #374151;
}

.item-actions {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.item-actions button {
  border: none;
  border-radius: 12px;
  padding: 10px 14px;
  cursor: pointer;
  font-weight: 700;
}

.toggle-btn {
  background: #2563eb;
  color: #fff;
}

.delete-btn {
  background: #ef4444;
  color: #fff;
}

@media (max-width: 700px) {
  .details {
    grid-template-columns: 1fr;
  }

  .item-header {
    flex-direction: column;
  }
}
</style>