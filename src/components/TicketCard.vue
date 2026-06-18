<template>
  <div class="ticketCard"
  :class="{
    'ticketCard-featured': ticket.featured,
    'ticketCard-favourited': isFavourited
  }">

  <!-- Irregular Decorative Shape-->
   <svg 
    class="cardShape"
    viewBox="0 0 300 400"
    xmlns="http://www.w3.org/2000/svg"
    preserveAspectRatio="none"
    >

    <!-- Wavy/Squiggly border path -->
     <path
      d="M 20, 30 Q 40, 10 60,30 T 120,40 T 180,35 Q 200,30 280,45 L 280,370 Q 290,380 280,385 L 30,385 Q 15,380 20,370 Z"
      :fill="getCardColour()"
      opacity="0.1"/>
    </svg>

    <!-- Opaque Background Circles -->
     <div class="cardDecorations">
      <div class="floatCircle floatCircle-1"></div>
      <div class="floatCircle floatCircle-2"></div>
      <div class="floatCircle floatCircle-3"></div>
      </div>

        <div class="tierBadge"
       :style="{backgroundColor: ticket.colour}">
       {{getTierLevel()}}
      </div>

      <!-- Featured tag -->
       <div v-if="ticket.featured" class="featuredTag">
        ⭐FEATURED
       </div>

       <!-- Card Content -->
        <div class="cardContent">
          <h3 class="tierName">{{ticket.tier}}</h3>
          <p class="tierDescription">{{ ticket.description }}</p>

          <div class="priceContainer">
            <span class="currency">R</span>
            <span class="priceAmount">{{ ticket.price }}</span>
            <span class="pricePeriod">/ticket</span>
          </div>

          <!-- Features  -->
           <ul class="featuresList">
            <li v-for="(feature, index) in ticket.features" :key="index" class="featureItem">
              {{ feature }}
            </li>
           </ul>

           <!-- Action Buttons -->
            <div class="cardActions">
              <!-- Favourite Button -->
               <button class="favouriteBtn"
               :class="{'favouriteBtn-active': isFavourited}"
               @click="handleFavourite"
               :title="isFavourited ? 'Remove from favourites' : 'Add to favourites'">
               {{ isFavourited ? '❤️' : '🤍' }}
               <span class="btnLabel">
                {{ isFavourited ? 'Favourited' : 'Favourite' }}
               </span>
              </button>

              <!-- Buy Button -->
               <button class="btnBuy">Buy Now</button>
            </div>
        </div>
  </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue';

//PROPS - Data from Parent
const props = defineProps({
  ticket: {
    type: Object,
    required: true,
    validator: (ticket) => {
      return ticket.id && ticket.tier && ticket.price !== undefined;
    }
  },
  isFavourited: {
    type: Boolean,
    required: true
  }
});

//EMITS - Events sent to Parent
const emit = defineEmits(['toggleFavourite']);

//Methods

/** getTierLevel - determine and return tier level */
const getTierLevel = () => {
  if (props.ticket.tier.includes('Bronze')) return 'BRONZE';
  if (props.ticket.tier.includes('Silver')) return 'SILVER';
  if (props.ticket.tier.includes('Gold')) return 'GOLD'
  return 'TIER';
};

/** getCardColour - fetch and return colour property from ticket data objects */
const getCardColour = () => {
  return props.ticket.colour;
};

/** handleFavourite() - allows user to be able to favourite tickets */
const handleFavourite = () => {
  emit('toggleFavourite', props.ticket.id);
};


</script>

<style scoped>
/* Card Styling */
.ticketCard {
  background: var(--white);
  border-radius: 20px;
  overflow: hidden;
  position: relative;
  display: flex;
  flex-direction: column;
  height: 100%;
  border: 4px solid transparent;
  background-clip: padding-box;
  box-shadow: 0 8px 20px var(--shadow);
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}

/* Ticket Card Hover Effect */
.ticketCard:hover {
  transform: scale(1.05);
  box-shadow: 0 15px 30px var(--shadow);
}

/* Featured Tier Styling */
.ticketCard-featured {
  border: 3px;
  border-color: var(--featuredBorder);
  box-shadow: 0 0 0 3px var(--orange), 0 8px 20px var(--shadow);
}

.ticketCard-featured:hover {
  border: 8px;
  box-shadow: 0 0 0 3px var(--orange), 0 15px 30px var(--shadow);
  transform: scale(1.08);   
}

/* Favourited State */
.ticketCard-favourited {
  background: linear-gradient(135deg, var(--white), rgba(255, 107, 53, 0.05)); 
}

/* Decorative Elements Styling */
.cardShape {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
  pointer-events: none;
}

/* Background Decorations */
.cardDecorations {
  position: absolute;
  width: 100%;
  height: 100%;
  z-index: 2;
  pointer-events: none;
  overflow: hidden;
}

.floatCircle {
  position: absolute;
  border-radius: 50%;
  opacity: 0.1;
  animation: float-up 4s ease-in-out infinite;
}

/*float-up Animation*/
@keyframes float-up {
  0% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-20px) rotate(180deg);
  }
  100% {
    transform: translateY(0) rotate(360deg);
  }
}

.floatCircle-1 {
  width: 50px;
  height: 50px;
  background: var(--orange);
  top: 20%;
  left: 10%;
  animation-delay: 0s;
}

.floatCircle-2 {
  width: 40px;
  height: 40px;
  background: var(--blue);
  top: 50%;
  right: 15%;
  animation-delay: 0.5s;
}

.floatCircle-3 {
  width: 60px;
  height: 60px;
  background: var(--green);
  bottom: 20%;
  left: 20%;
  animation-delay: 1s;
}

/* Tier Badge */
.tierBadge {
  position: absolute;
  top: 15px;
  right: 15px;
  padding: 0.4rem 0.9rem;
  border-radius: 25px;
  font-weight: 400;
  font-family: var(--bubbleFont);
  font-size: 0.75rem;
  color: var(--white);
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.3);
  z-index: 10;
  box-shadow: 0 4px 10px var(--shadow);
  letter-spacing: 1px;
}

/* Featured Tag */
.featuredTag {
  position: absolute;
  top: 23%;
  left: 50%;
  transform: translateX(-50%) translateY(-50%);
  background: linear-gradient(90deg, var(--orange), var(--green));
  color: var(--white);
  padding: 0.5rem 1.5rem;
  border-radius: 50px;
  font-weight: 500;
  font-family: var(--bubbleFont);
  z-index: 20;
  font-size: 0.9rem;
  box-shadow: 0 6px 15px var(--shadow);
  animation: pulse-scale 2s ease-in-out infinite;
}

/* featuredTag Animation */
@keyframes pulse-scale {
  0%, 100% {
    transform: translateX(-50%) translateY(-50%) scale(1);
  }
  50% {
    transform: translateX(-50%) translateY(-50%) scale(1.1);
  }
}

/* Card Content */
.cardContent {
  padding: 2rem 1.5rem;
  flex-grow: 1;
  display: flex;
  flex-direction: column;
  position: relative;
  z-index: 5;
}

.tierName {
  font-family: var(--bubbleFont);
  font-size: 1.8rem;
  margin: 0 0 0.5rem 0;
  color: var(--darkText);
  font-weight: 700;
}

.tierDescription {
  color: var(--lightText);
  font-size: 0.95rem;
  margin: 0 0 1.5rem 0;
  font-style: italic;
}

/* Price Display */
.priceContainer {
  display: flex;
  align-items: baseline;
  gap: 0.5rem;
  margin: 1.5rem 0;
  padding-bottom: 1.5rem;
  border-bottom: 3px dashed var(--orange);
}

.currency {
  font-size: 1.2rem;
  font-weight: bold;
  color: var(--orange);
}

.priceAmount {
  font-size: 2.5rem;
  font-weight: bold;
  color: var(--darkText);
}

.pricePeriod {
  font-size: 0.9rem;
  color: var(--lightText);
  margin-left: auto;
}

/* Features List */
.featuresList {
  list-style: none;
  margin: 0;
  padding: 0;
  flex-grow: 1;
}

.featureItem {
  padding: 0.6rem 0;
  color: var(--darkText);
  font-size: 0.95rem;
  border-bottom: 1px solid var(--cleanBg);
  position: relative;
  padding-left: 0;
  animation: slideIn 0.5s ease forwards;
  opacity: 0;
}

/** Animation for .featuresList — each item appears one after the other */
@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateX(-10px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.featureItem:nth-child(1) {
  animation-delay: 0.1s;
}
.featureItem:nth-child(2) {
  animation-delay: 0.2s;
}
.featureItem:nth-child(3) {
  animation-delay: 0.3s;
}
.featureItem:nth-child(4) {
  animation-delay: 0.4s;
}
.featureItem:nth-child(5) {
  animation-delay: 0.5s;
}
.featureItem:nth-child(6) {
  animation-delay: 0.6s;
}

/* Action Buttons Styling */
.cardActions {
  display: flex;
  gap: 0.8rem;
  margin-top: 1.5rem;
  padding-top: 1rem;
  border-top: 2px solid var(--cleanBg);
}

.favouriteBtn {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  width: 50px;
  height: 50px;
  border: 2px solid var(--orange);
  background: transparent;
  border-radius: 50%;
  font-size: 1.5rem;
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s ease;
}

.favouriteBtn:hover {
  background-color: var(--lightOrange);
  transform: scale(1.15);
}

/* Active State for favourited tier */
.favouriteBtn-active {
  background-color: var(--orange);
  border-color: var(--green);
  animation: pulse 0.6s ease;
}

@keyframes pulse {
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

.btnLabel {
  position: absolute;
  opacity: 0;
  font-size: 0.7rem;
  pointer-events: none;
}

/* Buy button */
.btnBuy {
  flex: 1;
  padding: 0.8rem 1.2rem;
  background: var(--lightBlue);
  color: var(--white);
  border: none;
  border-radius: 12px;
  box-shadow: 0 4px 0px var(--lightOrange);
  font-weight: 400;
  font-size: 0.95rem;
  font-family: var(--bubbleFont);
  text-transform: uppercase;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btnBuy:hover {
  transform: translateY(-3px) scale(1.05);
  box-shadow: 0 2px 0px var(--blue);
}

.btnBuy:active {
  transform: translateY(1px);
  box-shadow: 0 2px 0px var(--lightBlue);
}

/* -- Responsive Design -- */
/* Tablet */
@media (max-width: 768px) {
  .ticketCard {
    border-radius: 15px;
  }

  .cardContent {
    padding: 1.5rem 1rem;
  }

  .tierName {
    font-size: 1.5rem;
  }

  .priceAmount {
    font-size: 2rem;
  }

  .featureItem {
    font-size: 0.9rem;
    padding: 0.5rem 0;
  }

  .cardActions {
    flex-wrap: wrap;
  }

  .btnBuy {
    flex-grow: 1;
  }
}

/* Mobile Phone */
@media (max-width: 480px) {
  .ticketCard {
    transform: scale(1);
  }

  .tierBadge {
    font-size: 0.65rem;
    padding: 0.3rem 0.7rem;
  }

  .featuredTag {
    font-size: 0.65rem;
    padding: 0.2rem 1rem;
  }
}
</style>