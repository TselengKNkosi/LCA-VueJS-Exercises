<template>
  <article
    class="property-card"
    :class="{
      'property-card--unavailable': !property.available,
      'property-card--featured': property.featured,
      'property-card--bookmarked': isBookmarked
    }">
    <!-- Featured Badge -->
    <div v-if="property.featured" class="featured-badge">
      ⭐ Featured
    </div>

    <!-- Unavailable Overlay -->
    <div v-if="!property.available" class="unavailable-overlay">
      <span class="unavailable-text">Not Available</span>
    </div>

    <!-- Image Section -->
    <div class="image-container">
      <img
        :src="property.image"
        :alt="property.title"
        class="property-image"
      />
      <div class="image-overlay"></div>

      <!-- Bookmark Button (Floating) -->
      <button
        class="btn-bookmark"
        :class="{ 'btn-bookmark--active': isBookmarked }"
        @click="handleBookmark"
        :title="isBookmarked ? 'Remove bookmark' : 'Add bookmark'"
        aria-label="Toggle bookmark"
      >
        {{ isBookmarked ? '❤️' : '🤍' }}
      </button>
    </div>

    <!-- Property Card Content -->
    <div class="card-content">
      <!-- Title -->
      <h3 class="property-title">{{ property.title }}</h3>

      <!-- Location & Type -->
      <div class="property-meta">
        <span class="meta-item">📍 {{ property.location }}</span>
        <span class="meta-item">🏠 {{ property.type }}</span>
      </div>

      <!-- Bedrooms & Bathrooms -->
      <div class="property-specs">
        <div class="spec-item">
          <span class="spec-icon">🛏️</span>
          <span class="spec-text">{{ property.bedrooms }} Bed{{ property.bedrooms !== 1 ? 's' : '' }}</span>
        </div>
        <div class="spec-item">
          <span class="spec-icon">🚿</span>
          <span class="spec-text">{{ property.bathrooms }} Bath{{ property.bathrooms !== 1 ? 's' : '' }}</span>
        </div>
      </div>

      <!-- Price -->
      <div class="price-section">
        <span class="price-currency">R</span>
        <span class="price-amount">{{ property.price.toLocaleString() }}</span>
        <span class="price-period">/month</span>
      </div>

      <!-- Action Buttons -->
      <div class="card-actions">
        <button
          class="btn-secondary"
          @click="handleContact"
          :disabled="!property.available"
        >Contact Agent
        </button>
      </div>
    </div>
  </article>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue';

// PROPS
const props = defineProps({
  property: {
    type: Object,
    required: true,
    validator: (property) => {
      // Ensure required fields exist
      return (
        property.id &&
        property.title &&
        property.price !== undefined &&
        property.available !== undefined
      );
    }
  },
  isBookmarked: {
    type: Boolean,
    required: true
  }
});

// EMITS
const emit = defineEmits(['toggle-bookmark']);

// --- Methods

//handleBookmark Button
const handleBookmark = () => {
  emit('toggle-bookmark', props.property.id);
};

//handleContact Button 
const handleContact = () => {
  console.log(`User wants to contact about: ${props.property.title}`);
};
</script>

<style scoped>
/* Property Card */
.property-card {
  background: var(--white);
  border-radius: 12px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  height: 100%;
  box-shadow: 0 4px 12px var(--shadow);
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  position: relative;
  border: 2px solid transparent;
}

.property-card:hover:not(.property-card--unavailable) {
  transform: translateY(-8px);
  box-shadow: 0 12px 24px var(--shadow);
  border-color: var(--forest-light);
}

/* Featured cards (stand-out) */
.property-card--featured {
  border-color: var(--accent);
}

/* Unavailable state */
.property-card--unavailable {
  opacity: 0.7;
  pointer-events: none;
}

.property-card--unavailable:hover {
  transform: none;
  box-shadow: 0 4px 12px var(--shadow);
}

/* Bookmarked state */
.property-card--bookmarked {
  border-color: var(--accent);
  background: linear-gradient(135deg, var(--white), rgba(201, 124, 92, 0.02));
}

/* Featured badge */
.featured-badge {
  position: absolute;
  top: 12px;
  left: 12px;
  background-color: var(--accent);
  color: var(--white);
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 600;
  z-index: 10;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}

/* Unavailble Property Overlay */
.unavailable-overlay {
  position: absolute;
  inset: 0;
  background-color: rgba(26, 58, 42, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 20;
}

.unavailable-text {
  background-color: var(--error);
  color: var(--white);
  padding: 0.8rem 1.5rem;
  border-radius: 8px;
  font-weight: bold;
  font-size: 1rem;
  letter-spacing: 1px;
  box-shadow: 0 4px 12px rgba(217, 83, 79, 0.3);
}

/* Image Section */
.image-container {
  position: relative;
  height: 240px;
  overflow: hidden;
  background-color: var(--border);
}

.property-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.property-card:hover:not(.property-card--unavailable) .property-image {
  transform: scale(1.08);
}

.image-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, transparent, rgba(26, 58, 42, 0.3));
  pointer-events: none;
}

/* Floating Bookmark Button */
.btn-bookmark {
  position: absolute;
  bottom: 12px;
  right: 12px;
  width: 50px;
  height: 50px;
  border: 2px solid var(--white);
  background: rgba(255, 255, 255, 0.9);
  border-radius: 50%;
  font-size: 1.5rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
  z-index: 10;
  backdrop-filter: blur(4px);
}

.btn-bookmark:hover {
  transform: scale(1.15);
  background: var(--white);
  border-color: var(--accent);
}

.btn-bookmark--active {
  background: var(--accent);
  border-color: var(--accent);
  animation: bookmark-pulse 0.6s ease;
}

@keyframes bookmark-pulse {
  0% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.2);
  }
  100% {
    transform: scale(1);
  }
}

/* Card COntent */
.card-content {
  padding: 1.5rem;
  flex-grow: 1;
  display: flex;
  flex-direction: column;
}

.property-title {
  font-size: 1.3rem;
  margin: 0 0 0.8rem 0;
  color: var(--text-dark);
  line-height: 1.3;
}

/* Property meta Information */
.property-meta {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin-bottom: 1rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid var(--border);
}

.meta-item {
  font-size: 0.9rem;
  color: var(--text-light);
}

/* Property Specifications */
.property-specs {
  display: flex;
  gap: 1.5rem;
  margin-bottom: 1.5rem;
  padding: 1rem;
  background-color: var(--off-white);
  border-radius: 8px;
}

.spec-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.spec-icon {
  font-size: 1.2rem;
}

.spec-text {
  font-size: 0.9rem;
  color: var(--text-dark);
  font-weight: 500;
}

/* Price Display */
.price-section {
  display: flex;
  align-items: baseline;
  gap: 0.4rem;
  margin-bottom: 1.5rem;
  padding: 1rem 0;
  border-top: 2px solid var(--border);
  border-bottom: 2px solid var(--border);
}

.price-currency {
  font-size: 1.1rem;
  font-weight: bold;
  color: var(--forest-mid);
}

.price-amount {
  font-size: 2rem;
  font-weight: bold;
  color: var(--text-dark);
}

.price-period {
  font-size: 0.9rem;
  color: var(--text-light);
  margin-left: auto;
}

/* Action Buttons */
.card-actions {
  display: flex;
  gap: 1rem;
  margin-top: auto;
}

.btn-secondary {
  flex: 1;
  padding: 0.8rem 1.2rem;
  background-color: var(--forest-mid);
  color: var(--off-white);
  border: none;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: var(--font-body);
}

.btn-secondary:hover:not(:disabled) {
  background-color: var(--forest-dark);
  transform: translateY(-2px);
  box-shadow: 0 6px 12px var(--shadow);
}

.btn-secondary:active:not(:disabled) {
  transform: translateY(0);
}

.btn-secondary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* Responsive Design - Mobile Screens  */
@media (max-width: 480px) {
  .card-content {
    padding: 1.2rem;
  }

  .property-title {
    font-size: 1.1rem;
  }

  .price-amount {
    font-size: 1.5rem;
  }

  .property-specs {
    gap: 1rem;
    padding: 0.8rem;
  }

  .image-container {
    height: 180px;
  }
}
</style>