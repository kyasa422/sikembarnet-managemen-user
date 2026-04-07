<script setup>
import { Link } from '@inertiajs/vue3';

const props = defineProps({
    href: {
        type: String,
        required: true,
    },
    active: {
        type: Boolean,
        default: false,
    },
});
</script>

<template>
    <Link
        :href="href"
        :class="[
            'group flex items-center rounded-md px-2 py-2 text-sm font-medium transition-colors',
            active
                ? 'bg-gray-800 text-white'
                : 'text-gray-300 hover:bg-gray-700 hover:text-white',
        ]"
    >
        <slot name="icon" />
        <span class="ml-3"><slot /></span>
    </Link>
</template>
