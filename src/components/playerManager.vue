<script setup>
import { ref,watch,inject } from 'vue'

// Inject the global $cookies instance
const $cookies = inject('$cookies');

const players = ref(JSON.parse(localStorage.getItem("players"))||[]);
let id = $cookies.get("id")||0;
const names = ref('');
let empty = ref(players.value.length == 0);

function writePlayers(){
  const lines = names.value.split(/\r?\n/);
  players.value = [];
  names.value = '';
  for (const name in lines){
    players.value.push({
      "id":id++,
      "name":lines[name],
      "main_role":{"id":"none","name":"unknown"},
    "predicted_roles":[{"id":"none","name":"unknown"},{"id":"none","name":"unknown"},{"id":"none","name":"unknown"}],
    "notes":[]
    })
  }
  $cookies.set('id',id,'1D')
  localStorage.setItem('players',JSON.stringify(players.value))
  empty = (players.value.length == 0);
}

function addPlayer(){
  players.value.push({
    "id":id++,
    "name":names.value,
    "main_role":{"id":"none","name":"unknown"},
    "predicted_roles":[{"id":"none","name":"unknown"},{"id":"none","name":"unknown"},{"id":"none","name":"unknown"}],
    "notes":[]
  })
  names.value = '';
  $cookies.set('id',id,'1D')
  localStorage.setItem('players',JSON.stringify(players.value))
  empty = (players.value.length == 0);
}

function removePlayer(player){
  players.value = players.value.filter((p) => p !== player)
  localStorage.setItem('players',JSON.stringify(players.value))
  empty = (players.value.length == 0);
}

function clearPlayers(){
  players.value = []
  localStorage.setItem('players',JSON.stringify(players.value))
  empty = (players.value.length == 0);
}

</script>

<template>
  <section v-if="empty">
    <textarea v-model="names"  placeholder="Type names here"></textarea>
    <button @click="writePlayers">subbmit</button>
  </section>
  <ul>
    <li v-for="player in players" :key="player.id">
      {{ player.name }}
      <button @click="removePlayer(player)">X</button>
    </li>
  </ul>
  <div class="flex">
    <input v-if="!empty" v-model="names" @keyup.enter="addPlayer">
    <button v-if="!empty" @click="clearPlayers">clear All</button>
  </div>
</template>
