<script setup>
defineProps({
    src: {
        type: String,
        required: true,
    },
    srcset: {
        type: String,
        default: undefined,
    },
    sizes: {
        type: String,
        default: undefined,
    },
    alt: {
        type: String,
        default: '',
    },
    loading: {
        type: String,
        default: 'lazy',
    },
});
</script>

<template>
    <div
        class="relative aspect-[3/4] w-full overflow-hidden vvs-watch-media bg-[var(--vvs-storefront-media)]"
    >
        <img
            :src="src"
            :srcset="srcset"
            :sizes="sizes"
            :alt="alt"
            :loading="loading"
            decoding="async"
            class="absolute inset-0 block h-full w-full object-contain object-center p-1.5 sm:p-2"
        />
    </div>
</template>
