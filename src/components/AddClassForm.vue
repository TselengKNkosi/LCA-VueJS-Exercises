<template>
  <div class="form-card">
    <h3 class="form-title">➕ Add New Class</h3>

    <!-- Form -->
    <form @submit.prevent="handleSubmit" class="add-class-form">
      <!-- Class Name Input -->
      <div class="form-group">
        <label for="class-name" class="form-label">Class Name *</label>
        <input
          id="class-name"
          v-model.trim="formData.name"
          type="text"
          placeholder="e.g., Power Yoga, Pilates, Spinning"
          class="form-input"
          :class="{ 'form-input--error': errors.name }"
          @blur="validateName"
          required
          aria-label="Class name"
        />
        <span v-if="errors.name" class="error-message">{{ errors.name }}</span>
      </div>

      <!-- Coach Name Input -->
      <div class="form-group">
        <label for="coach-name" class="form-label">Coach Name *</label>
        <input
          id="coach-name"
          v-model.trim="formData.coach"
          type="text"
          placeholder="e.g., Sarah Johnson"
          class="form-input"
          :class="{ 'form-input--error': errors.coach }"
          @blur="validateCoach"
          required
          aria-label="Coach name"
        />
        <span v-if="errors.coach" class="error-message">{{ errors.coach }}</span>
      </div>

      <!-- Date Input -->
      <div class="form-group">
        <label for="class-date" class="form-label">Date *</label>
        <input
          id="class-date"
          v-model="formData.date"
          type="date"
          class="form-input"
          :class="{ 'form-input--error': errors.date }"
          @blur="validateDate"
          required
          aria-label="Class date"
        />
        <span v-if="errors.date" class="error-message">{{ errors.date }}</span>
      </div>

      <!-- Time Input -->
      <div class="form-group">
        <label for="class-time" class="form-label">Time *</label>
        <input
          id="class-time"
          v-model="formData.time"
          type="time"
          class="form-input"
          :class="{ 'form-input--error': errors.time }"
          @blur="validateTime"
          required
          aria-label="Class time"
        />
        <span v-if="errors.time" class="error-message">{{ errors.time }}</span>
      </div>

      <!-- Capacity Input -->
      <div class="form-group">
        <label for="capacity" class="form-label">Capacity *</label>
        <input
          id="capacity"
          v-model.number="formData.capacity"
          type="number"
          min="1"
          max="100"
          placeholder="Max participants"
          class="form-input"
          :class="{ 'form-input--error': errors.capacity }"
          @blur="validateCapacity"
          required
          aria-label="Class capacity"
        />
        <span v-if="errors.capacity" class="error-message">
          {{ errors.capacity }}
        </span>
      </div>

      <!-- Submit Button -->
      <button
        type="submit"
        class="btn-submit"
        :disabled="isSubmitting || !isFormValid"
      >
        {{ isSubmitting ? '⏳ Adding...' : '✓ Add Class' }}
      </button>

      <!-- Form Status Message -->
      <transition name="fade">
        <div v-if="successMessage" class="success-message">
          ✓ {{ successMessage }}
        </div>
      </transition>
    </form>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const formData = ref({
  name: '',
  coach: '',
  date: '',
  time: '',
  capacity: null
});

//Tracking validation errors per field
const errors = ref({
  name: '',
  coach: '',
  date: '',
  time: '',
  capacity: ''
});

const isSubmitting = ref(false);
const successMessage = ref('');

// EMIT
const emit = defineEmits(['add-class']);

//Computed Properties
const isFormValid = computed(() => {
  return (
    formData.value.name.trim().length > 0 &&
    formData.value.coach.trim().length > 0 &&
    formData.value.date !== '' &&
    formData.value.time !== '' &&
    formData.value.capacity > 0 &&
    Object.values(errors.value).every(error => error === '')
  );
});

// Validation Methods
const validateName = () => {
  const name = formData.value.name.trim();

  if (!name) {
    errors.value.name = 'Class name is required';
  } else if (name.length < 3) {
    errors.value.name = 'Class name must be at least 3 characters';
  } else {
    errors.value.name = '';
  }
};

const validateCoach = () => {
  const coach = formData.value.coach.trim();

  if (!coach) {
    errors.value.coach = 'Coach name is required';
  } else if (coach.length < 2) {
    errors.value.coach = 'Coach name must be at least 2 characters';
  } else {
    errors.value.coach = '';
  }
};

const validateDate = () => {
  if (!formData.value.date) {
    errors.value.date = 'Date is required';
  } else {
    errors.value.date = '';
  }
};

const validateTime = () => {
  if (!formData.value.time) {
    errors.value.time = 'Time is required';
  } else {
    errors.value.time = '';
  }
};


const validateCapacity = () => {
  const capacity = formData.value.capacity;

  if (!capacity) {
    errors.value.capacity = 'Capacity is required';
  } else if (capacity < 1) {
    errors.value.capacity = 'Capacity must be at least 1';
  } else if (capacity > 100) {
    errors.value.capacity = 'Capacity cannot exceed 100';
  } else {
    errors.value.capacity = '';
  }
};


const validateAllFields = () => {
  validateName();
  validateCoach();
  validateDate();
  validateTime();
  validateCapacity();

  // Return true if no errors exist
  return Object.values(errors.value).every(error => error === '');
};

// Form Submission Logic 
const handleSubmit = async () => {
  //Validation
  if (!validateAllFields()) {
    console.warn('Form validation failed', errors.value);
    return;
  }

  isSubmitting.value = true;

  try {
    emit('add-class', {
      name: formData.value.name.trim(),
      coach: formData.value.coach.trim(),
      date: formData.value.date,
      time: formData.value.time,
      capacity: parseInt(formData.value.capacity)
    });

    resetForm();

    //success message that dissappears after 3 sec
    successMessage.value = 'Class added successfully!';
    setTimeout(() => {
      successMessage.value = '';
    }, 3000);
  } catch (error) {
    
    //error handling
    console.error('Error submitting form:', error);
    errors.value.submit = 'Failed to add class. Please try again.';
  } finally {
    isSubmitting.value = false;
  }
};

//form reset
const resetForm = () => {
  formData.value = {
    name: '',
    coach: '',
    date: '',
    time: '',
    capacity: null
  };

  errors.value = {
    name: '',
    coach: '',
    date: '',
    time: '',
    capacity: ''
  };
};
</script>

<style scoped>
.form-card {
  background: var(--palette-white);
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 4px 12px var(--palette-shadow);
  border: 2px solid var(--palette-purple-light);
}

.form-title {
  margin: 0 0 1.5rem 0;
  color: var(--palette-text-primary);
  font-size: 1.3rem;
}

.add-class-form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

/* Form Input + Label */
.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-label {
  font-weight: 600;
  color: var(--palette-text-primary);
  font-size: 0.95rem;
}

/* Form Inputs */
.form-input {
  padding: 0.9rem 1rem;
  border: 2px solid var(--palette-border);
  border-radius: 8px;
  font-family: var(--font-body);
  font-size: 1rem;
  color: var(--palette-text-primary);
  background: var(--palette-white);
  transition: all 0.3s ease;
}

.form-input:focus {
  outline: none;
  border-color: var(--palette-purple-mid);
  box-shadow: 0 0 0 3px rgba(155, 139, 180, 0.1);
  background: var(--palette-pale-purple);
}

.form-input--error {
  border-color: var(--palette-error);
  background: rgba(232, 161, 161, 0.05);
}

.form-input--error:focus {
  box-shadow: 0 0 0 3px rgba(232, 161, 161, 0.15);
  border-color: var(--palette-error);
}

.form-input::placeholder {
  color: var(--palette-text-secondary);
}

/* Date/Time input */
input[type='date'],
input[type='time'] {
  cursor: pointer;
}

.error-message {
  font-size: 0.85rem;
  color: var(--palette-error);
  font-weight: 500;
  animation: slideDown 0.3s ease;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-5px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
 
.success-message {
  padding: 1rem;
  background: var(--palette-purple-pale);
  border-left: 4px solid var(--palette-success);
  border-radius: 6px;
  color: var(--palette-success);
  font-weight: 500;
  margin-top: 1rem;
}

/* Submit Button */
.btn-submit {
  padding: 1rem;
  background: linear-gradient(
    135deg,
    var(--palette-purple-dark),
    var(--palette-purple-mid)
  );
  color: var(--palette-white);
  border: none;
  border-radius: 8px;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-top: 1rem;
}

.btn-submit:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px var(--palette-shadow);
}

.btn-submit:active:not(:disabled) {
  transform: translateY(0);
}

.btn-submit:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  background: var(--palette-purple-light);
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

@media (max-width: 768px) {
  .form-card {
    padding: 1.5rem;
  }

  .form-title {
    font-size: 1.1rem;
  }

  .add-class-form {
    gap: 1rem;
  }

  .form-group {
    gap: 0.4rem;
  }
}
</style>