<script setup>
import { ref } from 'vue'
import { Button } from '@/components/ui/button'
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card'
import { useRouter } from "vue-router";
import { Capacitor } from "@capacitor/core";

defineProps({
  msg: String,
})

const count = ref(0)
const router = useRouter()

async function goToSupplier() {
  console.log('Go to Supplier');
  await router.push({ name: 'Suppliers' });
} // This will navigate to the 'Suppliers' route}

async function getExcel() {
  fetch('http://api-asset.zapzyntax.online/Assets/GetAssetExcel', {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.blob();
  }).then(blob => {
    const url = window.URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'assets.xlsx'; // or any other filename you want
    a.click();
  });
}

</script>

<template>
  <div class="p-4">
    <section class="my-10 grid md:grid-cols-2 gap-4">
      <Card>
        <CardHeader class="flex flex-row items-center justify-between">
          <CardTitle>Asset</CardTitle>
          <Button variant="outline" @click="async () => await router.push({ name: 'Assets' })">View</Button>
        </CardHeader>
        <CardContent>
          An overview of assets
        </CardContent>
      </Card>
      <Card>
        <CardHeader class="flex flex-row items-center justify-between">
          <CardTitle>Suppliers</CardTitle>
          <Button variant="outline" @click="goToSupplier">View</Button>
        </CardHeader>
        <CardContent>
          Manage suppliers and vendor information
        </CardContent>
      </Card>
      <Card v-if="Capacitor.isNativePlatform()">
        <CardHeader class="flex flex-row items-center justify-between">
          <CardTitle>Asset Scan</CardTitle>
          <Button variant="outline" @click="async () => { await router.push({ name: 'Scanner' }) }">View</Button>
        </CardHeader>
        <CardContent>
          Scan assets using QR codes
        </CardContent>
      </Card>
      <Card>
        <CardHeader class="flex flex-row items-center justify-between">
          <CardTitle>Reports</CardTitle>
          <Button variant="outline" @click="async () => await router.push({ name: 'Reports' })">View</Button>
        </CardHeader>
        <CardContent>
          Generate and view reports
        </CardContent>
      </Card>
      <Card>
        <CardHeader class="flex flex-row items-center justify-between">
          <CardTitle>Category</CardTitle>
          <Button variant="outline" @click="async () => await router.push({ name: 'categories' })">View</Button>
        </CardHeader>
        <CardContent>
          Manage asset categories
        </CardContent>
      </Card>
      <Card>
        <CardHeader class="flex flex-row items-center justify-between">
          <CardTitle>Location</CardTitle>
          <Button variant="outline" @click="async () => await router.push({ name: 'Location' })">View</Button>
        </CardHeader>
        <CardContent>
          Manage asset locations
        </CardContent>
      </Card>
      <Card v-if="!Capacitor.isNativePlatform()">
        <CardHeader class="flex flex-row items-center justify-between">
          <CardTitle>QR Generator</CardTitle>
          <Button variant="outline" @click="async () => await router.push({ name: 'Qr' })">View</Button>
        </CardHeader>
        <CardContent>
          Generate QR codes for assets
        </CardContent>
      </Card>
      <Card v-if="!Capacitor.isNativePlatform()">
        <CardHeader class="flex flex-row items-center justify-between">
          <CardTitle>Excel Export</CardTitle>
          <Button variant="outline" @click="getExcel">Download</Button>
        </CardHeader>
        <CardContent>
          Get Excel file of assets
        </CardContent>
      </Card>
    </section>
  </div>
</template>

<style scoped>
.read-the-docs {
  color: #888;
}
</style>
