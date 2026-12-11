<script setup>
import { ref } from 'vue';
import PlusCircle from "@/assets/images/plus-circle.svg";

//why is this up here (im not moving it)
const error = ref(false);

const emit = defineEmits(['cc','pn'])

//a table that takes a roles team and changes it into the suffix on the image file name
const teamToID = {"townsfolk":"_g","outsider":"_g","minion":"_e","demon":"_e","traveller":""};

const props = defineProps({
  pid: {
    type: Number,
    required: true
  }
})

//bs to get player
var players = JSON.parse(localStorage.getItem("players"))||[];
var foundPlayer = players.find((p) => p.id == props.pid);
const player = ref(foundPlayer);

//bs to get player (but in a function), no I don't know why I dont just call the function. No I am not changing it I wrote this code two weeks ago and it works
function getplayer(){
    players = JSON.parse(localStorage.getItem("players"))||[];
    foundPlayer = players.find((p) => p.id == props.pid);
    player.value = foundPlayer 
}

//I have no clue what scenerio would lead to a non-existent player but I am not running that risk
if (!foundPlayer){error.value = true;}

//I really am starting to hate how I did the menu changing system but here we are
function ChangeCharecter(id){
    if (id == 0) {emit("cc",props.pid,true,id); getplayer(); return;}
    emit("cc",props.pid,false,id-1)
    getplayer()
}

//Checks if the player has a role assigned to that slot
function check(id){
    if (id == 0){
        return (foundPlayer.main_role.id == "none");
    } 
    return (foundPlayer.predicted_roles[id-1].id == "none"); 
}

//menu changing hack
function openNotes(id){
    emit("pn",id)
}

//switches which icon is shown (good or evil)
function changeTeam(team){
    const players = JSON.parse(localStorage.getItem("players")) || [];

    const foundPlayer = players.find((p) => p.id == props.pid);
    if (foundPlayer.team == team) {team = ""}
    foundPlayer.team = team;
    /*for (var cplayer in players){
        if (cplayer.id == foundPlayer.id){
            //this if allows for the unselecting of a team
            console.log("test")
            if (cplayer.team == foundPlayer.team) {
                console.log("test")
                cplayer.team = ""
            }
            cplayer = foundPlayer;
        }
    }*/
    localStorage.setItem("players",JSON.stringify(players))
    player.value.team = team;
}
</script>

<template>
  <p v-if="error">error</p>
  <div v-else-if="player" class="flex flex-row resize border border-gray-300 w-full justify-center items-center">
    <p @click="openNotes(player.id)" class="w-fit pr-10">{{ player.name }}</p>
    <div class="w-30 ml-auto">
        <img v-if="check(3) ":src="PlusCircle" @click="ChangeCharecter(3)">
        <img v-else :src="`https://release.botc.app/resources/characters/${player.predicted_roles[2].edition}/${player.predicted_roles[2].id}${teamToID[player.predicted_roles[2].team]}.webp`" @click="ChangeCharecter(3)">
        <p> {{ player.predicted_roles[2].name }}</p>
    </div>
    <div  class="w-30">
        <img v-if="check(2)" :src="PlusCircle" @click="ChangeCharecter(2)">
        <img v-else :src="`https://release.botc.app/resources/characters/${player.predicted_roles[1].edition}/${player.predicted_roles[1].id}${teamToID[player.predicted_roles[1].team]}.webp`" @click="ChangeCharecter(2)">
        <p> {{ player.predicted_roles[1].name }}</p>
    </div>
    <div  class="w-30">
        <img v-if="check(1)" :src="PlusCircle" @click="ChangeCharecter(1)">
        <img v-else :src="`https://release.botc.app/resources/characters/${player.predicted_roles[0].edition}/${player.predicted_roles[0].id}${teamToID[player.predicted_roles[0].team]}.webp`" @click="ChangeCharecter(1)">
        <p> {{ player.predicted_roles[0].name }}</p>
    </div>
    <div class="w-30 border-l">
        <img v-if="check(0)" :src="PlusCircle" @click="ChangeCharecter(0)">
        <img v-else :src="`https://release.botc.app/resources/characters/${player.main_role.edition}/${player.main_role.id}${player.team ? player.team : teamToID[player.main_role.team]}.webp`" @click="ChangeCharecter(0)">
        <p> {{ player.main_role.name }}</p>
    </div>
    <div class="flex flex-col">
        <button class="bg-blue-500 p-[10px] rounded-lg" @click="changeTeam('_g')">g</button>
        <button class="bg-red-500 p-[10px] rounded-lg" @click="changeTeam('_e')">e</button>
    </div>
</div>
  <p v-else>loading..</p>
</template>