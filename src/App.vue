<template>

  <!-- <addPopUp msg="Welcome to Your Vue.js App"/> -->
  <div v-if="showMain" class="main">
    
   <div class="header">
    <span>Restaurant Directory</span>
    <button @click="addRest" class="intractable add">Add Restaurant</button>
   </div>

   <div class="search-cont">
    <input class="search" type="text" placeholder="Search by name">
   </div>

   <div v-if="showMain" class="cards">
    <!-- <div @click="cardClicked(restaurant)" v-for="restaurant in restaurants" :key="index" class="card"> -->
    <div v-for="restaurant in restaurants" @click="cardClicked(restaurant)" :key="restaurant.id" class="card">
      <div class="card-content">
        <div class="black"></div>
      <p>
        <strong>
          <strong>{{ restaurant.name }}</strong>
        </strong>
      </p>
      <br>
      <p>{{ restaurant.type }}</p>
      <br>
      <p>{{ restaurant.loca }}</p>
    </div>
    </div>
   </div>

  </div>

  
   <addPopUp v-if="showForm" @subRest="addRest" @closePopUp="closePopUp"/>
   <!-- <addEdit v-if="showEdit" @GoBack="cardClicked" :restaurants="restaurants"/> -->
   <!-- <p>{{ restaurants }}</p> -->
    
   <div v-if="showCard" class="popUp">
    <div v-if="selectRestaurant">
        <p>
          <strong>
            <strong>
              {{ selectRestaurant.name }}
            </strong>
          </strong>
        </p>
        <br>
        <p>{{ selectRestaurant.desc }}</p>
        <p>{{ selectRestaurant.type }}</p>
        <br>
        <p>{{ selectRestaurant.loca }}</p>
        <br>
        <div class="buttons">
        <button @click="closeCard">Close</button>
        <button>Edit</button>
        <button>Clear</button>
        </div>
    </div>
   </div>

</template>

<script>

import addPopUp from './components/addPopUp.vue'
import addEdit from './components/addEdit.vue'
import { handleError } from 'vue';

export default {
  components: {
    addPopUp,
    addEdit
  },
  data() {
    return {
      nextId: 1,
      selectId: null,
      showForm: false,
      showMain: true,
      showCard: false,
      restaurants: [],
      select: null,
      selectRestaurant: null
    }
  },
  mounted() {
    const saved =
    localStorage.getItem('restaurants');
    if (saved) {
      this.restaurants = JSON.parse(saved)
    }
  },
  watch: {
    restaurants: {
      handler(newValue) {
        localStorage.setItem('restaurants', JSON.stringify(newValue));
      },
      deep: true
    }
  },
  computed: {
    selectRestaurant() {
      return this.restaurants.find( r => r.id === this.selectId)
    }
  },
  methods: {
    addRest(e) {
      this.restaurants.push(e)
      e.id = this.nextId++
      this.showForm = !this.showForm
      this.showMain = !this.showMain
    },
    closePopUp() {
      this.showMain = true
      this.showForm = false
    },
    cardClicked(restaurant) {
      if (restaurant && restaurant.name) {
        this.select = restaurant.name
        this.selectRestaurant = restaurant
        this.showCard = true
      } else {
        console.warn("Invalid restaurant", restaurant)
      }

      this.selectId = restaurant.id
      // this.select = restaurant.name
      // this.showCard = !this.showCard
    },
    closeCard() {
      this.showCard = false
      this.select = null
      this.selectId = null
      this.selectRestaurant = null
    }
  }
}
</script>

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  margin: 0;
  margin-top: 2rem;
}

div.main {
  margin: 1rem 0;
}

div {
  margin: 1.5rem;
}

.header span {
  font-size: 2rem;
  font-weight: bold;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 0 auto;
  width: 60%;
}

.intractable {
  border: 1px solid blue;
  padding: 0.5rem 1rem;
  color: blue;
  background: white;
  border-radius: 0.4rem;
  font-weight: 500;
}

.search-cont {
  display: flex;
  justify-content: center;
  max-width: 100%;
  margin: 2rem auto;
}

.search {
  border-radius: 0.4rem;
  padding: 1rem;
  font-size: medium;
  width: 60%;
  border: solid 1px grey;
}

.cards {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  width: 100%;
  margin: 0 auto;
}

.cards p {
  color: grey;
}

.card {
  display: flex;
  justify-content: flex-start;
  width: 20%;
  text-align: left;

  border-radius: 0.4rem;
  border: solid 1px black;
}

.card-content {
  width: 100%;
}

.black {
  position: relative;
  width: 100%;
  height: 8rem;
  background-color: black;
  border-radius: 0.4rem;
  margin: 0 auto 1rem auto;
}

.popUp {
  background: white;
  border-radius: 0.4rem;
  border: solid 1px black;
  width: 20%;
}

.popUp p {
  color: grey;
}

.popUp strong {
  color: black;
}

.buttons {
  color: aqua;
}

</style>
