<template>
  <div 
    class="card" 
    :class="{ 'card--sold-out': !course.availability }"
  >
    <div class="cardImageWrapper">
      <img :src="course.image" :alt="course.title" class="cardImage" />

      <div v-if="!course.availability" class="soldOutOverlay">
        <span class="soldOutText">SOLD OUT</span>
      </div>

      <span class="levelBadge" :class="`level-${course.level.toLowerCase()}`">
        {{ course.level }}
      </span>
    </div>

    <div class="card-content">
      <h3 class="card-title">{{ course.title }}</h3>

      <p class="card-chef">{{ course.chef }}</p>

      <p class="card-description">{{ course.description }}</p>

      <div class="cardFooter">
        <span class="price">R{{ course.price.toFixed(2) }}</span>
      </div>

      <button
        v-if="!inCart"
        class="btn-add"
        :disabled="course.availability === false"
        @click="handleAddToCart"
      >
        🛒 Add to Cart
      </button>

      <button v-else class="btn-remove" @click="handleRemove">
        ✕ Remove
      </button>
    </div>
  </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue';

// PROPS - Data from parent component
const props = defineProps({
  course: {
    type: Object,
    required: true,
    // Object validation for robustness
    validator: (course) => {
      return (
        course.id &&
        course.title &&
        course.price !== undefined &&
        course.availability !== undefined
      );
    }
  },
  inCart: {
    type: Boolean,
    default: false
  }
});

// EMITS - Events sent to parent
const emit = defineEmits(['addToCart', 'removeFromCart']);

const handleAddToCart = () => {
  // Send course data back to parent
  emit('addToCart', props.course);
};

const handleRemove = () => {
  // Send course ID back to parent
  emit('removeFromCart', props.course.id);
};
</script>

<style scoped>
/* --- Grid/Course Cards --- */
.card {
  background-color: var(--offWhite);
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 12px var(--shadow);
  
  /* transition for hover effects */
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  
  /* Flexbox for vertical stacking */
  display: flex;
  flex-direction: column;
  height: 100%;
  border: 2px solid transparent;
}

/**
 * Hover effect on course cards
 */
.card:hover:not(.card--sold-out) {
  transform: translateY(-8px);
  box-shadow: 0 8px 20px var(--shadow);
  border-color: var(--luxuryGold);
}

.card--sold-out {
  opacity: 0.7;
}

/* Course Images */
.cardImageWrapper {
  position: relative;
  overflow: hidden;
  height: 200px;
  background: linear-gradient(to bottom, var(--softGold), var(--cream));
}

.cardImage {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

/**
 * Zoom Hover Effects: for non-distracting visual interest
 */
.card:hover .cardImage:not(.card--sold-out .cardImage) {
  transform: scale(1.05);
}

/* Difficulty Badge */
.levelBadge {
  position: absolute;
  top: 10px;
  right: 10px;
  padding: 0.4rem 0.8rem;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.level-beginner {
  background-color: var(--softGold);
  color: var(--darkBrown);
}

.level-intermediate {
  background-color: var(--luxuryGold);
  color: var(--darkBrown);
}

.level-advanced {
  background-color: var(--warmBrown);
  color: var(--cream);
}

/* Sold-Out Overlay */
.soldOutOverlay {
  position: absolute;
  inset: 0; /* top: 0, right: 0, bottom: 0, left: 0 */
  background-color: rgba(0, 0, 0, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
}

.soldOutText {
  background-color: var(--lightBrown);
  color: black;
  padding: 0.8rem 1.5rem;
  border-radius: 4px;
  font-weight: bold;
  letter-spacing: 2px;
}

/* Course card Content */
.card-content {
  padding: 1.5rem;
  flex-grow: 1; /* Takes remaining space */
  display: flex;
  flex-direction: column;
}

.card-title {
  font-size: 1.3rem;
  margin: 0 0 0.5rem 0;
  color: var(--darkBrown);
  line-height: 1.3;
}

.card-chef {
  color: var(--warmBrown);
  font-size: 0.9rem;
  margin: 0 0 0.8rem 0;
  font-style: italic;
}

.card-description {
  color: var(--warmBrown);
  font-size: 0.95rem;
  margin: 0 0 1rem 0;
  line-height: 1.5;
  flex-grow: 1;
}

/* Footer, Price & Wishlist Button */
.cardFooter {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 1rem;
  border-top: 1px solid var(--softGold);
  margin-top: auto; /* Pushes to bottom */
  margin-bottom: 1rem;
}

.price {
  font-size: 1.5rem;
  font-weight: bold;
  color: var(--luxuryGold);
}

/* Action Buttons */
.btn-add,
.btn-remove {
  width: 100%;
  padding: 0.9rem;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 0.95rem;
}

.btn-add {
  background-color: var(--darkBrown);
  color: var(--cream);
}

.btn-add:hover:not(:disabled) {
  background-color: var(--warmBrown);
  transform: translateY(-2px);
}

.btn-add:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-remove {
  background-color: var(--warmBrown);
  color: var(--cream);
}

.btn-remove:hover {
  opacity: 0.9;
  transform: translateY(-2px);
}

/* Responsive Design — Mobile Adaptability */
@media (max-width: 480px) {
  .card-content {
    padding: 1rem;
  }

  .card-title {
    font-size: 1.1rem;
  }

  .price {
    font-size: 1.3rem;
  }

  .cardImageWrapper {
    height: 160px;
  }
}
</style>