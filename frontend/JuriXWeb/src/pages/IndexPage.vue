<template>
  <q-page class="flex flex-center">
    <div class="q-gutter-sm">
      <!-- Main Layout -->
      <q-btn label="Naslovnica" to="/" exact />
      <q-btn label="O nama" to="/onama" />
      <q-btn label="Cjenik" to="/cjenik" />
      <q-btn label="Eventi" to="/eventi" />
      <q-btn label="Kontakt" to="/kontakt" />
      <q-btn label="Rezervacija" to="/rez" />

      <!-- Auth Layout -->
      <q-btn label="Prijava" to="/auth/auth_login" color="primary" />
      <q-btn label="Registracija" to="/auth/auth_register" color="primary" />
      <q-btn label="Profil" to="/auth/auth_profil" color="primary" />
    </div>
  </q-page>
</template>

<script setup>
//
</script>
