<script setup>
import { ref } from 'vue';

const error = ref(false);

const props = defineProps({
  pid: {
    type: Number,
    required: true
  }
})

const players = $cookies.get('players') || [];

const foundPlayer = players.find((p) => p.id == props.pid);

const player = ref(foundPlayer);

if (!foundPlayer){error.value = true;}

</script>

<template>
  <p v-if="error">error</p>
    <div v-else-if="player">
        <p>{{ player.name }}</p>
    </div>
  <p v-else>loading..</p>
</template>