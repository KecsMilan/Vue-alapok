<script setup>

import CartButton from './CartButton.vue';

defineProps({
    guitar: {
        type: Object,
        required: true
    }
})

</script>

<template>
    <div class="main">
        <div class="title">
            <h2 style="font-family: 'Raleway';">{{ guitar.title }}</h2>
        </div>
        <div class="content">
            <p lang="en" style="border-left: 3px solid; padding-left:20px; hyphens: auto;text-align: justify;"><span style="font-size: 40px;">{{ guitar.description[0] }}</span>{{ [...guitar.description].splice(1, guitar.description.length-1).join("") }}</p>
            <p style="font-size: 20px;">Price: <span style="font-weight: 700;font-size: 25px">$ {{ guitar.price.toFixed(2) }}</span></p>
            <p >{{ "⭐".repeat(guitar.rating) }} {{ "✩".repeat(5-guitar.rating) }}  [{{ guitar.rating }}]</p>
            <p style="color:green; font-size: 24px" v-if="guitar.stock > 5">In stock</p>
            <p style="color:orange; font-size: 24px" v-if="guitar.stock < 3 && guitar.stock > 0">Last chance, only {{ guitar.stock }} left</p>
            <p style="color:red; font-size: 24px" v-if="guitar.stock <= 0">Out of stock</p>
        </div>
        <CartButton :guitar="guitar"/>
    </div>
</template>

<style scoped>

@import url('https://fonts.googleapis.com/css2?family=Raleway:ital,wght@0,100..900;1,100..900&display=swap');

.main {
    height: 100px;
    padding-left: 10px;
}
</style>