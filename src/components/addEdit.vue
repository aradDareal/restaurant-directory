<template>
    <div v-for="restaurant in restaurants" :key="index">
        <h1>{{ restaurant.name }}</h1>
        <h3>{{ restaurant.desc }}</h3>
        <h3>{{ restaurant.type }}</h3>
        <h3>{{ restaurant.loca }}</h3>
        <button @click="goBack">Go Back</button>
    </div>
</template>

<script>
export default {
    props: ['restaurants'],
    data() {
        return {
        }
    },
    methods: {
        goBack() {
            this.$emit('GoBack')
        }
    }
}
</script>