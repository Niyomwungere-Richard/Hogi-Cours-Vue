<!-- <template lang="pug">
<h1>Bienvenue dans Mon Cours Sur Vue.Js</h1>

<button @:click.once="func">Clique Ici </button>

<div @:click ="func">

<button @:click.stop="func">Cliquer Encore (stop) </button>

</div>
<form @:submit.prevent="onSumit">
    <label for="text">Texte :</label>
    <input type="text" id="text" name="text">
    <button type="submit">Envoyer</button>    
</form>

<button @:click.capture="func">Cliquer ici</button>
<button @:click.self="func">Cliquer ici(Self)</button>
<button @:click.passive="func">Scroll</button>

</template>
<script>

export default{
    methods: {
        func(){
            console.log('Hello Richard');
        },
        onSumit() {
            console.log('Formulaire soumis'); 
        }
   },
}


</script>


<style>

</style> -->



<!-- Utilisation des v-Model -->
 <template >

    //- <input type="text" id="text" v-model="valeur" >
    //- <p>{{valeur}}</p>

    <h2 class="text-blue">Coucou depuis le Composant </h2>

  
</template>

<script >

// import { ref } from "vue"
// const valeur = ref('') 
export default{
    methods:{
        SommeFunc() {
            alert('Fonction du composant enfant Appele');
            
         }
    },
}

</script>

<style>


p{
    font-size:3rem;
}
</style>