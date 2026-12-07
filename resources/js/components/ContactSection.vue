<script setup>
import { usePage } from '@inertiajs/vue3';
import { computed } from 'vue';

defineProps({
    collectionHref: {
        type: String,
        default: '#collection',
    },
});

const page = usePage();
const translations = computed(() => page.props.translations);
</script>

<template>
    <section
        id="contact"
        class="scroll-mt-24 px-5 py-12 sm:px-6 lg:px-10"
    >
        <div class="mx-auto grid max-w-[1320px] gap-6 md:grid-cols-2 md:items-start">
            <div>
                <h2 class="vvs-display-title text-4xl">
                    {{ translations.contact.eyebrow }}
                </h2>
                <p class="mt-3 max-w-lg text-sm leading-7 text-zinc-300">
                    {{ translations.contact.description }}
                </p>
            </div>

            <div class="border-t border-white/15">
                <a
                    href="https://www.tiktok.com/@vvsflawless43"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="vvs-footer-link justify-between gap-4"
                >
                    <span>TikTok · @vvsflawless43</span>
                    <span aria-hidden="true">↗</span>
                </a>
                <a
                    href="https://www.youtube.com/@v48-g5v"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="vvs-footer-link justify-between gap-4"
                >
                    <span>YouTube</span>
                    <span aria-hidden="true">↗</span>
                </a>
                <a :href="collectionHref" class="vvs-footer-link">
                    {{ translations.contact.collection_cta }}
                </a>
                <p class="mt-4 text-sm leading-6 text-zinc-400">
                    {{ translations.contact.note }}
                </p>
            </div>
        </div>
    </section>
</template>
