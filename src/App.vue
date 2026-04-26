<script setup lang="ts">
import { ref } from 'vue';
import axios from 'axios';


/* ---------- */
const pokemon = ref(null);
const busqueda = ref("");

const obtenerPokemon = async () => {
  try {
    const response = await axios.get(`https://pokeapi.co/api/v2/pokemon/${busqueda.value.toLowerCase()}`);
    pokemon.value = response.data;
  } catch (error) {
    console.log('Error al obtener el Pokémon:', error);
    pokemon.value = null;
  }
};
</script>

<template>
  <h1>Buscador de Pokémon 🔍</h1>


  <input type="text" v-model="busqueda" placeholder="Nombre del pokemon">
  <button @click="obtenerPokemon">Buscar</button>

  <div v-if="pokemon">
    <h2>{{ pokemon.name }}</h2>
    <img :src="pokemon.sprites.other['official-artwork'].front_default" :alt="pokemon.name">
    <br>
    <audio controls :src="pokemon.cries.latest"></audio>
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