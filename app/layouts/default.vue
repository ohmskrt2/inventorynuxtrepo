<template>
  <v-app>
    <!-- App Bar -->
    <v-app-bar color="primary" density="compact">
      <template #prepend>
        <v-app-bar-nav-icon />
      </template>

      <v-app-bar-title>Gary</v-app-bar-title>

      <template #append>
        <v-btn icon="mdi-dots-vertical" />
      </template>
    </v-app-bar>

    <!-- Navigation Drawer -->
    <v-navigation-drawer expand-on-hover permanent rail>
      <v-list>
        <v-list-item
          prepend-avatar="https://randomuser.me/api/portraits/women/85.jpg"
          title="Sandra Adams"
          subtitle="sandra_a88@gmail.com"
        />
      </v-list>

      <v-divider />

      <v-list density="compact" nav>
        <v-list-item
          prepend-icon="mdi-folder"
          title="Category"
          to="/category"
        />
        <v-list-item
          prepend-icon="mdi-warehouse"
          title="Inventory"
          to="/inventory"
        />
        <v-list-item
          prepend-icon="mdi-account"
          title="User"
          to="/user"
        />
      </v-list>
    </v-navigation-drawer>

    <!-- Page Content -->
    <v-main>
      <router-view />
    </v-main>
  </v-app>
</template>
