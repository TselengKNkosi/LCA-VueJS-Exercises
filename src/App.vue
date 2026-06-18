<script setup>
import { ref, computed} from 'vue';
import TicketCard from './components/TicketCard.vue';

/** --- TICKET TIERS --- */
const tickets = ref([
  {
    id: 1,
    tier: 'Bronze',
    price: 200,
    description: 'Great for new explorers!',
    features: [
      '✓ Full festival access',
      '✓ 5 food tastings',
      '✓ Live music stage',
      '✓ 1 beverage voucher'
    ],
  featured: false,
  colour: '#ff6b35' //Orange  
  },
  {
    id: 2,
    tier: 'Silver',
    price: 350,
    description: "The 'sweet-treat' of the experiences!",
    features: [
      '✓ Everything in Bronze',
      '✓ 10 food tastings',
      '✓ Chef meet & greet',
      '✓ 3 beverage vouchers',
      '✓ Priority entry' 
    ],
    featured: true,
    colour: '#3498db' //Blue
  },
  {
    id: 3,
    tier: 'Gold',
    price: 500,
    description: 'The ULTIMATE Foodie Experience!',
    features: [
      '✓ Everything in Silver',
      '✓ Unlimited tastings',
      '✓ Private chef dinner',
      '✓ Unlimited beverages',
      '✓ VIP lounge access',
      '✓ Exclusive merchandise'
    ],
    featured: false,
    colour: '#1dd1a1' //Green
  }
]);

//Favourites Array - stores the tickets the user has favourited
const favourites = ref([]);

//Favourites Counter
const favouritesCount = computed(() => favourites.value.length);

// Function that checks if a specific ticket has been favourited
const isFavourited = (ticketId) => {
  return favourites.value.includes(ticketId);
};

// Toggle favourite status function
const toggleFavourite = (ticketId) => {
  const index = favourites.value.indexOf(ticketId);

  if (index > -1) {
    //Remove from favourites
    favourites.value.splice(index, 1);
  } else {
    //Add to favourites
    favourites.value.push(ticketId);
  }
};

// Smooth Scroll Function — for cta button interactivity

const scrollToTickets = () => {
  const ticketsArea = document.querySelector('#ticketsArea');

  if (ticketsArea) {
    ticketsArea.scrollIntoView({behavior: 'smooth'});
  }
};

// -- Filtering --
const selectedTier = ref('all');

const filteredTickets = computed(() => {
  if (selectedTier.value === 'all') return tickets.value;

  return tickets.value.filter(ticket => {
    return ticket.tier.toLowerCase().includes(selectedTier.value);
  });
});
</script>

<style scoped>
  /*header styling*/

  .header {
    background: linear-gradient(135deg, var(--orange), var(--blue));
    background-size: 400% 400%;
    animation: gradient-shift 8s ease infinite;
    padding: 4rem 2rem;
    text-align: center;
    position: relative;
    overflow: hidden;
  }

  /* animated gradient background */
  @keyframes gradient-shift {
    0% {
      background-position: 0% 50%;
    }
    50% {
      background-position: 100% 50%;
    }
    100% {
      background-position: 0% 50%;
    }
  }

  .headerContent {
    position: relative;
    z-index: 10;
    max-width: 1000px;
    margin: 0 auto;
  }

  .title {
    margin: 0 0 1rem 0;
    color: var(--white);
    font-size: 3.5rem;
    text-shadow: 4px 4px 0px var(--blue), 8px 8px 0px rgba(0, 0, 0, 0.1);
    display: inline-block;
    animation: bounce 2s ease-in-out infinite;
  }

  /* bounce animation - title */
  @keyframes bounce {
    0%, 100% {
      transform: translateY(0);
    }
    50% {
      transform: translateY(-10px);
    }
  }

  .subtitle {
    color: var(--white);
    font-size: 1.3rem;
    margin-bottom: 1.5rem;
    font-weight: 500;
  }

  /* Pill-shaped badges for event details */
  .eventDetails {
    display: flex;
    gap: 0.6rem;
    justify-content: center;
    flex-wrap: wrap;
    margin-top: 1rem;
  }

  /* Animation for favourites counter */
  .eventDetails span:last-child {
    animation: count-bounce 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }

  @keyframes count-bounce {
    0%, 100% {
      transform: scale(1);
    }
    50% {
      transform: scale(1.2);
    }
  }

  .detail-item {
    background-color: rgba(255, 255, 255, 0.2);
    backdrop-filter: blur(10px);
    color: var(--white);
    padding: 0.7rem 1.5rem;
    border-radius: 50px;
    font-weight: 600;
    border: 2px solid var(--white);
    transition: all 0.3s ease;
  }

  .detail-item:hover {
    background-color: rgba(255, 255, 255, 0.4);
    transform: scale(1.05);
  }

  /* General layout */
  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 3rem 1rem;
  }

  /*Intro Section*/
  .intro {
    text-align: center;
    margin-bottom: 3rem;
  }

  .intro h2 {
    font-size: 2.5rem;
    margin-bottom: 1rem;
    color: var(--blue);
  }

  .intro-text {
    font-size: 1.1rem;
    color: var(--lightText);
    max-width: 600px;
    margin: 0 auto 2rem;
  }

  /* Filtering Buttons */
  .filterButtons {
    display: flex;
    justify-content: center;
    gap: 0.7rem;
    margin-bottom: 3rem;
    flex-wrap: wrap;
  }

  .filterBtn {
    background-color: var(--white);
    color: var(--blue);
    border: 2px solid var(--lightBlue);
    padding: 0.6rem 1.2rem;
    font-family: var(--bubbleFont);
    font-size: 1rem;
    font-weight: 400;
    border-radius: 50px;
    box-shadow: 0 4px 0px var(--shadow);
    cursor: pointer;
    transition: all 0.2s ease;
  }

  .filterBtn:hover {
    transform: translateY(-2px);
    background-color: var(--lightBlue);
    color: var(--white);
  }

  .filterBtn-active {
    background-color: var(--blue);
    color: var(--white);
    border-color: var(--blue);
  }

  .filterBtn:active {
    transform: scale(1.05);
  }

  /* Ticket Grid */
  .ticketsGrid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
    margin-bottom: 4rem;
    align-items: center;
  }

  /* CTA Section */

  .ctaSection {
    background: linear-gradient(110deg, var(--lightGreen), var(--lightOrange));
    padding: 3rem 2rem;
    border-radius: 20px;
    text-align: center;
    color: var(--white);
    margin: 2rem 0;
    position: relative;
    overflow: hidden;
    /* clip-path to create an irregular shape */
    clip-path: polygon(5% 5%, 100% 10%, 95% 100%, 0% 90%);
  }

  .ctaSection h3 {
    font-size: 2rem;
    margin-bottom: 1.5rem;
    color: var(--orange);
  }

  .cta-note {
    margin-top: 0.8rem;
    font-size: 0.9rem;
    font-family: var(--bubbleFont);
    opacity: 0.9;
    color: var(--darkText);
  }
   /*cta button*/
   .btn-primary {
    background: var(--orange);
    color: var(--darkText);
    border: none;
    padding: 1rem 2.5rem;
    font-size: 1.1rem;
    font-weight: 500;
    text-transform: uppercase;
    font-family: var(--bubbleFont);
    border-radius: 15px;
    cursor: pointer;
    transition: all 0.3s ease;
    box-shadow: 0 6px 0px var(--lightBlue);
   }

   /*button interactions*/
   .btn-primary:hover {
    transform:
    translateY(-2px);
    box-shadow: 0 2px 0px var(--blue);
   }

   /* -- Footer Stylings --*/
   .footer {
    background-color: var(--darkText);
    color: var(--white);
    text-align: center;
    padding: 2rem;
    margin-top: 2rem;
    }
    
    /* --- Responsive Design --- */
    @media (max-width: 768px) {
      .header {
        padding: 2rem 1rem;
      }

      .title {
        font-size: 2rem;
        text-shadow: 2px 2px 0px var(--blue);  
      }

      .subtitle {
        font-size: 1rem;
      }

      .eventDetails {
        gap: 0.5rem;
      }

      .detail-item {
        padding: 0.5rem 1rem;
        font-size: 0.9rem;
      }
      
      .intro h2 {
        font-size: 1.8rem;
      }

      .ctaSection {
        padding: 2rem 1rem;
      }

      .btn-primary {
        width: 100%;
      }
    }

    @media (max-width: 480px) {
      .title {
        font-size: 1.5rem;
      }

      .intro h2 {
        font-size: 1.5rem;
      }

      .ctaSection h3 {
        font-size: 1.3rem;
      }

      /* Stack tickets vertically on mobile */
      .ticketsGrid {
        grid-template-columns: 1fr;
        gap: 1.5rem;
      }
    }
</style>

<template>
  <!-- Circular shapes scattered around background -->
   <div class="shapeCircle shapeCircle-orange" style="width: 150px; height: 150px; top: 10%; left: 5%;"></div>
   <div class="shapeCircle shapeCircle-green" style="width: 200px; height: 200px; top: 15%; right: 8%;"></div>
   <div class="shapeCircle shapeCircle-blue" style="width: 100px; height: 100px; top: 50%; right: 10%;"></div>

   <!-- Main Header -->
    <header class="header">
      <div class="headerContent">
        <h1 class="title">Cape Town Food Fest</h1>
        <p class="subtitle">In the 3 F's we trust: Food, Friends & Fun!</p>

        <!-- Event Details -->
         <div class="eventDetails">
          <span class="detail-item">📅 October 15-17, 2026</span>
          <span class="detail-item">📍 Bree Street</span>
          <span class="detail-item">Your Favourites:  {{favouritesCount}}</span>
         </div>
      </div>
    </header>

    <!-- Main Content -->
     <main class="container">

      <!-- CTA -->
         <section class="ctaSection">
          <h3>Ready to Join the Feast?</h3>
          <button class="btn-primary" @click="scrollToTickets">Get Your Tickets Now</button>
          <p class="cta-note">Early Bird Discount Ends Soon!</p>
         </section>
      <!-- Section Intro Content -->
       <section class="intro" id="ticketsArea">
        <h2>Choose Your Experience</h2>
        <p class="intro-text">Pick the ticket tier that meets your Foodie Dreams</p>
        <div class="squiggle-top"></div>
       </section>

       <!-- Filtering -->
        <div class="filterButtons">
          <button
            v-for="filter in ['all', 'bronze', 'silver', 'gold']"
            :key="filter"
            class="filterBtn"
            :class="{'filterBtn-active': selectedTier === filter}"
            @click="selectedTier = filter">
            {{ filter.charAt(0).toUpperCase() + filter.slice(1) }}
          </button>
        </div>

       <!-- Tickets Grid -->
        <section class="ticketsGrid">
          <TicketCard
          v-for="ticket in filteredTickets"
          :key="ticket.id"
          :ticket="ticket"
          :is-favourited="isFavourited(ticket.id)"
          @toggle-favourite="toggleFavourite"
          />
        </section>
     </main>

     <!-- Footer -->
      <footer class="footer">
        <p>&copy; 2026 Cape Town Food Fest. All Rights Reserved.</p>
      </footer>
</template>
