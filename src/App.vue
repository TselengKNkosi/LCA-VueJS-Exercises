<template>
  <!-- Header Section -->
  <header class="header">
    <div class="container">
      <div class="header-top">
        <h1 class="brand"> Homes & Beyond</h1>
        <div class="header-stats">
          <span class="stat-badge">
            📍 {{ filteredProperties.length }} Listings
          </span>
          <span class="stat-badge">
            ❤️ {{ bookmarks.length }} Saved
          </span>
        </div>
      </div>
      
      <p class="header-subtitle">
        Discover the perfect short-term rental in Cape Town
      </p>
    </div>
  </header>

  <!-- Main Content -->
  <main class="main-content">
    <div class="container">
      <!-- Controls Section -->
      <section class="controls-section">
        <div class="controls-wrapper">
          <!-- Search Bar -->
          <div class="search-box">
            <input
              v-model="searchQuery"
              type="text"
              placeholder="Search by title or location..."
              class="search-input"
              aria-label="Search properties"
            />
            <span class="search-icon">🔍</span>
          </div>

          <!-- Sort Controls -->
          <div class="sort-controls">
            <label for="sort-select" class="sort-label">Sort by:</label>
            <select
              id="sort-select"
              v-model="sortOrder"
              class="sort-select"
              aria-label="Sort properties by price"
            >
              <option value="default">Featured First</option>
              <option value="price-asc">Price: Low to High</option>
              <option value="price-desc">Price: High to Low</option>
            </select>
          </div>

          <!-- Active Filter Display -->
          <div v-if="searchQuery || sortOrder !== 'default'" class="active-filters">
            <button
              v-if="searchQuery"
              class="filter-tag"
              @click="clearSearch"
              title="Clear search"
            >
              🔍 "{{ searchQuery }}" ✕
            </button>
            <button
              v-if="sortOrder !== 'default'"
              class="filter-tag"
              @click="resetSort"
              title="Reset sort"
            >
              Custom Sort ✕
            </button>
          </div>
        </div>
      </section>

      <!-- Properties Grid -->
      <section class="properties-section">
        <!-- No Results Message -->
        <div v-if="filteredProperties.length === 0" class="empty-state">
          <h3>No properties found</h3>
          <p>Try adjusting your search or sort filters</p>
          <button class="btn-reset" @click="resetFilters">
            Clear All Filters
          </button>
        </div>

        <!-- Properties Grid -->
        <div v-else class="properties-grid">
          <PropertyCard
            v-for="property in filteredProperties"
            :key="property.id"
            :property="property"
            :is-bookmarked="isBookmarked(property.id)"
            @toggle-bookmark="toggleBookmark"
          />
        </div>
      </section>

      <!-- Results -->
      <section v-if="filteredProperties.length > 0" class="results-info">
        <p>
          Showing <strong>{{ filteredProperties.length }}</strong> of
          <strong>{{ properties.length }}</strong> properties
        </p>
      </section>
    </div>
  </main>

  <!-- Footer -->
  <footer class="footer">
    <p>&copy; 2024 Homes & Beyond. All rights reserved.</p>
  </footer>
</template>

<script setup>
import { ref, computed } from 'vue';
import PropertyCard from './components/PropertyCard.vue';

const searchQuery = ref('');
const sortOrder = ref('default');
const bookmarks = ref([]);

//Property Data
const properties = ref([
  {
    id: 1,
    title: "Modern Clifton Apartment",
    location: "Clifton, Cape Town",
    price: 8500000,
    type: "Apartment",
    bedrooms: 2,
    bathrooms: 2,
    image: "https://i.pinimg.com/736x/fb/f5/37/fbf53706c973e98ae36221a12cf236ac.jpg",
    available: true,
    featured: true
  },
  {
    id: 2,
    title: "Cozy Camps Bay Cottage",
    location: "Camps Bay, Cape Town",
    price: 15200,
    type: "House",
    bedrooms: 3,
    bathrooms: 2,
    image: "https://i.pinimg.com/736x/58/85/b3/5885b34e749a340ee7f6983ca5f9ec29.jpg",
    available: true,
    featured: false
  },
  {
    id: 3,
    title: "Luxury Sea Point Penthouse",
    location: "Sea Point, Cape Town",
    price: 22000,
    type: "Penthouse",
    bedrooms: 3,
    bathrooms: 3,
    image: "https://i.pinimg.com/736x/f1/cc/9b/f1cc9bab89dc9b9067d57c5383824eef.jpg",
    available: false,
    featured: false
  },
  {
    id: 4,
    title: "Charming Gardens Studio",
    location: "Botanical Gardens, Cape Town",
    price: 55000,
    type: "Studio",
    bedrooms: 1,
    bathrooms: 1,
    image: "https://i.pinimg.com/736x/53/39/33/533933f4a3501c4edf0a36e0e2d3e1dc.jpg",
    available: true,
    featured: false
  },
  {
    id: 5,
    title: "Contemporary Observatory Loft",
    location: "Observatory, Cape Town",
    price: 9800,
    type: "Loft",
    bedrooms: 2,
    bathrooms: 1,
    image: "https://i.pinimg.com/736x/5a/dd/da/5addda6443d5b98add5dc44772a22295.jpg",
    available: true,
    featured: false
  },
  {
    id: 6,
    title: "Beachfront Bloubergstrand Villa",
    location: "Bloubergstrand, Cape Town",
    price: 17500,
    type: "Villa",
    bedrooms: 4,
    bathrooms: 3,
    image: "https://i.pinimg.com/736x/e7/3d/6e/e73d6ef69b47c71e087e8aea61737ccc.jpg",
    available: true,
    featured: false
  }
]);

const filteredProperties = computed(() => {
  let result = [...properties.value];

  // Filtering by Search Query
  if (searchQuery.value.trim()) {
    const query = searchQuery.value.toLowerCase();
    result = result.filter(property => {
      return (
        property.title.toLowerCase().includes(query) ||
        property.location.toLowerCase().includes(query)
      );
    });
  }

  //Sorting of Results Logic
  if (sortOrder.value === 'price-asc') {

    // Low to high price
    result.sort((a, b) => a.price - b.price);
  } else if (sortOrder.value === 'price-desc') {

    // High to low price
    result.sort((a, b) => b.price - a.price);
  } else if (sortOrder.value === 'default') {

    // Featured first, then original order
    result.sort((a, b) => {
      if (a.featured && !b.featured) return -1;
      if (!a.featured && b.featured) return 1;
      return 0;
    });
  }

  return result;
});

//Check if a property is bookmarked
const isBookmarked = (propertyId) => {
  return bookmarks.value.includes(propertyId);
};

//ToggleBookmark Status 
const toggleBookmark = (propertyId) => {
  const index = bookmarks.value.indexOf(propertyId);

  if (index > -1) {
    // Already bookmarked - remove it
    bookmarks.value.splice(index, 1);
  } else {
    // Not bookmarked - add it
    bookmarks.value.push(propertyId);
  }
};

//Clear search query
const clearSearch = () => {
  searchQuery.value = '';
};

//Reset sort to default
const resetSort = () => {
  sortOrder.value = 'default';
};

//Clear all filters
const resetFilters = () => {
  searchQuery.value = '';
  sortOrder.value = 'default';
};
</script>

<style scoped>
/* --- Header --- */
.header {
  background: linear-gradient(135deg, var(--forest-dark), var(--forest-mid));
  color: var(--off-white);
  padding: 3rem 0;
  box-shadow: 0 4px 12px var(--shadow);
}

.header-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.brand {
  color: var(--off-white);
  font-size: 2.5rem;
  margin: 0;
  letter-spacing: -1px;
}

.header-stats {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.stat-badge {
  background-color: rgba(255, 255, 255, 0.15);
  padding: 0.6rem 1.2rem;
  border-radius: 20px;
  font-size: 0.95rem;
  font-weight: 500;
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.header-subtitle {
  color: rgba(248, 247, 244, 0.9);
  font-size: 1.1rem;
  margin: 0;
  font-weight: 400;
}

/* --- Man Content --- */
.main-content {
  padding: 3rem 0;
  min-height: calc(100vh - 300px);
}

/* --- Control Section --- */
.controls-section {
  background: var(--white);
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px var(--shadow);
  margin-bottom: 3rem;
}

.controls-wrapper {
  display: flex;
  gap: 1.5rem;
  flex-wrap: wrap;
  align-items: flex-end;
}

/* Search Box */
.search-box {
  flex: 1;
  min-width: 250px;
  position: relative;
}

.search-input {
  width: 100%;
  padding: 0.9rem 2.5rem 0.9rem 1rem;
  border: 2px solid var(--border);
  border-radius: 8px;
  font-size: 1rem;
  font-family: var(--font-body);
  transition: all 0.3s ease;
  color: var(--text-dark);
}

.search-input:focus {
  outline: none;
  border-color: var(--forest-mid);
  box-shadow: 0 0 0 3px rgba(45, 90, 71, 0.1);
}

.search-input::placeholder {
  color: var(--text-light);
}

.search-icon {
  position: absolute;
  right: 1rem;
  top: 50%;
  transform: translateY(-50%);
  pointer-events: none;
  font-size: 1.2rem;
}

/* Sort Controls */
.sort-controls {
  display: flex;
  gap: 0.8rem;
  align-items: center;
  flex-wrap: wrap;
}

.sort-label {
  font-weight: 600;
  color: var(--text-dark);
  white-space: nowrap;
}

.sort-select {
  padding: 0.9rem 1rem;
  border: 2px solid var(--border);
  border-radius: 8px;
  font-size: 1rem;
  font-family: var(--font-body);
  background: var(--white);
  color: var(--text-dark);
  cursor: pointer;
  transition: all 0.3s ease;
}

.sort-select:focus {
  outline: none;
  border-color: var(--forest-mid);
  box-shadow: 0 0 0 3px rgba(45, 90, 71, 0.1);
}

/* Active Filters Display */
.active-filters {
  display: flex;
  gap: 0.8rem;
  flex-wrap: wrap;
  padding: 1rem 0;
}

.filter-tag {
  background-color: var(--forest-light);
  color: var(--off-white);
  padding: 0.6rem 1rem;
  border: none;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
}

.filter-tag:hover {
  background-color: var(--forest-dark);
  transform: scale(1.05);
}

/* --- Properties Section Structure --- */
.properties-section {
  margin-bottom: 3rem;
}

.properties-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 2rem;
}

/* --- Empty/No Match State */
.empty-state {
  background: var(--white);
  padding: 4rem 2rem;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 2px 8px var(--shadow);
}

.empty-state h3 {
  color: var(--text-dark);
  margin-bottom: 0.5rem;
}

.empty-state p {
  color: var(--text-light);
  margin-bottom: 1.5rem;
}

.btn-reset {
  background-color: var(--forest-mid);
  color: var(--off-white);
  padding: 0.8rem 1.5rem;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-reset:hover {
  background-color: var(--forest-dark);
  transform: translateY(-2px);
}

/* Results */
.results-info {
  text-align: center;
  padding: 1.5rem;
  color: var(--text-light);
  font-size: 0.95rem;
}

/* --- Footer --- */
.footer {
  background-color: var(--forest-dark);
  color: var(--off-white);
  text-align: center;
  padding: 2rem;
  margin-top: 4rem;
}

/* --- Responsive Design --- */
@media (max-width: 768px) {
  .header-top {
    flex-direction: column;
    align-items: flex-start;
  }

  .brand {
    font-size: 2rem;
  }

  .controls-wrapper {
    flex-direction: column;
  }

  .search-box {
    min-width: auto;
  }

  .sort-controls {
    width: 100%;
  }

  .properties-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .empty-state {
    padding: 2rem 1rem;
  }
}
</style>