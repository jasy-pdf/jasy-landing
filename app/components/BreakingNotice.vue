<script setup lang="ts">
// The rc.2 e-invoice break, said where people arrive: 40 fields of the Invoice moved. Remove it with
// the next minor release after rc.2 - by then the migration page carries it alone.
const { t } = useI18n();
const to = useLocalizedTo();
</script>

<template>
  <div class="border-b border-amber-300 bg-amber-50 dark:border-amber-400/40 dark:bg-amber-400/10">
    <div
      class="mx-auto flex max-w-368 flex-wrap items-center gap-x-3 gap-y-1 px-5 py-2.5 text-sm sm:px-8"
    >
      <UIcon name="i-lucide-triangle-alert" class="size-4 shrink-0 text-amber-600" />
      <span class="font-semibold text-amber-900 dark:text-amber-200">{{
        t("notice.rc2.title")
      }}</span>
      <span class="text-amber-900/80 dark:text-amber-100/80">{{ t("notice.rc2.text") }}</span>
      <NuxtLink
        :to="to('/docs/invoicing/migrate-rc2')"
        class="font-semibold text-amber-900 underline underline-offset-2 hover:text-amber-700 dark:text-amber-200"
      >
        {{ t("notice.rc2.link") }}
      </NuxtLink>
    </div>
  </div>
</template>
