<script setup>
import { ref } from 'vue';
import PlusCircle from "@/assets/images/plus-circle.svg";

const error = ref(false);

const emit = defineEmits(['cc','pn'])

const teamToID = {"townsfolk":"g","outsider":"g","minion":"e","demon":"e"};

const props = defineProps({
  pid: {
    type: Number,
    required: true
  }
})

var players = JSON.parse(localStorage.getItem("players"))||[];

var foundPlayer = players.find((p) => p.id == props.pid);

const player = ref(foundPlayer);

function getplayer(){
    players = JSON.parse(localStorage.getItem("players"))||[];
    foundPlayer = players.find((p) => p.id == props.pid);
    player.value = foundPlayer 
}

if (!foundPlayer){error.value = true;}

function ChangeCharecter(id){
    if (id == 0) {emit("cc",props.pid,true,id); getplayer(); return;}
    emit("cc",props.pid,false,id-1)
    getplayer()
}

function check(id){
    if (id == 0){
        return (foundPlayer.main_role.id == "none");
    } 
    return (foundPlayer.predicted_roles[id-1].id == "none"); 
}

function openNotes(id){
    emit("pn",id)
}
</script>

<template>
  <p v-if="error">error</p>
  <div v-else-if="player" class="flex flex-row resize border border-gray-300 w-full justify-center items-center">
    <p @click="openNotes(player.id)" class="w-fit pr-10">{{ player.name }}</p>
    <div class="w-30 ml-auto">
        <img v-if="check(3) ":src="PlusCircle" @click="ChangeCharecter(3)">
        <img v-else :src="`https://release.botc.app/resources/characters/${player.predicted_roles[2].edition}/${player.predicted_roles[2].id}_${teamToID[player.predicted_roles[2].team]}.webp`" @click="ChangeCharecter(3)">
        <p> {{ player.predicted_roles[2].name }}</p>
    </div>
    <div  class="w-30">
        <img v-if="check(2)" :src="PlusCircle" @click="ChangeCharecter(2)">
        <img v-else :src="`https://release.botc.app/resources/characters/${player.predicted_roles[1].edition}/${player.predicted_roles[1].id}_${teamToID[player.predicted_roles[1].team]}.webp`" @click="ChangeCharecter(2)">
        <p> {{ player.predicted_roles[1].name }}</p>
    </div>
    <div  class="w-30">
        <img v-if="check(1)" :src="PlusCircle" @click="ChangeCharecter(1)">
        <img v-else :src="`https://release.botc.app/resources/characters/${player.predicted_roles[0].edition}/${player.predicted_roles[0].id}_${teamToID[player.predicted_roles[0].team]}.webp`" @click="ChangeCharecter(1)">
        <p> {{ player.predicted_roles[0].name }}</p>
    </div>
    <div class="w-30 border-l">
        <img v-if="check(0)" :src="PlusCircle" @click="ChangeCharecter(0)">
        <img v-else :src="`https://release.botc.app/resources/characters/${player.main_role.edition}/${player.main_role.id}_${teamToID[player.main_role.team]}.webp`" @click="ChangeCharecter(0)">
        <p> {{ player.main_role.name }}</p>
    </div>
</div>
  <p v-else>loading..</p>
</template>