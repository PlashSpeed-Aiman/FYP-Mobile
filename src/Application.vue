<template>
  <router-view v-slot="{ Component }">
    <transition name="slide" mode="out-in">
      <component :is="Component"/>
    </transition>
  </router-view>

</template>
<script setup>
import {useRouter} from "vue-router";
import {App} from "@capacitor/app";

const router = useRouter()
const result = async () => await App.addListener('backButton', async (e) => {
  if (!e.canGoBack) {
    if(window.confirm('Do you want to exit the app?'))  {
      console.log('Exiting the app')
      const res = await App.exitApp();

    }


  }else{
    router.go(-1)


  }

});
</script>
<style>
// Hide all elements
body.barcode-scanner-active {
  visibility: hidden;
}

// Show only the barcode scanner modal
.barcode-scanner-modal {
  visibility: visible;
}
.slide-enter-active,
.slide-leave-active {
  transition: all 0.4s cubic-bezier(0.25, 0.8, 0.25, 1);
}

.slide-enter-to,
.slide-leave-from {
  opacity: 1;
  scale: 1;
}

.slide-enter-from,
.slide-leave-to {
  opacity: 0;
  scale: 0.9;

}

</style>