<template>
<div>Post View del evento {{ postId }}</div>
</template>

<script lang="ts" setup>
import { onMounted,ref } from 'vue';
import { useRoute } from 'vue-router';

let postId = ref('')


onMounted (() =>{
    const route = useRoute()
    const idParam = route.params.id;
    postId.value = Array.isArray(idParam) ? idParam[0] : idParam ?? '';
})

</script>

<style scoped>

</style>