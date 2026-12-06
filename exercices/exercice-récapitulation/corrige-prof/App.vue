<script>
import Status from './components/Status.vue';

export default {
  name: 'App',

  components: {
    Status
  },
  data() {
    return {
      prenom: 'Mary',
      nom: 'Dupont',
      formation: 'CFC',
      anneeNaissance: 2005,
      anneeProjection: new Date().getFullYear(),
      anneeMariageRecue: 0,
    }
  },
  computed: {
    anneeRetraite() {
      return this.anneeNaissance + 65;
    },

    ageProjection() {
      return this.anneeProjection - this.anneeNaissance;
    }
  }
}
</script>

<template>
  <h1>Simulation de carrière</h1>

  <Status :age="ageProjection" :anneeslider="anneeProjection" @set-annee-mariage="anneeMariageRecue = $event" />

  <h2>{{ prenom }} {{ nom }}</h2>
  <h5> Année de naissance : {{ anneeNaissance }} <span v-if="anneeMariageRecue>0"><br> Année de mariage : {{anneeMariageRecue}} </span> </h5>


  <input type="range" v-model.number="anneeProjection" :min="new Date().getFullYear()" :max=anneeRetraite>


  <h3>Age de {{ prenom }} {{ nom }} en {{ anneeProjection }}</h3>
  <h2>{{ ageProjection }} ans </h2>

</template>