<template>
    <q-layout view="lHh Lpr lFf">
        <q-page-container class="bg-accent">
            <q-page class="bg desktop-only">
                <q-card class="card fixed-center radius-lg no-shadow q-pa-xl">
                    <q-card-section class="text-center flex flex-center">
                        <div class="img-container text-center">
                            <q-img src="../assets/epslogo.png" />
                        </div>
                    </q-card-section>
                    <q-card-section class="text-center">
                        <div class="text-h5 text-dark q-ma-none q-pa-none">eParticipation System</div>
                        <div class="text-caption text-grey q-ma-none q-pa-none">An online engagement platform where you can report your concerns, discuss what's trending in the City, and answer poll for the People's City.</div>
                    </q-card-section>
                    <q-card-section class="text-center">
                        <div>
                            <div class="text-uppercase text-caption text-grey q-mb-xs">sign in or sign up</div>
                            <q-btn class="btn-md" unelevated color="primary" label="sign in"/>
                        </div>
                        <q-separator class="q-my-md"/>
                        <div>
                            <div class="text-uppercase text-caption text-grey q-mb-xs">complaint</div>
                            <div class="q-gutter-sm">
                                <q-btn class="btn-md" unelevated color="primary" label="file" @click="() => { ComplaintDialog = true; }"/>
                                <q-btn class="btn-md" unelevated color="primary" label="track" @click="() => { TrackDialog = true; }"/>
                            </div>
                        </div>
                    </q-card-section>
                </q-card>
            </q-page>
            <q-dialog v-model="ComplaintDialog" full-height persistent>
                <q-card class="column full-height radius-sm" style="width: 50%; max-width: 100vw;">
                    <q-card-section class="row items-center q-pa-lg">
                        <div class="text-h5 text-uppercase">file a complaint</div>
                        <q-space />
                        <q-btn icon="close" flat round dense v-close-popup />
                    </q-card-section>
                    <q-separator />
                    <q-card-section class="scroll" style="flex: 1">
                        <div class="row q-col-gutter-sm q-mb-md">
                            <div class="col-4">
                                <q-input outlined v-model="text" label="Enter Firstname"/>
                            </div>
                            <div class="col-4">
                                <q-input outlined v-model="text" label="Enter Lastname"/>
                            </div>
                        </div>
                        <div class="row q-col-gutter-sm">
                            <div class="col-4">
                                <q-input outlined v-model="text" label="Enter Email"/>
                            </div>
                            <div class="col-4">
                                <q-input outlined v-model="text" label="Enter Phone Number"/>
                            </div>
                        </div>
                        <q-separator class="q-my-lg"/>
                        <div class="q-mb-md">
                            <q-input outlined v-model="text" label="Complaint" type="textarea"/>
                        </div>
                        <div class="row q-col-gutter-sm">
                            <div class="col-4">
                                <q-file outlined v-model="file" counter  use-chips :counter-label="counterLabelFn" max-files="3" multiple label="Upload Evidence">
                                    <template v-slot:prepend>
                                        <q-icon name="attach_file" />
                                    </template>
                                </q-file>
                            </div>
                        </div>
                    </q-card-section>
                    <q-separator />
                    <q-card-actions class="q-pa-lg">
                        <q-btn class="btn-md" unelevated color="primary" label="save" />
                    </q-card-actions>
                </q-card>
            </q-dialog>
            <q-dialog v-model="TrackDialog" full-height persistent>
                <q-card class="column full-height radius-sm" style="width: 50%; max-width: 100vw;">
                    <q-card-section class="row items-center q-pa-lg">
                        <div class="text-h5 text-uppercase">track my complaint</div>
                        <q-space />
                        <q-btn icon="close" flat round dense v-close-popup />
                    </q-card-section>
                    <q-separator />
                    <q-card-section class="scroll" style="flex: 1">
                        
                    </q-card-section>
                    <q-separator />
                    <q-card-actions class="q-pa-lg">
                        <q-btn class="btn-md" unelevated color="primary" label="save" />
                    </q-card-actions>
                </q-card>
            </q-dialog>
        </q-page-container>
        <div class="overlay"></div>
    </q-layout>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import { useIndexStore } from 'src/stores/index-store';
import { useRouter, useRoute } from 'vue-router';

const indexStore = useIndexStore();
const router = useRouter();
const route = useRoute();

const ComplaintDialog = ref(false);
const TrackDialog = ref(false);

const file = ref('');

const counterLabelFn = ({ totalSize, filesNumber, maxFiles }) => {
    return `${filesNumber} files of ${maxFiles} | ${totalSize}`
}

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