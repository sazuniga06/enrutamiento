<template>
<div>Blog con direcciones dinamicas</div>
<ul>
    <li><router-link :to="{name: 'post', params:{id:1}}">Primer post</router-link></li>
    <li><router-link :to="{name: 'post', params:{id:2}}">Segundo post</router-link></li>
    <li><router-link :to="{name: 'post', params:{id:3}}">Tercer post</router-link></li>
    <li><router-link :to="{name: 'post', params:{id:4}}">Cuarto post</router-link></li>
    <li><router-link :to="{name: 'post', params:{id:5}}">Quinto post</router-link></li>
</ul>
</template>

<script lang="ts" setup>

</script>

<style scoped>

</style>