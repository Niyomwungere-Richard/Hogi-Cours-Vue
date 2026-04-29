<template>

    <h2>Message depuis Mon Composant</h2>

     <p> {{ message.toUpperCase()}} </p> 
    <p> {{ message }} </p> 
    <p> Mon nom est : {{ name }} </p>
    <p> Mes prénoms sont : {{ prenoms }} </p>
    <p> J'ai {{ age }} ans </p>
    <p> Ma profession est : <span v-html="profession"></span> </p>
    <p> Voila le resultat de ma fonction :{{calc(5,5)}}</p>
    <p> Fonction de concatenation :{{ func() }}</p>

</template>

<script>
export default {
    data() {
        return {
            message: "Bonjour, je suis un message depuis Mon Composant!",
            name: "Richard Niyomwungere",
            prenoms: "Programmeur",
            age: 30,
          
        } 
    },
    methods:{
        calc(a,b) {
            return a * b;
            
        },
        func() {

            return this.name + " " + this.prenoms;
            
        }
        }
}
</script>

<style>


</style>