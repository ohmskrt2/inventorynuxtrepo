<template>
    <div>
        <v-card
    title="Nutrition"
    flat
  >
    <template v-slot:text>
      <v-text-field
        v-model="search"
        label="Search"
        prepend-inner-icon="mdi-magnify"
        variant="outlined"
        hide-details
        single-line
      ></v-text-field>
    </template>

    <v-data-table
      :headers="headers"
      :items="desserts"
      :search="search"
    ></v-data-table>
  </v-card>
    </div>
</template>
<script lang="ts" setup>
import { ref } from 'vue'

  const search = ref('')
  const headers = [
    
   
   
    { key: 'category_name', title: 'categories' },
    { key: 'description', title: 'description' },
   
  ]
  
</script>