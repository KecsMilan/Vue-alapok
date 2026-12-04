<script setup>

import { ref, watch } from 'vue'

const props = defineProps({
    guitar:{
        type: Object,
        required: true
    }
})

const count = ref(0)

watch(count, () => {
    const minCount = 0
    const maxCount = props.guitar.stock
    if(count.value < minCount){
        count.value = minCount
    } else if (count.value > maxCount) {
        count.value = maxCount
    }
})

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
    <div class="amountManage">
        <button id="minus" @click="handleDecrease()">-</button>
        <input v-model="count" type="text" name="" id="">
        <button id="plus" @click="handleIncrease()">+</button>
    </div>
    <div class="cartAdd">
        <button id="add-to-cart" @click=handleCartButtonClick()>Add to cart</button>
    </div>
</div>
</template>

<style scoped>

.cart {
    display:flex;
    align-items: center;
    justify-content: space-between;
}

input {
    width: 5ch;
    padding: 0.5rem;
    border: 0px;
    text-align: center;
    font-size: 15px; 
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
    cursor: pointer;
}

button {
    padding: 0.25rem 1rem;
    border-radius: 8px;
}

#add-to-cart {
    width: 120px;
    background-color: rgb(8, 126, 236);
    color: white;
    border: 0px;
    padding:10px;
    font-size:16px;
    margin-left: 40px;
    transition: box-shadow 0.33s, transform 0.33s;
}

#add-to-cart:hover {
    box-shadow: rgba(4, 101, 167,0.68) 0.21px 0.21px 7px;
    transform: scale(1.03);
    cursor:pointer
}


</style>
