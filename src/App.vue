<template>
  <!-- Header Section-->
  <header class="header">
    <div class="container">
      <div class="header-content">
        <h1 class="brand"> FlexZone Fitness</h1>
        <p class="header-subtitle">Manage your class schedule</p>
      </div>

      <!-- Stats -->
      <div class="header-stats">
        <stat-badge icon="📅" label="Classes" :value="classCount" />
        <stat-badge
          v-if="nextUpcomingClass"
          icon="⏱️"
          label="Next Class"
          :value="formatNextClass"
        />
      </div>
    </div>
  </header>

  <!-- Main Page COntent -->
  <main class="main-content">
    <div class="container">
      <!-- Two Column Layout: Form + Schedule -->
      <div class="layout-grid">
        <!-- Left: Add Class Form -->
        <section class="form-section">
          <AddClassForm @add-class="handleAddClass" />
        </section>

        <!-- Right: Schedule Display -->
        <section class="schedule-section">
          <!-- Empty State -->
          <div v-if="classes.length === 0" class="empty-state">
            <div class="empty-icon">🏋️</div>
            <h3>No Classes Scheduled</h3>
            <p>
              Add your first fitness class using the form on the left to get
              started.
            </p>
          </div>

          <!-- Classes List -->
          <div v-else class="classes-list">
            <h2 class="schedule-title">📋 Scheduled Classes</h2>
            <div class="classes-container">
              <ClassCard
                v-for="fitnessClass in sortedClasses"
                :key="fitnessClass.id"
                :fitness-class="fitnessClass"
                @delete-class="handleDeleteClass"
              />
            </div>
          </div>
        </section>
      </div>
    </div>
  </main>

  <!-- Footer -->
  <footer class="footer">
    <p>&copy; 2026 FlexZone Fitness. All rights reserved.</p>
  </footer>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue';
import ClassCard from './components/ClassCard.vue';
import AddClassForm from './components/AddClassForm.vue';

// Stretch Goal: local Storage Persistence
onMounted(() => {
  const stored = localStorage.getItem('flexzone-classes');
  if (stored) {
    try {
      const parsed = JSON.parse(stored);
      classes.value = parsed;
      
      // Find highest ID for next generation
      if (parsed.length > 0) {
        nextId = Math.max(...parsed.map(c => c.id)) + 1;
      }
    } catch (error) {
      console.error('Failed to load classes:', error);
    }
  }
});

watch(
  classes,
  (newClasses) => {
    localStorage.setItem('flexzone-classes', JSON.stringify(newClasses));
  },
  { deep: true }
);

// Reactive State
const classes = ref([
  {
    id: 1,
    name: 'Power Yoga',
    coach: 'Sarah Johnson',
    date: '2026-07-14',
    time: '09:00',
    capacity: 20,
    createdAt: Date.now() - 86400000 // Yesterday
  },
  {
    id: 2,
    name: 'Pilates Core',
    coach: 'Mike Chen',
    date: '2026-07-15',
    time: '10:30',
    capacity: 15,
    createdAt: Date.now() - 43200000 // 12 hours ago
  }
]);

let nextId = 3;

// Computed Propeties 
const classCount = computed(() => classes.value.length);

const sortedClasses = computed(() => {
  return [...classes.value].sort((a, b) => {
    // First sort by date
    const dateCompare = new Date(a.date) - new Date(b.date);
    if (dateCompare !== 0) return dateCompare;

    // If same date, sort by time
    return a.time.localeCompare(b.time);
  });
});

const nextUpcomingClass = computed(() => {
  return sortedClasses.value[0] || null;
});

const formatNextClass = computed(() => {
  if (!nextUpcomingClass.value) return '';
  const cls = nextUpcomingClass.value;
  return `${cls.name} at ${cls.time}`;
});

// Methods
const handleAddClass = (formData) => {
  const newClass = {
    id: nextId++,
    ...formData,
    createdAt: Date.now()
  };
  classes.value.unshift(newClass);
};

const handleDeleteClass = (classId) => {
  const index = classes.value.findIndex(cls => cls.id === classId);

  if (index > -1) {
    classes.value.splice(index, 1);
  }
};
</script>

<style scoped>
/* Header */
.header {
  background: linear-gradient(135deg, var(--palette-purple-dark), var(--palette-purple-mid));
  padding: 3rem 0;
  box-shadow: 0 4px 12px var(--palette-shadow);
}

.header-content {
  margin-bottom: 2rem;
}

.brand {
  color: var(--palette-white);
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
}

.header-subtitle {
  color: var(--palette-text-secondary);
  font-size: 1.1rem;
}

.header-stats {
  display: flex;
  gap: 1.5rem;
  flex-wrap: wrap;
}

/* Main Contnt + Layout*/
.main-content {
  padding: 3rem 0;
  min-height: calc(100vh - 300px);
}

.layout-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2.5rem;
  align-items: start;
}

.form-section {
  position: sticky;
  top: 2rem;
}


/* Schedule Section */
.schedule-title {
  margin-bottom: 1.5rem;
  padding-bottom: 1rem;
  border-bottom: 2px solid var(--palette-purple-light);
}

.classes-container {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

/* Empty/No Match State */
.empty-state {
  background: var(--palette-white);
  padding: 3rem 2rem;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 2px 8px var(--palette-shadow);
}

.empty-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
  opacity: 0.8;
}

.empty-state h3 {
  margin-bottom: 0.8rem;
  color: var(--palette-text-primary);
}

.empty-state p {
  color: var(--palette-text-secondary);
  font-size: 1rem;
}

/* Footer */
.footer {
  background-color: var(--palette-purple-dark);
  color: var(--palette-white);
  text-align: center;
  padding: 2rem;
  margin-top: 4rem;
}

/* Responsive Design */
@media (max-width: 1024px) {
  .layout-grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .form-section {
    position: static;
  }
}

@media (max-width: 768px) {
  .header {
    padding: 2rem 0;
  }

  .brand {
    font-size: 2rem;
  }

  .header-stats {
    gap: 1rem;
  }

  .layout-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
}
</style>