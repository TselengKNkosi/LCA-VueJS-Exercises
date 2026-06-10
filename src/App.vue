<script setup>
import {ref, computed} from 'vue';
import CourseCard from './components/CourseCard.vue';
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

//** --- Wishlist Configuration --- */
const wishlist = ref([]);
const wishlistCount = computed(() => wishlist.value.length);

//function that checks if a course is in the wishlist
const isCourseInWishlist = (courseId) => {
  return wishlist.value.includes(courseId);
};

//function to handle the toggle event
const toggleWishlist = (courseId) => {
  const index = wishlist.value.indexOf(courseId);

  if (index > -1) {
    //Remove a course from the wishlist
    wishlist.value.splice(index, 1);
  } else {
    //Add course to wishlist
    wishlist.value.push(courseId);
  }
};
</script>

<style scoped>
  /* --- Header Styling --- */
  .header {
    background: linear-gradient(135deg, var(--darkBrown), var(--warmBrown));
    color: var(--cream);
    padding: 2rem;
    box-shadow: 0 2px 6px var(--shadow);
    position: sticky;
    top: 0;
    z-index: 100;
  }

  .headerContent {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .header h1 {
    color: var(--cream);
    margin: 0;
  }

  .wishlistIcon {
    background-color: var(--luxuryGold);
    color: var(--darkBrown);
    padding: 0.5rem 1rem;
    border-radius: 50px;
    font-weight: bold;
    font-size: 0.9rem;
    box-shadow: 0 2px 4px var(--shadow);
  }

  /* --- Main Layout Styling --- */
  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 3rem 1rem;
  }

  .intro{
    text-align: center;
    margin-bottom: 3rem;
  }

  .intro h2{
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .intro p {
    font-size: 1.1rem;
    color: var(--warmBrown);
  }

  /* Courses (Grid) Layout */
  .coursesGrid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 2rem;
    margin-bottom: 3rem;
  }

    /* --- Mobile + Tablet adaptability --- */
    @media (max-width: 768px) {
      .coursesGrid {
        grid-template-columns: 1fr;
        gap: 1.5rem;
      }

      .headerContent {
        flex-direction: column;
        gap: 1rem;
        text-align: center;
      }

      .header h1 {
        font-size: 1.5rem;
      }

      .intro h2 {
        font-size: 1.8rem;
      }
    }

    /* --- Empty Courses State Styling --- */
    .emptyState {
      text-align: center;
      padding: 4rem 2rem;
      background-color: var(--offWhite);
      border-radius: 5px;
      color: var(--warmBrown);
    }
</style>

<template>
  <header class="header">
    <div class="headerContent">
      <h1>Cooking Masterclass</h1>
      <div class="wishlistIcon">
        Saved: {{ wishlistCount }}
      </div>
    </div>
  </header>

  <main class="container">
    <section class="intro">
      <h2>Explore Our Expert-Led Cooking Courses</h2>
      <p>Curated Curriculums from World-Class Chefs</p>
    </section>

    <!-- Displaying Courses -->
    <section class="coursesGrid">
      <CourseCard
        v-for="course in course"
        :key="course.id"
        :course="course"
        :is-saved="isCourseInWishlist(course.id)"
        @toggle-wishlist="toggleWishlist"/>
    </section>

    <!-- Display Message should there be no courses -->
    <div v-if="course.length === 0" class="emptyState">
      <p>There are no courses available at the moment.</p>
    </div>

  </main>
</template>
