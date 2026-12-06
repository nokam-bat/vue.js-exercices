<script>

export default {
  name: 'Status',

  props: {
    'age': Number, 
    'anneeslider': Number
  },

  data() {
    return {
      mariee: false,
      anneeMariage: 0
    }
  },

  methods: {
    isSenior(age) {
      return age >= 40
    },

    setAnneeMariage() {
      this.anneeMariage = this.mariee ? this.anneeslider : 0
      console.log("Année mariage devient", this.anneeMariage)
      this.$emit('set-annee-mariage', this.anneeMariage)
    }
  }
}
</script>

<template>
  <form>
    <label for="fsenior">Senior</label>
    <input id="fsenior" type="checkbox" :checked="isSenior(this.age)" disabled />

    &nbsp; &nbsp;

    <label for="fmarried">Marié(e)</label>
    <input id="fmarried" type="checkbox" v-model="mariee" v-on:change="setAnneeMariage" />

    &nbsp; &nbsp;

    Année mariage: {{ anneeMariage }}
  </form>
</template>
