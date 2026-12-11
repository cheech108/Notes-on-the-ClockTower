<script setup>
import { ref } from 'vue';
import PlayerSection from './PlayerSection.vue';

const emit = defineEmits(['cc'])

const props = defineProps({
  pid: {
    type: Number,
    required: true
  },
  timestep: {
    type: Number,
    required: true
  }
})

//bs to get the player
const players = JSON.parse(localStorage.getItem("players"))||[];
const foundPlayer = players.find((p) => p.id == props.pid);
const player = ref(foundPlayer);

const handleEdit = (event,id) => {
    const players = JSON.parse(localStorage.getItem("players")) || [];

    const foundPlayer = players.find((p) => p.id == props.pid);
    foundPlayer.notes[id] = event.target.value;
    for (var player in players){
        if (player.id == foundPlayer.id){
            player = foundPlayer;
        }
    }
    localStorage.setItem("players",JSON.stringify(players))
}

//lovley biproduct of my menu hack(s)
function changeCharecter(pid,main,listid){
    if (main) {emit("cc",pid,true,listid,true); return;}
    emit("cc",pid,false,listid,true)
}
</script>

<template>
<PlayerSection @cc="changeCharecter" :pid="props.pid"/>
<ul>
    <li v-for="index in props.timestep" :key="index-1">
      <p v-if="index % 2 == 1">Night {{ Math.floor(index / 2) }}</p>
      <p v-else>Day {{ Math.floor(index / 2) }}</p>
      <textarea :value="player.notes[index]" @input="handleEdit($event, index)"></textarea>
    </li>
</ul>
</template>