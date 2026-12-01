<template>
  <div>

    <div class="burger-item">
			
			<h2>{{ burger.name }}</h2>
			<img :src="burger.image" :alt="burger.name" style="width: 200px; height: 200px;" />
			<dl>
    			<dt class="ingredient">Allergier</dt>
   				<dd>{{burger.allergies}}</dd>
  
    		<dt class="ingredient">Ingredienser</dt>
    		<dd>{{burger.ingredients}}</dd>

        <dt class="ingredient">Antal beställda</dt>
        <dd>{{ amountOrdered }}</dd>
			</dl>
      <button type="submit" v-on:click="addBurger">
        <img src="https://img.magnific.com/free-psd/juicy-cheeseburger-gourmet-burger-perfection_632498-25274.jpg?semt=ais_hybrid&w=740&q=80" style="width: 10px; height: 10px;">
        Lägg till antal</button>
      <button type="submit" v-on:click="removeBurger" :disabled="amountOrdered <= 0">
        <img src="https://img.magnific.com/free-psd/juicy
-cheeseburger-gourmet-burger-perfection_632498-25274.jpg?semt=ais_hybrid&w=740&q=80" style="width: 10px; height: 10px;">
        Ta bort antal</button>
</div>
  </div>
</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },
  data: function () {
    return {
      amountOrdered: 0,
    }
  },
  methods: {
    addBurger: function () {
      this.amountOrdered += 1;
      this.$emit('orderedBurger', { 
        name: this.burger.name, 
        amount: this.amountOrdered 
      });
    },
    removeBurger: function () {
      if (this.amountOrdered > 0) {
        this.amountOrdered -= 1;
        this.$emit('orderedBurger', { 
          name: this.burger.name, 
          amount: this.amountOrdered
        });
      }
    }
  }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>

.burger-item {
    padding: 15px;
}

.ingredient {
   color:rgb(255, 0, 0)
}
.burgers {
    display: grid;
    grid-template-columns: 33% 33% 33%;
    gap: 10px;
}
</style>