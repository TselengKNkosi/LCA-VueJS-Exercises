<template>
  <div class="summaryContainer">
    <h3 class="summaryTitle">Order Summary</h3>

    <div class="summaryRow">
      <span class="summaryLabel">Subtotal:</span>
      <span class="summaryValue">R{{ subtotal.toFixed(2) }}</span>
    </div>

    <div class="summaryRow">
      <span class="summaryLabel">
        Tax ({{ (taxRate * 100).toFixed(0) }}%):
      </span>
      <span class="summaryValue">R{{ taxAmount.toFixed(2) }}</span>
    </div>

    <div class="summaryDivider"></div>

    <div class="summaryRow total">
      <span class="summaryLabel">Total:</span>
      <span class="summaryValue totalValue">
        R{{ grandTotal.toFixed(2) }}
      </span>
    </div>

    <button class="btn-checkout" @click="handleCheckout">
      Proceed to Checkout
    </button>

    <p class="checkoutInfo">
      This is a prototype. Payment processing not yet implemented.
    </p>
  </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue';

// PROPS - Pricing data passed down from parent component
const props = defineProps({
  subtotal: {
    type: Number,
    required: true
  },
  taxAmount: {
    type: Number,
    required: true
  },
  grandTotal: {
    type: Number,
    required: true
  },
  taxRate: {
    type: Number,
    required: true
  }
});

// EMITS - Custom events sent to parent component
const emit = defineEmits(['clearCart']);

// Handle checkout button simulation
const handleCheckout = () => {
  alert(
    `Total: R${props.grandTotal.toFixed(2)}\n\nThis is a prototype. Payment integration coming soon!`
  );
};
</script>

<style scoped>
/* --- Summary Card Panels --- */
.summaryContainer {
  background-color: var(--offWhite);
  border: 2px solid var(--luxuryGold);
  border-radius: 8px;
  padding: 1.5rem;
  margin-top: 1.5rem;
}

.summaryTitle {
  margin: 0 0 1.5rem 0;
  font-size: 1.2rem;
  color: var(--darkBrown);
  border-bottom: 1px solid var(--softGold);
  padding-bottom: 1rem;
}

/* --- Summary Details Layout --- */
.summaryRow {
  display: flex;
  justify-content: space-between;
  margin-bottom: 1rem;
}

.summaryLabel {
  color: var(--warmBrown);
  font-weight: 500;
}

.summaryValue {
  font-weight: bold;
  color: var(--darkBrown);
}

/* Total Emphasis Row */
.summaryRow.total {
  font-size: 1.2rem;
  padding: 0.8rem 0;
  border-top: 1px solid var(--softGold);
}

.summaryRow.total .summaryLabel {
  color: var(--darkBrown);
}

.totalValue {
  color: var(--luxuryGold);
  font-size: 1.3rem;
}

/* Section Line Breaks */
.summaryDivider {
  height: 1px;
  background-color: var(--softGold);
  margin: 1rem 0;
}

/* --- Interactive Elements --- */
.btn-checkout {
  width: 100%;
  padding: 1rem;
  background: linear-gradient(
    135deg,
    var(--darkBrown),
    var(--warmBrown)
  );
  color: var(--cream);
  border: none;
  border-radius: 8px;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-top: 1rem;
}

.btn-checkout:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px var(--shadow);
}

.btn-checkout:active {
  transform: translateY(0);
}

.checkoutInfo {
  text-align: center;
  font-size: 0.85rem;
  color: var(--warmBrown);
  margin-top: 1rem;
  margin-bottom: 0;
  font-style: italic;
}

/* --- Mobile + Tablet Adaptability --- */
@media (max-width: 768px) {
  .summaryContainer {
    margin-top: 1rem;
  }

  .summaryRow {
    font-size: 0.95rem;
  }

  .summaryRow.total {
    font-size: 1.1rem;
  }

  .totalValue {
    font-size: 1.2rem;
  }
}
</style>