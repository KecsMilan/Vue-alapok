<script setup>

import GuitarImage from './GuitarImage.vue';
import GuitarDetail from './GuitarDetail.vue'

defineProps({
    guitar: {
        type: Object,
        required: true
    }
})

</script>

<template>
    <div class="container">
        <div class="left-column">
            <GuitarImage :title="guitar.title"/>
        </div>
        <div class="right-column">
            <GuitarDetail 
            :title="guitar.title" 
            :price="guitar.price" 
            :description="guitar.description"
            :rate="guitar.rating"
            :stock="guitar.stock"/>
        </div>
    </div>
</template>

<style scoped>

.container {
    display:flex;
    gap: 20px;
    margin-bottom:50px;
    box-shadow: rgba(4, 101, 167,0.33) 0.11px 0.11px 5px;
    border-radius: 10px;
}

.left-column {
    display: flex;
    align-items: center;
    justify-content: center;
}

.right-column {
    width: 500px;
    padding-right:30px;
}

</style>