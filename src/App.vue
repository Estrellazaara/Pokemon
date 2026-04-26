<script setup lang="ts">
import { ref } from 'vue';
import axios from 'axios';

const phoneNumber = ref();
const textMessage = ref("");

/* ---------- */

const pokemon = ref(null);

const obtenerPokemon = async () => {
  try {
    const response = await axios.get('https://pokeapi.co/api/v2/pokemon/charizard');
    pokemon.value = response.data;
  } catch (error) {
    console.log('Error al obtener el Pokémon:', error);
  }
};


</script>

<template>
  <h1>Whatsapp link generator</h1>

  <label>Phone Number *</label> <br>
  <input type="text" v-model="phoneNumber"> <br><br>

  <label>Text Message *</label> <br>
  <input type="text" v-model="textMessage">

  <p>https://wa.me/521{{ phoneNumber }}?text={{ textMessage.replaceAll(" ", "+") }}</p>
  <hr>

  <button @click="obtenerPokemon">Cargar pokemon</button>
  <div v-if="pokemon">
    <h2>{{ pokemon.name }}</h2>
    <img :src="pokemon.sprites.other['official-artwork'].front_default" alt="pokemon.name">
  </div>
  <div v-else>
    <p>No se ha cargado pokemon</p>
  </div>
</template>

<style scoped>
h1 {
  color: blue;
}
</style>