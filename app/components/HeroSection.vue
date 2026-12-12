<script setup lang="ts">
const installCmd = "pnpm add @jasy/pdf";
const { t } = useI18n();
const to = useLocalizedTo();

// Live @jasy/pdf version from npm (cached server-side for an hour). Lazy so the hero never blocks the
// page render on the registry; the template only appends the version once it has loaded. The wording
// follows the version too - a stable release should not keep announcing itself as a pre-release.
const { version, prerelease, stage } = useRelease();

const copied = ref(false);
async function copyInstall() {
  try {
    await navigator.clipboard.writeText(installCmd);
    copied.value = true;
    setTimeout(() => (copied.value = false), 1500);
  } catch {
    /* clipboard blocked - ignore */
  }
}

const pills = computed(() => [
  "XRechnung",
  "ZUGFeRD",
  "EN 16931",
  "PDF/A-3",
  t("home.hero.pillPagination"),
  "Vue · React · Angular · Nuxt",
  t("home.hero.pillBrowser"),
  t("home.hero.pillNoChromium"),
  "MIT",
]);
</script>

<template>
  <section id="top" class="relative overflow-hidden">
    <div class="blueprint blueprint-fade pointer-events-none absolute inset-0" aria-hidden="true" />

    <div class="pointer-events-none absolute inset-0 hidden lg:block" aria-hidden="true">
      <div
        class="absolute left-6 top-24 size-3 border-l-2 border-t-2 border-brand-300 dark:border-brand-400/60"
      />
      <div
        class="absolute right-6 top-24 size-3 border-r-2 border-t-2 border-brand-300 dark:border-brand-400/60"
      />
    </div>

    <div class="relative mx-auto max-w-368 px-5 pb-20 pt-14 sm:px-8 sm:pt-20 lg:pb-28">
      <div class="grid gap-10 lg:grid-cols-[minmax(0,1fr)_20rem] lg:items-center">
        <div class="max-w-3xl">
          <div
            class="mb-5 inline-flex items-center gap-2 rounded-full bg-brand-900 px-3.5 py-1.5 font-mono text-xs font-semibold tracking-wide text-accent-400 dark:bg-white/10"
          >
            <span class="relative flex size-2">
              <span
                class="absolute inline-flex size-full rounded-full bg-accent-400 opacity-70 motion-safe:animate-ping"
              />
              <span class="relative inline-flex size-2 rounded-full bg-accent-400" />
            </span>
            {{
              stage === "rc"
                ? t("home.hero.rc")
                : prerelease
                  ? t("home.hero.prerelease")
                  : t("home.hero.stable")
            }}<span v-if="version"> · v{{ version }}</span>
          </div>

          <p class="spec-label text-brand-600 dark:text-brand-300">
            {{ t("home.hero.label1") }} <span class="text-brand-400">·</span>
            {{ t("home.hero.label2") }} <span class="text-brand-400">·</span>
            {{ t("home.hero.label3") }}
          </p>

          <h1
            class="mt-5 font-display text-[2.6rem] font-bold leading-[1.04] tracking-tight text-brand-900 sm:text-6xl dark:text-white"
          >
            {{ t("home.hero.h1Before") }}
            <span class="relative whitespace-nowrap">
              {{ t("home.hero.h1Highlight") }}
              <svg
                class="absolute -bottom-1.5 left-0 w-full"
                height="10"
                viewBox="0 0 200 10"
                fill="none"
                preserveAspectRatio="none"
                aria-hidden="true"
              >
                <path
                  d="M2 7 C 60 2, 140 2, 198 6"
                  stroke="#f3dc29"
                  stroke-width="4"
                  stroke-linecap="round"
                />
              </svg>
            </span>
            {{ t("home.hero.h1After") }}
          </h1>

          <i18n-t
            keypath="home.hero.lead"
            tag="p"
            scope="global"
            class="mt-6 max-w-2xl text-lg leading-relaxed text-brand-900/70 dark:text-white/65"
          >
            <template #einvoices>
              <span class="font-medium text-brand-900 dark:text-white">{{
                t("home.hero.einvoices")
              }}</span>
            </template>
          </i18n-t>

          <div class="mt-8 flex flex-wrap items-center gap-3">
            <UButton
              :to="to('/docs/pdf')"
              size="lg"
              color="primary"
              icon="i-lucide-file-text"
              :label="t('home.hero.buildPdfs')"
              class="font-medium"
            />
            <UButton
              :to="to('/docs/invoicing')"
              size="lg"
              color="primary"
              icon="i-lucide-receipt"
              :label="t('home.hero.createEInvoices')"
              class="font-medium"
            />
            <UButton
              to="https://github.com/jasy-pdf"
              target="_blank"
              size="lg"
              color="neutral"
              variant="outline"
              icon="i-simple-icons-github"
              class="font-medium"
            >
              GitHub
            </UButton>

            <!-- @jasy/pdf is published: the install command is real - click to copy. -->
            <button
              type="button"
              class="inline-flex items-center gap-2 rounded-lg border border-brand-200/70 bg-brand-50/40 px-3.5 py-2 font-mono text-sm text-brand-600 transition hover:border-brand-300 hover:bg-brand-50 dark:border-white/10 dark:bg-white/5 dark:text-brand-200 dark:hover:bg-white/10"
              :title="copied ? t('home.hero.copied') : t('home.hero.copy')"
              @click="copyInstall"
            >
              <span>$ {{ installCmd }}</span>
              <UIcon
                :name="copied ? 'i-lucide-check' : 'i-lucide-copy'"
                class="size-3.5 text-brand-400 dark:text-brand-300"
              />
            </button>
          </div>
        </div>

        <aside
          class="relative rounded-2xl border border-brand-200/70 bg-white/70 p-6 shadow-sm backdrop-blur dark:border-white/10 dark:bg-white/5"
        >
          <span
            class="pointer-events-none absolute right-3 top-3 size-2.5 border-r-2 border-t-2 border-brand-300 dark:border-brand-400/50"
            aria-hidden="true"
          />
          <span
            class="pointer-events-none absolute bottom-3 left-3 size-2.5 border-b-2 border-l-2 border-brand-300 dark:border-brand-400/50"
            aria-hidden="true"
          />
          <p class="spec-label text-brand-600 dark:text-brand-300">
            {{ t("home.hero.asideLabel") }}
          </p>
          <p
            class="mt-3 font-display text-xl font-bold leading-snug text-brand-900 dark:text-white"
          >
            {{ t("home.hero.asideTitle") }}
          </p>
          <p class="mt-2 text-sm leading-relaxed text-brand-900/65 dark:text-white/60">
            {{ t("home.hero.asideText") }}
          </p>
          <div class="mt-4 flex flex-wrap gap-2">
            <span
              class="spec-label rounded-full border border-brand-200/80 bg-white/50 px-2.5 py-1 text-brand-700 dark:border-white/10 dark:bg-white/5 dark:text-brand-200"
              >veraPDF</span
            >
            <span
              class="spec-label rounded-full border border-brand-200/80 bg-white/50 px-2.5 py-1 text-brand-700 dark:border-white/10 dark:bg-white/5 dark:text-brand-200"
              >EN 16931</span
            >
          </div>
          <UButton
            :to="to('/validate')"
            color="primary"
            icon="i-lucide-shield-check"
            trailing-icon="i-lucide-arrow-right"
            :label="t('home.hero.verify')"
            class="mt-5 w-full justify-center font-medium"
          />
        </aside>
      </div>

      <div class="mt-14 lg:mt-20">
        <HeroDemo />
      </div>

      <ul class="mt-12 flex flex-wrap items-center gap-x-2.5 gap-y-2 lg:mt-16">
        <li
          v-for="pill in pills"
          :key="pill"
          class="spec-label rounded-full border border-brand-200/80 bg-white/50 px-3 py-1 text-brand-700 dark:border-white/10 dark:bg-white/5 dark:text-brand-200"
        >
          {{ pill }}
        </li>
      </ul>
    </div>
  </section>
</template>
