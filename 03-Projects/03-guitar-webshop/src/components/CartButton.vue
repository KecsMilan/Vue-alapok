<script setup>

import { ref } from 'vue'

defineProps({
    guitar:{
        type: String,
        required: true
    }
})

const count = ref(0)

const handleDecrease = () => {
    if(count.value > 0) count.value--;
}

const handleIncrease = () => {
    count.value++;
}

const handleCartButtonClick = () => {
    
}

</script>

<template>
<div class="cart">
    <div class="cartManage">
        <button id="minus" @click="handleDecrease()">-</button>
        <input v-model="count" type="text" name="" id="">
        <button id="plus" @click="handleIncrease()">+</button>
    </div>
</div>
<div class="cartAdd">
    <button id="add-to-cart" @click=handleCartButtonClick()>Add to cart</button>
</div>
</template>

<style scoped>

.cartManage button {

}

input {
    width: 5ch;
    padding: 0.5rem;
    border: 0px;
    text-align: center; 
}

#minus {
    background-color: rgb(245, 47, 21);
}

#plus {
    background-color: rgb(74, 228, 74);
}

#minus, #plus {
    border: 0px;
    height: 40px;
    width: 45px;
    font-size:20px;
    text-align: center;
    font-weight: bold;
}

button {
    padding: 0.25rem 1rem;
    border-radius: 8px;
}

#add-to-cart {
    margin-top:20px;
    width: 120px;
    background-color: rgb(8, 126, 236);
    color: white;
    border: 0px;
    padding:10px;
    font-size:16px
}

</style>
