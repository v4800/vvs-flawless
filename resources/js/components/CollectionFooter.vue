<script setup>
import { Link, usePage } from '@inertiajs/vue3';
import { computed } from 'vue';

const page = usePage();
const translations = page.props.translations;
const localizedRoutes = page.props.localizedRoutes;
const sectionHref = (section) =>
    `${page.component === 'Watches/Index' ? '' : localizedRoutes.watches}#${section}`;
const hubCards = computed(() => page.props.seoIntentContent?.hub?.cards ?? []);

const guideLinks = computed(() => {
    return hubCards.value
        .map((card) => ({
            title: card.title,
            href: localizedRoutes?.[card.route],
        }))
        .filter((card) => card.href);
});
</script>

<template>
    <footer class="border-t border-white/10 bg-black/60 px-6 py-10">
        <div
            class="mx-auto grid max-w-[1500px] gap-6 md:grid-cols-[minmax(12rem,1fr)_2fr] md:gap-x-10"
        >
            <div>
                <p class="font-black tracking-[0.12em] uppercase">
                    VVS FLAWLESS
                </p>
                <p class="mt-1 text-xs text-zinc-600">
                    {{ translations.footer.tagline }}
                </p>
            </div>

            <nav
                class="grid content-start gap-x-5 sm:grid-cols-2"
                :aria-label="translations.navigation.main_label"
            >
                <a :href="sectionHref('pickup')" class="vvs-footer-link">
                    {{ translations.navigation.delivery }}
                </a>
                <a :href="sectionHref('contact')" class="vvs-footer-link">
                    {{ translations.contact.eyebrow }}
                </a>
                <a :href="sectionHref('faq')" class="vvs-footer-link">
                    {{ translations.faq.title_before }}
                    {{ translations.faq.title_highlight }}
                </a>
                <Link
                    :href="localizedRoutes.about"
                    class="vvs-footer-link"
                >
                    {{ translations.navigation.about }}
                </Link>

                <Link
                    v-if="localizedRoutes.deliveryAreas"
                    :href="localizedRoutes.deliveryAreas"
                    class="vvs-footer-link"
                >
                    {{ translations.footer.delivery_areas }}
                </Link>

                <Link
                    v-for="guide in guideLinks"
                    :key="guide.href"
                    :href="guide.href"
                    class="vvs-footer-link"
                >
                    {{ guide.title }}
                </Link>

                <Link
                    :href="localizedRoutes.privacy"
                    class="vvs-footer-link"
                >
                    {{ translations.footer.privacy }}
                </Link>
                <Link
                    :href="localizedRoutes.reservationTerms"
                    class="vvs-footer-link"
                >
                    {{ translations.footer.terms }}
                </Link>
            </nav>
            <p class="border-t border-white/15 pt-5 text-xs text-zinc-400 md:col-span-2">
                {{ translations.footer.copyright }}
            </p>
        </div>
    </footer>
</template>
