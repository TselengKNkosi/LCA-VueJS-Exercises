<template>
  <div 
    class="card"
    :class="{ 'card--sold-out': !course.availability }"
  >
    <!-- Images -->
    <div class="cardImageWrapper">
      <img 
        :src="course.image" 
        :alt="course.title"
        class="cardImage"
      />
      
      <!-- Sold Out overlay -->
      <div v-if="!course.availability" class="soldOutOverlay">
        <span class="soldOutText">SOLD OUT</span>
      </div>

      <!-- Difficulty Level Badge -->
      <span class="levelBadge" :class="`level-${course.level.toLowerCase()}`">
        {{ course.level }}
      </span>
    </div>

    <!-- Card Content -->
    <div class="card-content">
      <h3 class="card-title">{{ course.title }}</h3>
      
      <p class="card-chef">{{ course.chef }}</p>
      
      <p class="card-description">{{ course.description }}</p>

      <!-- Price & Action -->
      <div class="cardFooter">
        <span class="price">R{{ course.price.toFixed(2) }}</span>
        
        <button 
          class="btn-wishlist"
          :class="{ 'btn-wishlist--active': isSaved }"
          @click="handleWishlistClick"
          :disabled="course.availibility == false"
          :title="isSaved ? 'Remove from wishlist' : 'Add to wishlist'"
        >
          {{ isSaved ? '❤️' : '🤍' }}
        </button>
      </div>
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
      return course.id && course.title && course.price !== undefined;
    }
  },
  isSaved: {
    type: Boolean,
    required: true
  }
});

// EMITS - Events sent to parent
const emit = defineEmits(['toggleWishlist']);

const handleWishlistClick = () => {
  // Send course ID back to parent
  emit('toggleWishlist', props.course.id);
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
}

/**
 * Hover effect on course cards
 */
.card:hover:not(.card--sold-out) {
  transform: translateY(-8px);
  box-shadow: 0 8px 20px var(--shadow);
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

/* Difficulty Badge*/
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

/* Course card Content*/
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
}

/*  Footer, Price & Wishlist Button */
.cardFooter {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 1rem;
  border-top: 1px solid var(--softGold);
  margin-top: auto; /* Pushes to bottom */
}

.price {
  font-size: 1.5rem;
  font-weight: bold;
  color: var(--luxuryGold);
}

.btn-wishlist {
  background: none;
  border: 2px solid var(--luxuryGold);
  width: 44px;
  height: 44px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
}

/* Default state - empty heart*/
.btn-wishlist {
  background-color: transparent;
}

.btn-wishlist:hover:not(:disabled) {
  background-color: var(--softGold);
  transform: scale(1.1);
}

/* Active state - filled heart */
.btn-wishlist--active {
  background-color: var(--luxuryGold);
  border-color: var(--darkBrown);
}

.btn-wishlist:disabled {
  opacity: 0.5;
  cursor: not-allowed;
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