<script setup>
import { ref,inject } from 'vue'
import PlayerManager from './components/playerManager.vue'
import Footer from './components/Footer.vue';
import CharSearch from './components/CharSearch.vue';
import PlayerSection from './components/PlayerSection.vue';

// Inject the global $cookies instance
const $cookies = inject('$cookies');

const players = ref($cookies.get('players')||[]);
const OpenMenus = ref({"Main":true,"PlayerManagment":false,"CharecterSearch":false})

const pid = ref(-1);
const main = ref(false);
const listid = ref(0);

function close(){
  updateplayers();
  //there is probably a better way to do this
  OpenMenus.value.Main = true;
  OpenMenus.value.CharecterSearch = false;
  OpenMenus.value.PlayerManagment = false;
}

function wikiCharSearch(){
  pid.value = -1;
  OpenMenus.value.Main = false;
  OpenMenus.value.CharecterSearch = true;
}

function inPlayerManager(){
  OpenMenus.value.Main = false;
  OpenMenus.value.PlayerManagment = true;
}

function inCharSearch(apid,amain,alistid){
  pid.value = apid;
  main.value = amain;
  listid.value = alistid;
  OpenMenus.value.Main = false;
  OpenMenus.value.CharecterSearch = true;
}

function updateplayers(){
  players.value=JSON.parse(localStorage.getItem("players"))
}

</script>

<template class="">
  <header>
    <button @click="close" id="menuButton">X</button>
  </header>
  <main class="grow">
    <div v-if="OpenMenus.Main" class="">
      <button id="menuButton" @click="wikiCharSearch">OpenCharWikiSearch</button>
      <button id="menuButton" @click="inPlayerManager">OpenPlayerManager</button>
      <ul>
        <li v-for="player in players" :key="player.id">
          <PlayerSection :pid="player.id" @cc="inCharSearch"></PlayerSection>
        </li>
      </ul>
    </div>
    <CharSearch @close="close" v-if="OpenMenus.CharecterSearch" :pid="pid" :main="main" :listid="listid"/>
    <PlayerManager v-if="OpenMenus.PlayerManagment"/>
  </main>
  <footer>
    <Footer />
  </footer>
</template>
