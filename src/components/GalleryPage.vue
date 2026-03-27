<template>
<div class="gallery">
    <div
    v-for="(item, index) in filteredItems"
    :key="item.title"
    class="card"
    :class="`card-${index}`"
    @click="$emit('open-modal', item, index)"
    >
        <img :src="`/images/${item.image}`"/>
        <h3>{{ item.title }}</h3>
        <p>{{ formatTime(item.time) }}</p>
        </div>
    </div>
</template>

<script setup>
import {ref, onMounted, computed} from 'vue'
const items = ref([])
onMounted(async () => {
    const res = await fetch('/data.json')
    items.value = await res.json()
})
const formatTime = (time) => {
    if(time <= 10) return `${time} min ~ quick`
    if(time <= 30) return `${time} min ~ reset`
    return `${time}+ min ~ full`
}
const filteredItems = computed(() => {
    if(!props.filter || props.filter === 'all') return items.value
    if(props.filter === '5'){
        return items.value.filter(item => item.time <= 5)
    }
    if(props.filter === '15'){
        return items.value.filter(item => item.time >= 15 && item.time <= 29)
    }
    if(props.filter === '30+'){
        return items.value.filter(item => item.time > 30)
    }
})
const props = defineProps({
    filter: String
})
</script>

<style>
.gallery{
    display: grid;
    grid-template-columns: repeat(auto-fit, 220px);
    gap: 20px;
    padding: 20px;
    transition: all 0.3s ease;
    justify-content: center;
    max-width: 1200px;
    margin: 0 auto;
}
.card{
    background: white;
    border-radius: 16px;
    backdrop-filter: blur(4px);
    padding: 12px;
    cursor: pointer;
    transition: all 0.3s ease;
    box-shadow: 0 4px 12px rgba(0,0,0,0.05);
}
.card:hover{
    transform: translateY(-5px);
    box-shadow: 0 8px 25px rgba(0,0,0,0.08);
}
.card img{
    transition: transform 0.3s ease;
    border-radius: 12px;
    border: 2px solid rgba(255,255,255,0.6);
}
.card:hover img{
    transform: scale(1.03);
}
img{
    width: 100%;
    border-radius: 12px;
}
h3{
    margin-top: 10px;
    font-size: 1rem;
    font-weight: 500;
}
p{
    font-family: 'Gaegu';
    font-size: 0.8rem;
    color: #999;
}
.card-0{
    background: linear-gradient(135deg, #f8cedb, #fff);
}
.card-1{
    background: linear-gradient(135deg, #e1d7ff, #fff);
}
.card-2{
    background: linear-gradient(135deg, #c7e5ff, #fff);
}
.card-3{
    background: linear-gradient(135deg, #d0ffe7, #fff);
}
.card-4{
    background: linear-gradient(135deg, #f8cedb, #fff);
}
.card-5{
    background: linear-gradient(135deg, #e1d7ff, #fff);
}
.card-6{
    background: linear-gradient(135deg, #d0ffe7, #fff);
}
.card-7{
    background: linear-gradient(135deg, #c7e5ff, #fff);
}
</style>