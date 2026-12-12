<script setup lang="ts">
const year = 2026;

type FooterLink = { label: string; to: string; external?: boolean };
type FooterColumn = { title: string; links: FooterLink[] };

const { t, locale } = useI18n();
const to = useLocalizedTo();
const columns = computed<FooterColumn[]>(() => [
  {
    title: t("footer.product"),
    links: [
      { label: t("footer.showroom"), to: to("/showroom") },
      { label: t("footer.benchmark"), to: to("/benchmark") },
      { label: t("footer.compare"), to: to("/react-pdf-alternative") },
      { label: t("footer.validate"), to: to("/validate") },
      { label: t("footer.docs"), to: to("/docs") },
    ],
  },
  {
    title: t("footer.resources"),
    links: [
      { label: t("footer.eInvoicing"), to: to("/docs/invoicing") },
      { label: t("footer.eRechnung"), to: to("/e-rechnung") },
      // In German, "Validate" above already is the German check page.
      ...(locale.value === "de"
        ? []
        : [{ label: t("footer.eRechnungCheck"), to: "/de/e-rechnung-pruefen" }]),
      { label: t("footer.cli"), to: to("/docs/cli") },
      { label: "GitHub", to: "https://github.com/jasy-pdf", external: true },
      { label: "npmx", to: "https://npmx.dev/package/@jasy/pdf", external: true },
    ],
  },
  {
    title: t("footer.legal"),
    links: [
      { label: t("footer.imprint"), to: "/imprint" },
      { label: t("footer.privacy"), to: "/privacy" },
    ],
  },
]);
</script>

<template>
  <footer class="relative border-t border-brand-100 dark:border-white/10">
    <div class="mx-auto max-w-368 px-5 py-10 sm:px-8 sm:py-14">
      <!-- On mobile the link columns sit side by side (3-up) so the footer stays short; on lg it
           becomes the brand + three columns row again. -->
      <div class="grid grid-cols-3 gap-x-6 gap-y-9 lg:grid-cols-[1.5fr_1fr_1fr_1fr] lg:gap-10">
        <div class="col-span-3 max-w-xs lg:col-span-1">
          <div class="flex items-center gap-2.5">
            <img src="/img/jasy-logo-final.svg" alt="" class="h-7 w-auto" />
            <span
              class="font-mono text-base font-semibold tracking-tight text-brand-900 dark:text-white"
            >
              jasy<span class="text-brand-600 dark:text-brand-300">pdf</span>
            </span>
          </div>
          <p class="mt-3 text-sm leading-relaxed text-brand-900/60 dark:text-white/55">
            {{ t("footer.tagline") }}
          </p>
        </div>

        <div v-for="col in columns" :key="col.title">
          <h3 class="spec-label text-brand-500 dark:text-brand-300">{{ col.title }}</h3>
          <ul class="mt-3 space-y-2">
            <li v-for="link in col.links" :key="link.label">
              <NuxtLink
                :to="link.to"
                :target="link.external ? '_blank' : undefined"
                :rel="link.external ? 'noopener noreferrer' : undefined"
                class="text-sm text-brand-900/70 transition-colors hover:text-brand-600 dark:text-white/60 dark:hover:text-brand-300"
              >
                {{ link.label }}
              </NuxtLink>
            </li>
          </ul>
        </div>
      </div>

      <div
        class="mt-10 flex flex-col gap-3 border-t border-brand-100 pt-6 sm:mt-12 sm:flex-row sm:items-center sm:justify-between dark:border-white/10"
      >
        <p class="font-mono text-xs text-brand-900/50 dark:text-white/45">
          © {{ year }} Florian Heuberger · {{ t("footer.license") }} · {{ t("footer.by") }}
          <a
            href="https://fh-softdev.de"
            target="_blank"
            rel="noopener"
            class="underline decoration-brand-300 underline-offset-2 hover:text-brand-600 dark:hover:text-brand-300"
            >FH SoftDev</a
          >
          · {{ t("footer.aehrwerk") }}
          <a
            href="https://aehrwerk.de"
            target="_blank"
            rel="noopener"
            class="underline decoration-brand-300 underline-offset-2 hover:text-brand-600 dark:hover:text-brand-300"
            >Ährwerk</a
          >
        </p>
        <p class="font-mono text-xs text-brand-900/50 dark:text-white/45">
          {{ t("footer.built") }}
        </p>
      </div>
    </div>
  </footer>
</template>
