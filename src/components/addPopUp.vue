<template>
    <div class="form">
        <h1>Add Your Restaurant</h1>
        <div class="info">
            
            <input v-model="information.name" type="text" placeholder="Restaurant's Name">
            <input v-model="information.desc" type="text" placeholder="Restaurant's Descriptions">
            <input v-model="information.loca" type="text" placeholder="Restaurant's Location">
            <select v-model="information.type">
                <option value="italic">Italic</option>
                <option value="chinese">Chinese</option>
                <option value="iranian">Iranian</option>
                <option value="fastfood">Fastfood</option>
                <option value="other">Other</option>
            </select>
            <button class="subToMain" @click="submit">Submit</button>
            <button class="backToMain" @click="$emit('closePopUp')">Go Back</button>
        </div>
    </div>
    <!-- <p>{{ information.name }}</p>
    <p>{{ information.desc }}</p>
    <p>{{ information.loca }}</p>
    <p>{{ information.type }}</p> -->
</template>

<script>
export default {
    data() {
        return {
            information: {
                name: '',
                desc: '',
                loca: '',
                type: 'iranian'
        }
        }
    },
    methods: {
        submit() {
            const data = {
                name: this.name,
                type: this.type,
                loca: this.loca,
                desc: this.desc,
                id: this.id
            }
            this.$emit('subRest', this.information, data)
        }
    }
}

</script>

<style>

.form h1 {
    color: black;
}

.form div {
    margin: 0;
    padding: 0;
}

.form {
    border: solid 1px black;
    border-radius: 0.4rem;
    text-align: center;
    background: white;
    position: fixed;
    top: 46%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 40%;
    height: 80%;

    display: flex;
    flex-direction: column;
    justify-content: space-around;
}

div.info {
    height: 50%;
}

.info {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    padding: 10rem;
}

input {
    background: white;
    border: 1px solid black;
    padding: 0.5rem 40%;
    min-width: 10rem;
    padding-left: 1rem;
    border-radius: 0.4rem;
}

input::placeholder {
    text-align: left;
    color: grey;
}

select {
    background: white;
    border: 1px solid black;
    padding: 0.5rem 40%;
    padding-left: 1rem;
    border-radius: 0.4rem;
    color: grey;
}

.info button {
    background: white;
    color: blue;
    border: 1px solid blue;
    padding: 0.5rem 2rem;
    border-radius: 0.4rem;
}

.info .subToMain {
    margin-top: 2rem;
    padding: 0.5rem 2.3rem;
    color: white;
    background: blue;
    border: 1px solid white;
    font-weight: bold;
}

.info .backToMain {
    margin-top: 0;
}

</style>