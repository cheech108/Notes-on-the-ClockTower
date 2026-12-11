<script setup>
import { ref,inject } from 'vue'
import PlayerManager from './components/playerManager.vue'
import Footer from './components/Footer.vue';
import CharSearch from './components/CharSearch.vue';
import PlayerSection from './components/PlayerSection.vue';
import PlayerNotes from './components/PlayerNotes.vue';

// Inject the global $cookies instance
const $cookies = inject('$cookies');

//gets the players
const players = ref(JSON.parse(localStorage.getItem("players"))||[]);
//the time in game
const timestep = ref(parseInt($cookies.get("timestep"))||1)
//the disgusting way I decided to manage my menues
const OpenMenus = ref({"Main":true,"PlayerManagment":false,"CharecterSearch":false,"PlayerNotes":false})
//a hack to fix the afformentiend disgusting way of managing my menus
const closeToNotes = ref(false);

//a continueation of my disgusting hack, these exist to tell the charecter selector which player and slot is being changed
const pid = ref(-1);
const main = ref(false);
const listid = ref(0);

//disgusting menu managment
function close(){
  updateplayers();
  //there is probably a better way to do this
  OpenMenus.value.Main = !closeToNotes.value;
  OpenMenus.value.CharecterSearch = false;
  OpenMenus.value.PlayerManagment = false;
  OpenMenus.value.PlayerNotes = closeToNotes.value;
  if (closeToNotes.value) {closeToNotes.value = false;}
}

//open char search in wiki mode
function wikiCharSearch(){
  pid.value = -1;
  OpenMenus.value.Main = false;
  OpenMenus.value.CharecterSearch = true;
}

//open player management
function inPlayerManager(){
  OpenMenus.value.Main = false;
  OpenMenus.value.PlayerManagment = true;
}

//open char search in edit mode
function inCharSearch(apid,amain,alistid,notes){
  if (notes) {closeToNotes.value = true}
  pid.value = apid;
  main.value = amain;
  listid.value = alistid;
  OpenMenus.value.Main = false;
  OpenMenus.value.PlayerNotes = false;
  OpenMenus.value.CharecterSearch = true;
}

//open a players notes screen
function inPlayerNotes(apid){
  pid.value = apid;
  OpenMenus.value.Main = false;
  OpenMenus.value.PlayerNotes = true;
}

//figures out what time it is in game based on timestep
function getTime(){
  var t = timestep.value;
  t = t/2;
  var td = Math.floor(t);
  if (t != td){
    return `Night ${td} 🌙`
  } else {
    return `Day ${td} ☀️`
  }
}

//puts the time forward by i amount
function stepTime(i){
  var num = parseInt(i);
  if (timestep.value+num < 1){return;}
  timestep.value+=num;
  $cookies.set("timestep",timestep.value);
}

function updateplayers(){
  players.value=JSON.parse(localStorage.getItem("players"))||[];
}

</script>

<template class="">
  <header class="flex justify-center items-between">
    <div class="ml-auto flex justify-center items-center">
      <button id="menuButton" @click="stepTime(-1)"><</button>
      <p>{{ getTime() }}</p>
      <button id="menuButton" @click="stepTime(1)">></button>
    </div>
    <button @click="close" id="menuButton" class="ml-auto">X</button>
  </header>
  <main class="grow">
    <div v-if="OpenMenus.Main" class="">
      <button id="menuButton" @click="wikiCharSearch">OpenCharWikiSearch</button>
      <button id="menuButton" @click="inPlayerManager">OpenPlayerManager</button>
      <ul>
        <li v-for="player in players" :key="player.id">
          <PlayerSection :pid="player.id" @cc="inCharSearch" @pn="inPlayerNotes"></PlayerSection>
        </li>
      </ul>
    </div>
    <CharSearch @close="close" v-if="OpenMenus.CharecterSearch" :pid="pid" :main="main" :listid="listid"/>
    <PlayerManager v-if="OpenMenus.PlayerManagment"/>
    <PlayerNotes v-if="OpenMenus.PlayerNotes" :pid="pid" :timestep="timestep" @cc="inCharSearch"/>
  </main>
  <footer>
    <Footer />
  </footer>
</template>
