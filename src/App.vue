<template>
  <!-- Main app title -->
  <h1> {{ title }} </h1>
  <p> This is a custom event </p>

  <!-- First modal, which is shown when the 'showModal' data property is true -->
  <teleport to=".modals" v-if="showModal">
    <modal theme="sale" @close="toggleModal">
      <!-- The 'links' slot allows us to pass a specific template for links into the modal component -->
      <template v-slot:links>
        <a href="#">Sign up now</a>
        <a href="#">More info</a>
      </template>
      <!-- This is the default slot content for the modal -->
      <h1>Ninja Giveaway</h1>
      <p>Grab your ninja swag for half the price</p>
    </modal>  
  </teleport>
  <div v-if="showModal">
    <!-- The custom 'modal' component. The 'theme' prop is empty, and the '@close' event handler calls 'toggleModal' -->
    <modal theme="" @close="toggleModal">
      <!-- The 'links' slot allows us to pass a specific template for links into the modal component -->
      <template v-slot:links>
        <a href="#">Sign up now</a>
        <a href="#">More info</a>
      </template>
      <!-- This is the default slot content for the first modal -->
      <h1>Ninja Giveaway</h1>
      <p>Grab your ninja swag for half the price</p>
    </modal>
  </div>

  <!-- Second modal, which is shown when the 'showModalTwo' data property is true -->
  <div v-if="showModalTwo">
    <!-- This is the same modal component, but it has different content passed to its default slot -->
    <modal @close="toggleModalTwo">
      <!-- The default slot content for the second modal -->
      <h1>Sign up for the Newsletter</h1>
      <p>Get the latest updates and offers directly to your inbox!</p>
    </modal>
  </div>

  <!-- Button to open the first modal. The '@click.alt' event modifier means it only fires when the Alt key is also pressed. -->
  <button @click.alt="toggleModal">Open Modal (alt)</button>

  <!-- New button to open the second modal. The '@click' event handler calls the new 'toggleModalTwo' method. -->
  <button @click="toggleModalTwo">Open Modal Two</button>
</template>

<script>
// The challenge was to create an extra button to open a different modal
// using the same modal component but passing in a different template (slot)
// and using a different method (e.g toggleModalTwo) and data (e.g showModalTwo) to control the second modal.

// Importing the Modal component from its location
import Modal from './components/Modal.vue'

export default {
  name: 'App',
  components: {
    Modal // Registering the Modal component for use in this component
  },
  data() {
    return {
      // Data properties for the component
      title: 'Welcome to Your Vue.js App',
      showModal: false, // Controls the visibility of the first modal
      showModalTwo: false // New data property to control the visibility of the second modal
    }
  },
  methods: { 
    // Method to toggle the visibility of the first modal
    toggleModal() {
      this.showModal = !this.showModal;
    },
    // New method to toggle the visibility of the second modal
    toggleModalTwo() {
      this.showModalTwo = !this.showModalTwo;
    }
  }
}
</script>

<style>
#app .modals {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
h1 {
  border-bottom: 1px solid #ccc;
  padding-bottom: 10px;
  display: inline-block;
  font-size: 24px;
  font-weight: normal;
  color: #42b983;
}
</style>
