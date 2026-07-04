<template>
  <div class="cartItem">
    <div class="itemInfo">
      <h4 class="itemTitle">{{ item.title }}</h4>
      <p class="itemChef">{{ item.chef }}</p>
    </div>

    <div class="itemControls">
      <div class="quantityAdjuster">
        <button
          class="qtyBtn"
          @click="decreaseQuantity"
          :disabled="item.quantity <= 1"
        >
          −
        </button>
        <span class="qtyDisplay">{{ item.quantity }}</span>
        <button class="qtyBtn" @click="increaseQuantity">+</button>
      </div>

      <span class="unitPrice">
        R{{ item.price.toFixed(2) }}
      </span>

      <span class="lineTotal">
        R{{ (item.price * item.quantity).toFixed(2) }}
      </span>

      <button class="btnRemove" @click="handleRemove" title="Remove item">
        🗑️
      </button>
    </div>
  </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue';

// PROPS - Cart item data from parent component
const props = defineProps({
  item: {
    type: Object,
    required: true,
    validator: (item) => {
      return (
        item.id &&
        item.title &&
        item.price !== undefined &&
        item.quantity !== undefined
      );
    }
  }
});

// EMITS - Events sent back to parent
const emit = defineEmits(['updateQuantity', 'removeItem']);

// Increase quantity by 1
const increaseQuantity = () => {
  emit('updateQuantity', {
    itemId: props.item.id,
    newQuantity: props.item.quantity + 1
  });
};

// Decrease quantity by 1
const decreaseQuantity = () => {
  if (props.item.quantity > 1) {
    emit('updateQuantity', {
      itemId: props.item.id,
      newQuantity: props.item.quantity - 1
    });
  }
};

// Handle remove button click
const handleRemove = () => {
  emit('removeItem', props.item.id);
};
</script>

<style scoped>
/* --- Cart Items List Styling --- */
.cartItem {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 1.2rem;
  background-color: var(--offWhite);
  border-radius: 8px;
  border-left: 4px solid var(--luxuryGold);
  transition: all 0.3s ease;
}

.cartItem:hover {
  box-shadow: 0 2px 8px var(--shadow);
}

/* Item Typography Info */
.itemInfo {
  flex-grow: 1;
}

.itemTitle {
  margin: 0 0 0.3rem 0;
  font-size: 1rem;
  color: var(--darkBrown);
}

.itemChef {
  margin: 0;
  font-size: 0.85rem;
  color: var(--warmBrown);
  font-style: italic;
}

/* --- Controls & Adjustments --- */
.itemControls {
  display: flex;
  align-items: center;
  gap: 1rem;
}

/* Quantity Adjuster Input */
.quantityAdjuster {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  background-color: var(--cream);
  border-radius: 6px;
  padding: 0.3rem;
}

.qtyBtn {
  width: 28px;
  height: 28px;
  border: none;
  background-color: var(--luxuryGold);
  color: var(--darkBrown);
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
  transition: all 0.2s ease;
}

.qtyBtn:hover:not(:disabled) {
  background-color: var(--warmBrown);
  color: var(--cream);
}

.qtyBtn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.qtyDisplay {
  width: 20px;
  text-align: center;
  font-weight: 600;
  color: var(--darkBrown);
}

/* Pricing Indicators */
.unitPrice {
  font-size: 0.9rem;
  color: var(--warmBrown);
  white-space: nowrap;
}

.lineTotal {
  font-weight: bold;
  color: var(--darkBrown);
  min-width: 100px;
  text-align: right;
}

/* Remove Circle Button */
.btnRemove {
  width: 32px;
  height: 32px;
  border: 2px solid var(--warmBrown);
  background: transparent;
  color: var(--warmBrown);
  border-radius: 50%;
  cursor: pointer;
  font-size: 1rem;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btnRemove:hover {
  background-color: var(--warmBrown);
  color: var(--cream);
}

/* --- Mobile + Tablet Adaptability --- */
@media (max-width: 768px) {
  .cartItem {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.8rem;
  }

  .itemControls {
    width: 100%;
    justify-content: space-between;
  }

  .unitPrice,
  .lineTotal {
    font-size: 0.9rem;
  }
}
</style>