<script setup>

import CartButton from './CartButton.vue';

defineProps({
    title: {
        type: String,
        required: true
    },
    price: {
        type: String,
        required: true,
        
    },
    description: {
        type: String,
        required: true
    },
    rate: {
        type: Number,
        required: true
    },
    stock: {
        type: Number,
        required: true
    }
})

</script>

<template>
    <div class="main">
        <div class="title">
            <h2 style="font-family: 'Raleway';">{{ title }}</h2>
        </div>
        <div class="content">
            <p lang="en" style="border-left: 3px solid; padding-left:20px; hyphens: auto;text-align: justify;">{{ description }}</p>
            <p style="font-size: 20px;">Price: <span style="font-weight: 700;font-size: 25px">$ {{ price }}</span></p>
            <p >{{ "⭐".repeat(rate) }} {{ "✩".repeat(5-rate) }}  [{{ rate }}]</p>
            <p style="color:green; font-size: 24px" v-if="stock > 5">In stock</p>
            <p style="color:orange; font-size: 24px" v-if="stock < 3 && stock > 0">Last chance, only {{ stock }} left</p>
            <p style="color:red; font-size: 24px" v-if="stock <= 0">Out of stock</p>
        </div>
        <CartButton/>
    </div>
</template>

<style scoped>

@import url('https://fonts.googleapis.com/css2?family=Raleway:ital,wght@0,100..900;1,100..900&display=swap');

.main {
    height: 100px;
    padding-left: 10px;
}
</style>