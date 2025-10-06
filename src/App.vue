<template>
  <v-app>
    <v-app-bar color="primary" dark>
      <v-toolbar-title>⚡ Aramis Starter</v-toolbar-title>
      <v-spacer></v-spacer>
      <v-btn variant="text" to="/">Home</v-btn>
      <v-btn variant="text" to="/about">About</v-btn>
    </v-app-bar>

    <v-main>
      <RouterView />
    </v-main>
  </v-app>
</template>

<script setup lang="ts"></script>
