<script setup>
import { useGuitarStore } from '@/store/guitars';
import { onMounted } from 'vue';
import GuitarItem from './GuitarItem.vue';

const { guitars, fetchGuitars } = useGuitarStore();

onMounted(async () => {
    await fetchGuitars()
})

</script>

<template>
    <div class="wrapper">
        <div class="guitars">
            <GuitarItem v-for="guitar in guitars" :key="guitar.id" :guitar="guitar"/>
        </div>
    </div>
</template>

<style scoped>

.wrapper {
    display:flex;
    align-items: center;
    justify-content: center;
}

</style>