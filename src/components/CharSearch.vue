<script setup>
    import { ref, onMounted,inject } from 'vue'

    const $cookies = inject('$cookies');

    const emit = defineEmits(['close'])
    const props = defineProps({
    pid: {
        type: Number,
        required: true
    },
    main:{
        type: Boolean,
        required: true
    },
    listid:{
        type: Number,
        required: true
    }
    })

    //yummy lists (and other various types)
    const curScript = ref([]);
    const query = ref("");
    const roles = ref([]);
    const towns = ref([]);
    const outsiders = ref([]);
    const minions = ref([]);
    const demons = ref([]);
    const travellers = ref([]);
    const loading = ref(true)
    const error = ref('');
    //takes all the charecters and filters them down
    async function repopulate() {
        towns.value = [];
        outsiders.value = [];
        minions.value = [];
        demons.value = [];
        travellers.value = [];
        let chars = [];
        chars = roles.value.filter((role) => role.name.toLowerCase().includes(query.value.toLowerCase()));
        //this is disgusting why the hell is length undefined and not just 0, I'm setting it to an empty list this pisses me off so bad. I hate JS >:(
        if (query.value == ""&&curScript.value.length!=undefined){
            console.log(curScript.value.length)
            const allowedIds = new Set(curScript.value.map(item => item.id));
            chars = roles.value.filter(item => allowedIds.has(item.id));
        }
        for (const itemNum in chars){
            const item = chars[itemNum];
            if (item.team == "townsfolk"){
                towns.value.push(item)
            }
            if (item.team == "outsider"){
                outsiders.value.push(item)
            }
            if (item.team == "minion"){
                minions.value.push(item)
            }
            if (item.team == "demon"){
                demons.value.push(item)
            }
            if (item.team == "traveller"){
                travellers.value.push(item)
            }
        }
    }
    //gets the charecters from official tpi sources it's cool they just give this to us
    async function fetchData() {
        try {
            const response = await fetch('https://release.botc.app/resources/data/roles.json')
            
            // fetch() does not throw on HTTP errors (like 404 or 500), so check manually
            if (!response.ok) {
            throw new Error(`HTTP error! Status: ${response.status}`)
            }
            const chars = await response.json();
            for (const itemNum in chars){
                const item = chars[itemNum];
                if (item.team == "townsfolk"){
                    towns.value.push(item)
                }
                if (item.team == "outsider"){
                    outsiders.value.push(item)
                }
                if (item.team == "minion"){
                    minions.value.push(item)
                }
                if (item.team == "demon"){
                    demons.value.push(item)
                }
                if (item.team == "traveller"){
                    travellers.value.push(item)
                }
            }
            roles.value = chars;
        repopulate()
        } catch (err) {
            error.value = err.message
        } finally {
            loading.value = false
        }
    }
    //loads the data
    onMounted(() => {
        fetchData()
        curScript.value = $cookies.get("curScript")
    })

    //menu changing stuff
    function exit(town){
        //in wiki mode
        if (props.pid == -1){
            window.open(`https://wiki.bloodontheclocktower.com/${town.name.replaceAll(" ", "_")}`,'_blank', 'noopener,noreferrer')
            return;
        }
        //not in wiki mode
        const players = JSON.parse(localStorage.getItem("players")) || [];

        const foundPlayer = players.find((p) => p.id == props.pid);
        // if player doesn't exist (somehow)
        if (!foundPlayer) {return;}
        if (props.main) {
            foundPlayer.main_role = town;
        } else {
            foundPlayer.predicted_roles[props.listid] = town;
        }
        for (var player in players){
            if (player.id == foundPlayer.id){
                player = foundPlayer;
            }
        }
        localStorage.setItem("players",JSON.stringify(players))
        emit("close");
    }
</script>

<template>
    <input v-model="query" placeholder="Search" @input="repopulate">
    <h2>Towns</h2>
    <hr />
    <p v-if="loading">Loading data...</p>
    <p v-else-if="error">Error: {{ error }}</p>
    <ul v-if="!loading" class="grid grid-cols-4 lg:grid-cols-8 justify-items-center">
        <li v-for="town in towns" :key="town.id" @click="exit(town)">
            <img :src="`https://release.botc.app/resources/characters/${town.edition}/${town.id}_g.webp`" class="w-25">
            <p>{{ town.name }}</p>
        </li>
    </ul>
    <h2>Outsiders</h2>
    <hr />
    <p v-if="loading">Loading data...</p>
    <p v-else-if="error">Error: {{ error }}</p>
    <ul v-if="!loading" class="grid grid-cols-4 lg:grid-cols-8 justify-items-center">
        <li v-for="town in outsiders" :key="town.id" @click="exit(town)">
            <img :src="`https://release.botc.app/resources/characters/${town.edition}/${town.id}_g.webp`" class="w-25">
            <p>{{ town.name }}</p>
        </li>
    </ul>
    <h2>Minions</h2>
    <hr />
    <p v-if="loading">Loading data...</p>
    <p v-else-if="error">Error: {{ error }}</p>
    <ul v-if="!loading" class="grid grid-cols-4 lg:grid-cols-8 justify-items-center">
        <li v-for="town in minions" :key="town.id" @click="exit(town)">
            <img :src="`https://release.botc.app/resources/characters/${town.edition}/${town.id}_e.webp`" class="w-25">
            <p>{{ town.name }}</p>
        </li>
    </ul>
    <h2>Demons</h2>
    <hr />
    <p v-if="loading">Loading data...</p>
    <p v-else-if="error">Error: {{ error }}</p>
    <ul v-if="!loading" class="grid grid-cols-4 lg:grid-cols-8 justify-items-center">
        <li v-for="town in demons" :key="town.id" @click="exit(town)">
            <img :src="`https://release.botc.app/resources/characters/${town.edition}/${town.id}_e.webp`" class="w-25">
            <p>{{ town.name }}</p>
        </li>
    </ul>
    <h2>Travellers</h2>
    <hr />
    <p v-if="loading">Loading data...</p>
    <p v-else-if="error">Error: {{ error }}</p>
    <ul v-if="!loading" class="grid grid-cols-4 lg:grid-cols-8 justify-items-center">
        <li v-for="town in travellers" :key="town.id" @click="exit(town)">
            <img :src="`https://release.botc.app/resources/characters/${town.edition}/${town.id}.webp`" class="w-25">
            <p>{{ town.name }}</p>
        </li>
    </ul>
</template>