<script setup>
defineProps(['desc','id','status'])
defineEmits(['marcar','editar','excluir'])
</script>

<template>
    <li>
        {{ desc }}
        <a href="#" @click.prevent="$emit('excluir', id)">Excluir</a>
    </li>
</template>

<style scoped>
</style>