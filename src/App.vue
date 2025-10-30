<template>
  <div id="app">
    <login v-if="!isLoggedIn" @loginSuccess="isLoggedIn = true" /><!-- SOAL: tambahkan tag html sebelum directive berupa variabel yang di import di bagian script-->
    <dashboard v-else @logout="isLoggedIn = false" /><!-- SOAL: tambahkan tag html sebelum directive berupa variabel yang di import di bagian script-->
  </div>
</template>

<script>
import login from './components/UserLogin.vue'; //SOAL: Definisikan variabel import
import dashboard from './components/UserDashboard.vue'; //SOAL: Definisikan variabel import

export default {
  name: 'App',
  components: {
    // SOAL: panggil components yang akan digunakan
    login,
    dashboard
  },
  data() {
    return {
      isLoggedIn: false
    };
  }
};
</script>

<style>
body {
  font-family: Arial, sans-serif;
}
</style>