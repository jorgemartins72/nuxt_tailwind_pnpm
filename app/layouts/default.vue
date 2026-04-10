<template>
  <div class="h-screen grid grid-rows-[auto_1fr] overflow-hidden">

    <!-- HEADER FIXO -->
    <header class="h-16 border-b bg-white flex items-center px-6">
      <nav class="flex items-center justify-center w-full gap-[200px]">
        <div class="font-bold text-xl">Nuxt + Tailwind</div>

        <ul class="flex gap-6 font-alt text-[16px]">
          <li><NuxtLink to="/" class="hover:text-blue-500">Home</NuxtLink></li>
          <li><NuxtLink to="/publica" class="hover:text-blue-500">Página Pública</NuxtLink></li>
          <li><NuxtLink to="/restrita" class="hover:text-blue-500">Página Restrita</NuxtLink></li>
          <li><NuxtLink to="/login" class="hover:text-blue-500">Login</NuxtLink></li>
        </ul>
      </nav>
    </header>

    <!-- CONTEÚDO COM SCROLL -->
    <main class="overflow-y-auto py-2 px-8 bg-gray-50">
      <slot />
    </main>

  </div>
</template>