<template>
  <q-layout view="hHh lpR fFf">
    <q-header elevated class="bg-green-9 text-white">
      <q-toolbar>
        <q-toolbar-title class="text-subtitle1 text-weight-medium">
          Cistude d'Europe – Centre-Val de Loire
        </q-toolbar-title>
      </q-toolbar>
    </q-header>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup lang="ts">
defineOptions({ name: 'MainLayout' });
</script>
