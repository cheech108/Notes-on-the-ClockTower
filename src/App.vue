<script setup>
import { ref,inject } from 'vue'
import PlayerManager from './components/playerManager.vue'
import Footer from './components/Footer.vue';
import CharSearch from './components/CharSearch.vue';
import PlayerSection from './components/PlayerSection.vue';

// Inject the global $cookies instance
const $cookies = inject('$cookies');

const players = ref($cookies.get('players')||[]);

const OpenCharSearch = ref(false);
const OpenPlayerManager = ref(false);
const MainMenu = ref(true);

function close(){
  updateplayers();
  //there is probably a better way to do this
  OpenCharSearch.value = false;
  OpenPlayerManager.value = false;
  MainMenu.value = true;
}

function inCharSearch(){
  MainMenu.value = false;
  OpenCharSearch.value = true;
}
function inPlayerManager(){
  MainMenu.value = false;
  OpenPlayerManager.value = true;
}

function updateplayers(){
  players.value=$cookies.get("players");
}

</script>

<template class="">
  <header>
    <button @click="close" id="menuButton">X</button>
  </header>
  <main class="grow">
    <div v-if="MainMenu" class="">
      <button id="menuButton" @click="inCharSearch">OpenCharSearch</button>
      <button id="menuButton" @click="inPlayerManager">OpenPlayerManager</button>
      <ul>
        <li v-for="player in players" :key="player.id">
          <PlayerSection :pid="player.id"></PlayerSection>
        </li>
      </ul>
    </div>
    <CharSearch v-if="OpenCharSearch"/>
    <PlayerManager v-if="OpenPlayerManager"/>
  </main>
  <footer>
    <Footer />
  </footer>
</template>
