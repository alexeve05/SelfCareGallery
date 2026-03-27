<template>
<div v-if="item" class="overlay" @click.self="$emit('close')">
    <div class="modal" :class="`modal-${index}`">
        <div class="modal-header">
            <h2>{{ item.title }}</h2>
            <button class="close-button" @click="$emit('close')">&times;</button>
        </div>
        <ul class="steps">
            <li v-for="(step, index) in item.steps" :key="index">
                • {{ step }}
            </li>
        </ul>
        <p class="time">Time: {{ formatTime(item.time) }}</p>
    </div>
</div>
</template>

<script setup>
const props = defineProps({
    item: Object,
    index: Number
})
const formatTime = (time) => {
    if(time <= 10) return `${time} min`
    if(time <= 30) return `${time} min`
    return `${time}+ min`
}
</script>

<style>
.overlay{
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.35);
    backdrop-filter: blur(6px);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1000;
    animation: fadeIn 0.3s ease;
}
.modal{
    background: #fdfcfa;
    padding: 30px;
    border: 1px solid rgba(0,0,0,0.05);
    border-radius: 20px;
    width: 300px;
    max-width: 90%;
    box-shadow: 0 10px 30px rgba(0,0,0,0.08);
    animation: popIn 0.3s ease;
}
.modal-header{
    display: flex;
    justify-content: space-between;
    align-items: center;
}
.modal-header h2{
    font-family: 'DM Sans';
    font-size: 1.2rem;
    font-weight: 500;
    text-shadow:
        1px 1px 0 #cfcece,
        2px 2px 0 #cfcece;
}
.modal-0, .modal-4{
    border: 4px solid #ffb6c1;
}
.modal-1, .modal-5{
    border: 4px solid #cbb7ff;
}
.modal-2, .modal-7{
    border: 4px solid #a7d8ff;
}
.modal-3, .modal-6{
    border: 4px solid #b8f2d6;
}
.close-button{
    background: none;
    border: none;
    font-size: 1.5rem;
    cursor: pointer;
    color: #888;
}
.close-button:hover{
    color: #333;
}
.steps{
    margin: 20px;
    list-style: none;
    padding: 0;
}
.steps li{
    font-family: 'Sour Gummy';
    margin-bottom: 8px;
    font-size: 0.9rem;
    line-height: 1.5;
    text-shadow:
        1px 1px 0 #cfcece,
        2px 2px 0 #cfcece;
}
.time{
    font-family: 'Gaegu';
    font-size: 0.8rem;
    color: #777;
    text-shadow:
        1px 1px 0 #cfcece,
        2px 2px 0 #cfcece;
}
@keyframes fadeIn{
    from {opacity: 0;}
    to {opacity: 1;}
}
@keyframes popIn{
    from {
        transform: scale(0.95);
        opacity: 0;
    }
    to {
        transform: scale(1);
        opacity: 1;
    }
}
</style>