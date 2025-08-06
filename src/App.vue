<template>
  <div id="app">
    <Navbar />
    <MainContent />
  </div>
</template>

<script>
import Navbar from './components/Navbar.vue'
import MainContent from './components/MainContent.vue'

export default {
  name: 'App',
  components: {
    Navbar,
    MainContent,
  }
}
</script>

<style>
@import "tailwindcss";

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell', sans-serif;
}

#app {
  min-height: 100vh;
  background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 50%, #bae6fd 100%);
  position: relative;
  overflow-x: hidden;
}

#app::before {
  content: '';
  position: absolute;
  top: 0;
  left: -20%;
  width: 40%;
  height: 100%;
  background: linear-gradient(45deg, rgba(34, 197, 94, 0.1) 0%, rgba(59, 130, 246, 0.1) 100%);
  border-radius: 50%;
  z-index: 0;
}

#app::after {
  content: '';
  position: absolute;
  top: 20%;
  right: -15%;
  width: 30%;
  height: 60%;
  background: linear-gradient(225deg, rgba(168, 85, 247, 0.1) 0%, rgba(236, 72, 153, 0.1) 100%);
  border-radius: 50%;
  z-index: 0;
}
</style>