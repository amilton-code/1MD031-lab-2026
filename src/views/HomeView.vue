<template>
<div>
<header>
		<img src="https://i.pinimg.com/736x/d6/e7/30/d6e730d8e58d1f7dc21e98154e7d1a12.jpg" alt="Krusty Krab" id="header-img">
		<h1>Välkommen till ScaryBurgers</h1>
	</header>
	<main>
		<section id="order">
			<h2> Beställ hamburgare </h2>
			<p class="order-text">Tänk noga innan du beställer</p>
      <div class="burgers">
      <Burger v-for="burger in burgers"
            v-bind:burger="burger" 
            v-bind:key="burger.name"
            v-on:orderedBurger="addToOrder($event)"/>
        </div>
		</section>
		
		<section id="info">
			<h2>Information från kund</h2>
			<p>Här lämnar du in nödvändig information för leveransen</p>
			<h3>Leverans:</h3>
			<p>
    <label for="firstname">Full name</label><br>
    <input type="text" id="firstname" v-model="fn" required="required" placeholder="First- and last name">
    
</p>
<p>
	<label for="email">E-mail address</label><br>
    <input type="email" id="email" v-model="em" required="required" placeholder="E-mail address">
    
</p>

<p>
   <label for="recipient">Betalinformation</label><br>
   <select id="recipient" v-model="rcp">
       <option>Kortbetalning</option>
       <option>Swish</option>
       <option>Klarna</option>
       <option>Trustly</option>
       <option>Betala på plats</option>
   </select>
</p> <div>Kön</div>
<label><input type="radio" v-model="kön" value="vill-inte-delge">Vill inte delge</label>
<label><input type="radio" v-model="kön" value="man"> Man</label>
<label><input type="radio" v-model="kön" value="kvinna"> Kvinna</label>


		</section>
  <section id="mapsection">
    <p>Var god peka ut leveransplatsen på kartan</p>
  
    <div class="map-container">
      <div id="map" v-on:click="setLocation" style="background:url('/img/polacks.jpg');">
    
        <div id="dot" v-bind:style="{ left: location.x + 'px', top: location.y + 'px' }">
        T
      </div>
    </div>
  </div>
  <div>
<button type="submit" v-on:click="markDone">
  <img src="https://img.magnific.com/free-psd/juicy-cheeseburger-gourmet-burger-perfection_632498-25274.jpg?semt=ais_hybrid&w=740&q=80" style="width: 20px; height: 20px;">
  Beställ
</button>
</div>
</section>
	</main>

	<footer>
           <p>Copyright &copy; ScaryBurgers. All rights reserved</p>
	<hr>
       </footer>
</div>

</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'
import menu from '../assets/menu.json'
const socket = io("localhost:3000");

  function MenuItem(name,image, ingredients, allergies) {
    this.name= name
    this.image=image
    this.ingredients=ingredients
    this.allergies=allergies
  }
  const menuItems = [
      new MenuItem("The Crabby Patty", "https://i.ytimg.com/vi/k5e1HPeusiA/hqdefault.jpg", "Hemligt", "Laktos, Gluten, Ägg"),
      new MenuItem("Mr Burgare", "https://t4.ftcdn.net/jpg/10/92/90/11/360_F_1092901172_JSw3e1yHiqf8QwKZoVeEnMQn3uA0HPLI.jpg", "Kärlek", "Inga"),
      new MenuItem("Dr Burgare", "https://img.magnific.com/premium-vector/monster-burger-with-teeth-tongue-cartoon-illustration_2296-434.jpg?semt=ais_hybrid&w=740&q=80", "RAÆAAH", "Inga")
  ];


export default {
  name: 'HomeView',
  components: {
    Burger
  },

 data: function () {
  return {
    burgers: menu,
    fn: "",
    em: "",
    rcp: "Betala på plats",
    kön: "vill-inte-delge",
    orderedBurgers: {},
    location: { x: 0,
            y: 0
          }
  }
  
 },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    addToOrder: function (event) {
  this.orderedBurgers[event.name] = event.amount;
    },
    setLocation: function (event) {
      var offset = {x: event.currentTarget.getBoundingClientRect().left,
                  y: event.currentTarget.getBoundingClientRect().top};
    this.location = { x: event.clientX - 10 - offset.x,
                      y: event.clientY - 10 - offset.y };  
    },
    
        markDone: function () {
          socket.emit("addOrder", {
            orderId: this.getOrderNumber(),
            location: this.location,
            orderItems: this.orderedBurgers,
            name: this.fn,
            email: this.em,
            payment: this.rcp,
            gender: this.kön,
            burgers: this.orderedBurgers
            });
    }
  }
}
</script>

<style>
   @import url('https://fonts.googleapis.com/css2?family=Agbalumo&family=Cormorant:wght@700&display=swap');
  
  .map-container {
    width: 100%;
    height: 540px;
    overflow:scroll;
  }
  
   #map {
    position: relative;
    width: 1920px;
    height: 1078px;
    background-color: red;
    cursor: crosshair;
  }
  #dot {
    position: absolute;
    background: black;
    color: white;
    border-radius: 10px;
    width:20px;
    height:20px;
    text-align: center;
  }
  

body {
    font-size: 12pt;
    font-family: 'Times New Roman';
}

p {
    color: rgb(255, 0, 0);
}
.order-text {
    color: inherit;
}


h1 {
    font-family: 'Cormorant', serif;
    font-size: 36pt;
    position:absolute;
}
main, header, footer, nav ul {
    max-width: 70rem;
    margin: 0 auto 0 auto;
}
main {
    background-color: rgb(255, 255, 255);
    max-width: 70rem;
}

/* nav ul li {
    display: inline-block;
    background-color: grey;
    padding: 1em;
    margin: 1em;
} */

header h1 {
    width:40rem;
    margin: 0 auto;
    text-align: center;
    padding: 30px;
    margin-top: -390px;
}

nav ul {
    display: grid;
    grid-template-columns: repeat(auto-fill, 9.25em);
    gap: 1em;
    padding: 0;
}

nav li {
    display: block;
    background-color: grey;
    padding: 1em;
}

.Very-good {
    color: green;
}

.Master {
    color: green;
    font-weight: bold;
}
.ingredient {
  text-transform: uppercase;
   color:rgb(255, 0, 0);
}


#order {
    background-color: rgb(0, 0, 0);
    color: rgb(255, 255, 255);
}

#info {
    
}
button:hover {
   background-color : rgb(255, 0, 0);
}

section {
    margin: 10px;
    border: 2px dotted currentColor;
    padding: 5px;
}

button {
    margin: 10px;
}

.burgers {
    display: grid;
    grid-template-columns: 33% 33% 33%;
    gap: 10px;
}


header {
    padding: 0 10px;
    margin: 10px auto;
    max-width: 70rem;
    box-sizing: border-box;
    height: 300px;
    overflow: hidden;
    
}

#header-img {
    opacity: 0.5;
    width: 100%;
    height: auto;
}
</style>