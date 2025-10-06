<template>
  <v-container class="text-center mt-10">
    <h1 class="mb-4">Home Page</h1>
    <v-card class="mx-auto pa-6" max-width="400">
      <v-card-text>
        <p>Count: {{ count }}</p>
        <p>Double: {{ double }}</p>
      </v-card-text>
      <v-card-actions class="justify-center">
        <v-btn color="primary" @click="increment">Increment</v-btn>
      </v-card-actions>
    </v-card>
  </v-container>
</template>

<script setup lang="ts">
import { useCounter } from '@/composables/useCounter'
const { count, double, increment } = useCounter()
</script>
