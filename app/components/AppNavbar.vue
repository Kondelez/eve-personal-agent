<template>
  <UDashboardNavbar
    class="shrink-0 border-b-0 bg-default"
    :ui="{ root: 'h-12 px-3 sm:px-5', left: 'min-w-0', right: 'gap-0.5' }"
  >
    <template #left>
      <slot name="title">
        <NuxtLink to="/" aria-label="Eve conversation" class="flex items-center gap-2 text-highlighted">
          <UIcon name="i-lucide-sparkle" class="size-4 text-(--eve-accent)" />
          <span class="font-serif text-[19px] font-medium tracking-tight">Eve</span>
        </NuxtLink>
      </slot>
    </template>

    <template #right>
      <slot />
      <UserMenu />
      <UColorModeButton size="sm" class="rounded-lg text-muted hover:text-highlighted" />
    </template>
  </UDashboardNavbar>
</template>
