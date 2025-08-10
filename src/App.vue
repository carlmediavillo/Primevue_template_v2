<template>
  <div class="min-h-screen flex flex-col bg-surface-50 dark:bg-surface-900">
    <header
      class="sticky top-0 z-10 border-b border-surface-200 dark:border-surface-800 bg-white/70 dark:bg-surface-900/70 backdrop-blur">
      <div class="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between">
        <RouterLink to="/" class="text-lg font-semibold text-surface-900 dark:text-surface-0">
          My Portfolio
        </RouterLink>
        <nav class="flex items-center gap-4 text-surface-700 dark:text-surface-200">
          <RouterLink to="/" class="hover:underline">Home</RouterLink>
          <!-- Add more links when routes exist -->
        </nav>
      </div>
    </header>

    <main class="flex-1 max-w-6xl mx-auto w-full px-4 py-6">
      <RouterView />
    </main>
  </div>

</template>

<script setup lang="ts"></script>
