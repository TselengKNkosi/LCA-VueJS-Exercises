<template>
  <!-- Class Card -->
  <article class="class-card">
    <!-- Card Header -->
    <div class="card-header">
      <div class="header-left">
        <h4 class="class-name">{{ fitnessClass.name }}</h4>
        <p class="coach-name">👤 {{ fitnessClass.coach }}</p>
      </div>

      <!-- Delete Button -->
      <button
        class="btn-delete"
        @click="handleDelete"
        title="Delete this class"
        aria-label="Delete class"
      >
        🗑️
      </button>
    </div>

    <!-- Card Body - Class Details -->
    <div class="card-body">
      <!-- Date & Time -->
      <div class="detail-row">
        <span class="detail-icon">📅</span>
        <span class="detail-text">
          {{ formatDate(fitnessClass.date) }}
        </span>
      </div>

      <div class="detail-row">
        <span class="detail-icon">⏰</span>
        <span class="detail-text">{{ fitnessClass.time }}</span>
      </div>

      <!-- Capacity -->
      <div class="detail-row">
        <span class="detail-icon">👥</span>
        <span class="detail-text">
          {{ fitnessClass.capacity }} participants max
        </span>
      </div>
    </div>
  </article>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue';

// PROPS
const props = defineProps({
  fitnessClass: {
    type: Object,
    required: true,
    validator: (fitnessClass) => {
      return (
        fitnessClass.id &&
        fitnessClass.name &&
        fitnessClass.coach &&
        fitnessClass.date &&
        fitnessClass.time &&
        fitnessClass.capacity !== undefined
      );
    }
  }
});

//EMITS
const emit = defineEmits(['delete-class']);

//Methods 
const handleDelete = () => {
  //Confirmation Message
  if (confirm(`Delete "${props.fitnessClass.name}"?`)) {
    emit('delete-class', props.fitnessClass.id);
  }
};

//Long format Date 
const formatDate = (dateString) => {
  const options = {
    weekday: 'short',
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  };
  return new Date(dateString).toLocaleDateString('en-UK', options);
};
</script>

<style scoped>
.class-card {
  background: var(--palette-white);
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 12px var(--palette-shadow);
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  border: 2px solid transparent;
  border-left: 5px solid var(--palette-purple-mid);
}

.class-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 8px 20px var(--palette-shadow);
  border-color: var(--palette-purple-dark);
}

/* Card Header */
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  padding: 1.5rem;
  background: linear-gradient(135deg, var(--palette-purple-pale), var(--palette-off-white));
  border-bottom: 1px solid var(--palette-border);
}

.header-left {
  flex: 1;
}

.class-name {
  margin: 0 0 0.5rem 0;
  color: var(--palette-text-primary);
  font-size: 1.2rem;
}

.coach-name {
  margin: 0;
  color: var(--palette-text-secondary);
  font-size: 0.95rem;
}

/* Delete Button */
.btn-delete {
  width: 40px;
  height: 40px;
  border: 2px solid var(--palette-border);
  background: var(--palette-white);
  border-radius: 50%;
  font-size: 1.2rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.btn-delete:hover {
  background: var(--palette-error);
  border-color: var(--palette-error);
  transform: scale(1.1);
}

.btn-delete:active {
  transform: scale(0.95);
}

/* Card Content */
.card-body {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.detail-row {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  padding: 0.8rem;
  background: var(--palette-purple-pale);
  border-radius: 8px;
  transition: all 0.3s ease;
}

.detail-row:hover {
  background: var(--palette-purple-light);
}

.detail-icon {
  font-size: 1.2rem;
  width: 24px;
  text-align: center;
}

.detail-text {
  color: var(--palette-text-primary);
  font-size: 0.95rem;
  font-weight: 500;
}

/* Responsive Design */
@media (max-width: 480px) {
  .class-card {
    border-left-width: 3px;
  }

  .card-header {
    padding: 1rem;
  }

  .card-body {
    padding: 1rem;
    gap: 0.8rem;
  }

  .class-name {
    font-size: 1.1rem;
  }

  .detail-row {
    padding: 0.6rem;
  }

  .btn-delete {
    width: 36px;
    height: 36px;
    font-size: 1rem;
  }
}
</style> 