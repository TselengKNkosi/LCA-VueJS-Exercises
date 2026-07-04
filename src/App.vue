<template>
  <header class="header">
    <div class="headerContent">
      <h1>Cooking Masterclass Store</h1>
      <p class="subtitle">Purchase expert-led culinary courses</p>
    </div>
  </header>

  <main class="container">
    <div class="checkoutGrid">
      <section class="catalogSection">
        <h2>Available Courses</h2>
        <p class="sectionSubtitle">
          Browse and add courses to your cart
        </p>

        <div class="coursesGrid">
          <CourseCard
            v-for="course in course"
            :key="course.id"
            :course="course"
            :in-cart="isInCart(course.id)"
            @add-to-cart="addToCart"
            @remove-from-cart="removeFromCart"
          />
        </div>
      </section>

      <section class="cartSection">
        <div class="cartHeader">
          <h2>Your Cart</h2>
          <span v-if="cartItems.length > 0" class="cartCount">
            {{ cartItems.length }} item{{ cartItems.length !== 1 ? 's' : '' }}
          </span>
        </div>

        <div v-if="cartItems.length === 0" class="emptyCart">
          <div class="emptyIcon">🥚</div>
          <p>Your cart is empty</p>
          <p class="emptySubtitle">Add courses to get started!</p>
        </div>

        <div v-else class="cartItemsList">
          <CartItem
            v-for="item in cartItems"
            :key="item.id"
            :item="item"
            @update-quantity="updateQuantity"
            @remove-item="removeItemFromCart"
          />
        </div>

        <CartSummary
          v-if="cartItems.length > 0"
          :subtotal="subtotal"
          :tax-amount="taxAmount"
          :grand-total="grandTotal"
          :tax-rate="TAX_RATE"
          @clear-cart="clearCart"
        />

        <button
          v-if="cartItems.length > 0"
          class="btn-clear-cart"
          @click="clearCart"
        >
          Clear Cart
        </button>
      </section>
    </div>
  </main>

  <footer class="footer">
    <p>&copy; 2026 Cooking Masterclass. All rights reserved.</p>
  </footer>
</template>

<script setup>
import { ref, computed } from 'vue';
import CourseCard from './components/CourseCard.vue';
import CartItem from './components/CartItem.vue';
import CartSummary from './components/CartSummary.vue';

//** --- Constants Configuration --- */
const TAX_RATE = 0.15;

//** Courses Object — to hold all the courses to be displayed */
const course = ref([
  {
    id: 1,
    title: "Mastering French Pastry",
    chef: "Chef Marie Dupont",
    price: 799.99,
    level: "Intermediate",
    image: "https://i.pinimg.com/736x/31/da/4e/31da4ebb5787c15574ac9ef4772c888a.jpg",
    availability: true,
    description: "Learn the art of French Patisserie"
  },
  {
    id: 2,
    title: "Asian Fusion Cooking",
    chef: "Chef Thomas Cheng",
    price: 599.99,
    level: "Beginner",
    image: "https://i.pinimg.com/736x/44/7a/c4/447ac4b7068694c432f1b259d324b63a.jpg",
    availability: true,
    description: "Blending Asian techniques and flavours in your favorite global dishes"
  },
  {
    id: 3,
    title: "5-Star Seafood Cooking",
    chef: "Chef Michael Corkley",
    price: 999.99,
    level: "Advanced",
    image: "https://i.pinimg.com/736x/3c/d4/ee/3cd4ee5acad3a07d1a1419b3ebc11f33.jpg",
    availability: false,
    description: "Learn to create luxury seafood dishes in the comfort of your home"
  },
  {
    id: 4,
    title: "Bread Baking Basics",
    chef: "Chef Sofia Rossi",
    price: 499.99,
    level: "Beginner",
    image: "https://i.pinimg.com/736x/ec/94/20/ec942008490d84a75fb6c5707adb1c2f.jpg",
    availability: true,
    description: "From focaccia to sourdough"
  },
  {
    id: 5,
    title: "Italian Classics",
    chef: "Julia Salavatore",
    price: 599.99,
    level: "Intermediate",
    image: "https://i.pinimg.com/736x/2c/de/81/2cde81118630a4dd29eb7fd7d9e8fb06.jpg",
    availability: false,
    description: "Authentic Italian dishes, using authentic italian practices"
  }
]);

//** --- Cart Configuration --- */
const cartItems = ref([]);

//Calculate subtotal (before tax)
const subtotal = computed(() => {
  return cartItems.value.reduce((total, item) => {
    return total + item.price * item.quantity;
  }, 0);
});

//Calculate tax amount
const taxAmount = computed(() => {
  return parseFloat((subtotal.value * TAX_RATE).toFixed(2));
});

//Calculate grand total (subtotal + tax)
const grandTotal = computed(() => {
  return parseFloat((subtotal.value + taxAmount.value).toFixed(2));
});

//function that checks if a course is already in the cart
const isInCart = (courseId) => {
  return cartItems.value.some(item => item.id === courseId);
};

//function to handle adding a course to the cart
const addToCart = (courseItem) => {
  const existingItem = cartItems.value.find(item => item.id === courseItem.id);

  if (existingItem) {
    existingItem.quantity++;
  } else {
    cartItems.value.push({
      ...courseItem,
      quantity: 1
    });
  }

  saveCartToStorage();
};

//function to set a course's availability to false
const removeFromCart = (courseId) => {
  const match = course.value.find(c => c.id === courseId);
  if (match) {
    match.availability = false;
  }
};

//function to handle the updating of item quantity inside the cart
const updateQuantity = ({ itemId, newQuantity }) => {
  const item = cartItems.value.find(i => i.id === itemId);

  if (item) {
    if (newQuantity <= 0) {
      removeItemFromCart(itemId);
    } else {
      item.quantity = newQuantity;
      saveCartToStorage();
    }
  }
};

//function to remove item completely from the cart
const removeItemFromCart = (itemId) => {
  cartItems.value = cartItems.value.filter(item => item.id !== itemId);
  saveCartToStorage();
};

//function to clear the entire cart array
const clearCart = () => {
  if (cartItems.value.length === 0) return;

  if (confirm('Are you sure you want to clear your cart?')) {
    cartItems.value = [];
    saveCartToStorage();
  }
};

//function to persist cart to localStorage
const saveCartToStorage = () => {
  try {
    localStorage.setItem('cooking-masterclass-cart', JSON.stringify(cartItems.value));
  } catch (error) {
    console.error('Failed to save cart:', error);
  }
};

//function to load cart from localStorage
const loadCartFromStorage = () => {
  try {
    const stored = localStorage.getItem('cooking-masterclass-cart');
    if (stored) {
      cartItems.value = JSON.parse(stored);
    }
  } catch (error) {
    console.error('Failed to load cart:', error);
  }
};

// Initialize cart from localStorage on mount
loadCartFromStorage();
</script>

<style scoped>
/* --- Header Styling --- */
.header {
  background: linear-gradient(135deg, var(--darkBrown), var(--warmBrown));
  color: var(--cream);
  padding: 3rem 0;
  box-shadow: 0 4px 12px var(--shadow);
}

.headerContent {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

.header h1 {
  color: var(--cream);
  margin: 0 0 0.5rem 0;
}

.subtitle {
  color: rgba(245, 241, 232, 0.9);
  font-size: 1.1rem;
  margin: 0;
}

/* --- Main Layout Styling --- */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 3rem 1rem;
}

/* Checkout Grid Layout */
.checkoutGrid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 2rem;
  align-items: start;
}

.catalogSection {
  grid-column: 1;
}

.cartSection {
  grid-column: 2;
  position: sticky;
  top: 2rem;
}

.sectionSubtitle {
  color: var(--warmBrown);
  margin: 0 0 2rem 0;
  font-size: 1rem;
}

/* Courses (Grid) Layout */
.coursesGrid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 2rem;
}

/* --- Cart Header Styling --- */
.cartHeader {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  padding-bottom: 1rem;
  border-bottom: 2px solid var(--luxuryGold);
}

.cartHeader h2 {
  margin: 0;
}

.cartCount {
  background: var(--softGold);
  color: var(--darkBrown);
  padding: 0.4rem 0.8rem;
  border-radius: 20px;
  font-weight: bold;
  font-size: 0.9rem;
}

/* --- Empty Cart State Styling --- */
.emptyCart {
  background: var(--offWhite);
  padding: 3rem 2rem;
  border-radius: 8px;
  text-align: center;
  border: 2px dashed var(--softGold);
}

.emptyIcon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.emptyCart p {
  margin: 0.5rem 0;
  color: var(--darkBrown);
}

.emptySubtitle {
  color: var(--warmBrown);
  font-size: 0.95rem;
}

/* --- Cart Items List Styling --- */
.cartItemsList {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-bottom: 2rem;
  background: var(--offWhite);
  padding: 1.5rem;
  border-radius: 8px;
}

/* --- Action Buttons --- */
.btn-clear-cart {
  width: 100%;
  padding: 0.8rem;
  background: var(--warmBrown);
  color: var(--offWhite);
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-clear-cart:hover {
  opacity: 0.9;
  transform: translateY(-2px);
}

/* --- Footer --- */
.footer {
  background: var(--darkBrown);
  color: var(--cream);
  text-align: center;
  padding: 2rem;
  margin-top: 4rem;
}

/* --- Mobile + Tablet Adaptability --- */
@media (max-width: 1024px) {
  .checkoutGrid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .cartSection {
    grid-column: 1;
    position: static;
  }
}

@media (max-width: 768px) {
  .checkoutGrid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .coursesGrid {
    grid-template-columns: 1fr;
  }

  .cartSection {
    position: static;
  }
}
</style>