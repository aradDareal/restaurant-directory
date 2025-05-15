<template>


  <!-- <addPopUp msg="Welcome to Your Vue.js App"/> -->
  <div v-if="showMain" class="main">


   <div class="header">
    <span>Restaurant Directory</span>
    <button @click="addRestaurant" class="intractable add">Add Restaurant</button>
   </div>
   <div class="search-cont">
    <input class="search" type="text" placeholder="Search by name">
   </div>

   <div v-if="showMain" class="cards">
    <div @click="cardClicked(restaurant)" v-for="restaurant in restaurants" :key="index" class="card">
      <div class="card-content">
        <div class="black"></div>
      <h1>{{ restaurant.name }}</h1>
      <p>{{ restaurant.desc }}</p>
      <p>{{ restaurant.type }}</p>
      <br>
      <p>{{ restaurant.loca }}</p>
    </div>
    </div>
   </div>

  </div>

  
   <addPopUp v-if="showForm" @subRest="addRest" @closePopUp="addRestaurant"/>
   <addEdit v-if="showEdit" :restaurants="restaurants"/>
   <!-- <p>{{ restaurants }}</p> -->


</template>

<script>

import addPopUp from './components/addPopUp.vue'
import addEdit from './components/addEdit.vue'

export default {
  components: {
    addPopUp,
    addEdit
  },
  data() {
    return {
      showForm: false,
      showMain: true,
      showEdit: false,
      restaurants: [
      ],
      select: null
    }
  },
  methods: {
    addRest(e) {
      this.restaurants.push(e)
      this.showForm = !this.showForm
      this.showMain = !this.showMain
    },
    addRestaurant() {
      this.showForm = !this.showForm
      this.showMain = !this.showMain
    },
    cardClicked(restaurant) {
      this.select = restaurant
      this.showMain = !this.showMain
      this.showEdit = !this.showEdit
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
  width: 60%;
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

</style>
