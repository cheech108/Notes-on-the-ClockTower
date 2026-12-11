<script setup>
import { ref,onMounted,inject,watch } from 'vue'

//custom script stuff
const jsonFiles = ref([])
const loading = ref(true)
const selectedScript = ref('none')
const customScriptUrl = ref('')

//loads the preset scripts (all 3 tpi scripts)
onMounted(()=>{
  const modules = import.meta.glob('@/assets/scripts/*.json', { eager: true })
  jsonFiles.value = Object.entries(modules).map(([path, mod]) => ({
    path,
    data: mod.default
  }))
  jsonFiles.value.push({path:"/src/assets/scripts/none.json",data:[]})
  loading.value = false;
})

// Inject the global $cookies instance
const $cookies = inject('$cookies');

//the players
const players = ref(JSON.parse(localStorage.getItem("players"))||[]);
//the current id count, there is a senario where this cookie expires but the players are still in local storage. Then when they add a player to the game duplicate ids apear. However wtf are you doing to start a game of clocktower, then leave it for a day, then have someone travel in.
let id = $cookies.get("id")||0;
const names = ref('');
let empty = ref(players.value.length == 0);

//takes all of the players from the textarea that shows when no players and add them to an array and sets local storage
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

//adds player from the player box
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

//remove evil person button
function removePlayer(player){
  players.value = players.value.filter((p) => p !== player)
  localStorage.setItem('players',JSON.stringify(players.value))
  empty = (players.value.length == 0);
}

//in name
function clearPlayers(){
  players.value = []
  localStorage.setItem('players',JSON.stringify(players.value))
  empty = (players.value.length == 0);
}

//sets cookie whenever variable changes
watch(selectedScript, async (value)=>{
  for (let script in jsonFiles.value){
    if (jsonFiles.value[script].path == value){
      $cookies.set("curScript",jsonFiles.value[script].data)
    }
  }
})

//file upload
const handlePick = async (e) => {
  const file = e.target.files[0]
  if (file) {
    const fileContent = await file.text();
    const parsed = JSON.parse(fileContent)
    $cookies.set("curScript",parsed)
  }
}

//link upload (only works for botcscripts.com and is kinda finicky)
const handleCustom = async () => {
  let link = customScriptUrl.value;
  if (link.slice(-9) != "/download"){link += "/download"}
  console.log(link)
  const response = await fetch(link)
  const JsonData = await response.json();
  console.log(JsonData)
  $cookies.set("curScript",JsonData)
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
  <form v-if="!loading">
    <fieldset>
      <legend>Select a script:</legend>
      <label v-for="script in jsonFiles" :key="script.value">
        <input 
          type="radio" 
          name="script" 
          :value="script.path" 
          v-model="selectedScript" 
        />
        {{script.path.replace(/^.*[\\/]/, '').replace(/(?<!^)\.[^/.]+$/, '')}}
      </label>
    </fieldset>
  </form>
  <input type="file" @change="handlePick" />
  <input v-model="customScriptUrl" @keyup.enter="handleCustom" placeholder="custon script link">
</template>
