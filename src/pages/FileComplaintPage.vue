<template>
    <q-layout view="lHh Lpr lFf">
        <q-page-container class="bg-accent">
            <q-page class="desktop-only">
                complaint
            </q-page>
        </q-page-container>
    </q-layout>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import { useIndexStore } from 'src/stores/index-store';
import { useRouter, useRoute } from 'vue-router';

const indexStore = useIndexStore();
const router = useRouter();
const route = useRoute();
</script>

<style lang="css">
    .bg
    {
        background: url(../assets/bg.png) no-repeat top / cover;
        height: 100vh;
    }
    .overlay
    {
        background-color: #0009;
        bottom: 0;
        display: block;
        height: 100%;
        left: 0;
        position: fixed;
        right: 0;
        top: 0;
        width: 100%;
        z-index: 1;
    }
    .card
    {
        width: 600px;
        z-index: 999;
    }
    .img-container
    {
        width: 250px;
        min-width: 100px;
    }
    .card-menu {
        height: 155px;
        width: 175px;
        display: flex;
        align-items: center;
        justify-content: center;
        text-align: center;
        box-shadow: rgba(0, 0, 0, 0.05) 0px 0px 0px 1px;
        transform: translateY(0) scale(1);
        transition: transform 220ms cubic-bezier(.2,.8,.2,1), 
                    box-shadow 220ms ease;
        will-change: transform, box-shadow;
    }
    .card-hover-animate {
        transition: border-color 0.3s ease, transform 0.2s ease;
    }

    .card-hover-animate:hover {
    transform: scale(1.02); /* optional zoom effect */
    }
</style>