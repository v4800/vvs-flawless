<script setup>
import { Head, Link, usePage } from '@inertiajs/vue3';
import { computed, ref } from 'vue';

import OrderSteps from '@/components/OrderSteps.vue';
import AboutSection from '@/components/AboutSection.vue';
import ContactSection from '@/components/ContactSection.vue';
import FaqSection from '@/components/FaqSection.vue';
import PickupSection from '@/components/PickupSection.vue';
import SourcedWatches from '@/components/SourcedWatches.vue';
import CollectionSiteHeader from '@/components/CollectionSiteHeader.vue';
import CollectionHero from '@/components/CollectionHero.vue';
import CollectionWatchCard from '@/components/CollectionWatchCard.vue';
import CollectionFooter from '@/components/CollectionFooter.vue';
import CollectionFilters from '@/components/CollectionFilters.vue';
import CollectionPagination from '@/components/CollectionPagination.vue';

const props = defineProps({
    watches: {
        type: Array,
        default: () => [],
    },
    catalogModels: {
        type: Array,
        default: () => [],
    },
    filters: {
        type: Object,
        required: true,
    },
    filterOptions: {
        type: Object,
        default: () => ({
            models: [],
            availability: [],
            movements: [],
        }),
    },
    pagination: {
        type: Object,
        required: true,
    },
    seo: {
        type: Object,
        required: true,
    },
});

const page = usePage();
const translations = page.props.translations;
const landingCopy = page.props.landingCopy;
const catalogVisualLoading = ref(false);

const noResultsCopy = computed(() => {
    return (
        {
            fr_BE: {
                title: 'Aucune montre ne correspond à votre recherche',
                text: 'Essayez un autre nom, une autre référence ou effacez la recherche.',
                reset: 'Voir toute la collection',
            },
            nl_BE: {
                title: 'Geen horloge komt overeen met je zoekopdracht',
                text: 'Probeer een andere naam of referentie, of wis de zoekopdracht.',
                reset: 'Bekijk de hele collectie',
            },
            en_BE: {
                title: 'No watch matches your search',
                text: 'Try another name or reference, or clear the search.',
                reset: 'View the full collection',
            },
            de_BE: {
                title: 'Keine Uhr entspricht deiner Suche',
                text: 'Versuche einen anderen Namen oder eine andere Referenz oder lösche die Suche.',
                reset: 'Alle Uhren ansehen',
            },
        }[page.props.locale] ?? {
            title: 'No watch matches your search',
            text: 'Try another name or reference, or clear the search.',
            reset: 'View the full collection',
        }
    );
});

const normalizeSearchText = (value) => {
    return String(value ?? '')
        .normalize('NFD')
        .replace(/[\u0300-\u036f]/g, '')
        .toLowerCase()
        .trim();
};

const hiddenFiltersActive = computed(() => {
    return ['model', 'price_min', 'price_max', 'movement', 'availability'].some(
        (key) => {
            const value = props.filters[key];

            return value !== '' && value !== null && value !== undefined;
        },
    );
});

const visibleSourcedModels = computed(() => {
    const needle = normalizeSearchText(props.filters.q);

    let models = props.catalogModels.filter((model) => !model.watchUrl);

    if (needle !== '') {
        models = models.filter((model) => {
            return normalizeSearchText(
                `${model.name} ${model.reference}`,
            ).includes(needle);
        });
    }

    const sort = props.filters.sort ?? 'newest';

    if (sort === 'name') {
        return [...models].sort((a, b) =>
            a.name.localeCompare(b.name, undefined, {
                sensitivity: 'base',
            }),
        );
    }

    if (sort === 'price_asc' || sort === 'price_desc') {
        return [];
    }

    return models;
});
const showSourcedModels = computed(() => {
    return (
        props.pagination.currentPage === 1 &&
        !hiddenFiltersActive.value &&
        visibleSourcedModels.value.length > 0
    );
});

const showHero = computed(
    () =>
        props.pagination.currentPage === 1 &&
        !hiddenFiltersActive.value &&
        normalizeSearchText(props.filters.q) === '' &&
        (props.filters.sort ?? 'newest') === 'newest',
);
</script>

<template>
    <Head :title="seo.title" />

    <div class="vvs-storefront vvs-identity min-h-screen text-white">
        <a
            href="#main-content"
            class="sr-only z-[100] rounded-lg bg-amber-300 px-4 py-3 font-bold text-black focus:not-sr-only focus:fixed focus:top-4 focus:left-4"
        >
            {{ translations.accessibility.skip_content }}
        </a>

        <CollectionSiteHeader :seo="seo" />

        <main id="main-content" tabindex="-1">
            <CollectionHero v-if="showHero" />

            <section
                tabindex="-1"
                aria-labelledby="collection-title"
                id="collection"
                class="scroll-mt-24 px-5 pb-12 pt-10 sm:px-6 sm:pb-16 lg:px-10 lg:pt-14"
            >
                <div class="mx-auto max-w-[1500px]">
                    <header class="vvs-collection-heading collection-intro">
                        <div>
                            <component
                                :is="showHero ? 'h2' : 'h1'"
                                id="collection-title"
                                class="vvs-collection-title"
                            >
                                {{ translations.collection.title_before }}
                                {{ translations.collection.title_highlight
                                }}<span aria-hidden="true">.</span>
                            </component>
                        </div>
                        <p v-if="showHero">{{ landingCopy.collection_description }}</p>
                    </header>
                    <div class="collection-toolbar-shell">
                        <CollectionFilters
                            :filters="props.filters"
                            :options="props.filterOptions"
                            @visual-loading="catalogVisualLoading = $event"
                        />
                    </div>

                    <div
                        v-if="showSourcedModels || props.watches.length"
                        :aria-busy="catalogVisualLoading"
                        class="vvs-catalog-grid grid gap-x-6 gap-y-8 transition-opacity duration-200 motion-reduce:transition-none sm:grid-cols-2 lg:gap-y-10 xl:grid-cols-3"
                    >
                        <CollectionWatchCard
                            v-for="watch in props.watches"
                            :key="watch.id"
                            :watch="watch"
                        />

                        <SourcedWatches
                            v-if="showSourcedModels"
                            :models="visibleSourcedModels"
                        />
                    </div>

                    <div
                        v-else
                        class="vvs-luxury-card rounded-2xl border px-6 py-14 text-center"
                        role="status"
                    >
                        <p class="vvs-display-title text-3xl text-white">
                            {{ noResultsCopy.title }}
                        </p>
                        <p
                            class="mx-auto mt-3 max-w-xl text-sm leading-6 text-zinc-400"
                        >
                            {{ noResultsCopy.text }}
                        </p>
                        <Link
                            :href="page.props.localizedRoutes.watches"
                            class="vvs-button-secondary mt-6 inline-flex min-h-11 items-center justify-center rounded-xl px-6 py-3 text-sm font-semibold focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-amber-300"
                        >
                            {{ noResultsCopy.reset }}
                        </Link>
                    </div>

                    <CollectionPagination :pagination="props.pagination" />
                </div>
            </section>

            <OrderSteps />
            <AboutSection />
            <PickupSection />
            <FaqSection />
            <ContactSection />
        </main>

        <CollectionFooter />
    </div>
</template>

<style scoped>
.collection-intro {
    border-block-start: 1px solid rgb(255 255 255 / 15%);
    padding-block-start: clamp(1.25rem, 3vw, 2rem);
}

.collection-intro > p {
    color: #d4d4d8;
    max-inline-size: 58ch;
}
</style>
