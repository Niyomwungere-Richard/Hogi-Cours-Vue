<script>
import MonComposant from './components/MonComposant.vue';

export default {
  components: {
    MonComposant
  },
  methods: {
    callChild() {
      this.$refs.child.SommeFunc();
    }
  }
}
</script>

<template>
  <h1>Bienvenue dans Mon Cours Sur Vue.Js</h1>
  <MonComposant ref="child" />
  <button @click="callChild">Appeler Fonction</button>
</template>

<style scoped>
h1 {
  color: blue;
}
</style>