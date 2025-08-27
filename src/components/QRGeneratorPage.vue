<script setup>
import { onMounted, ref } from 'vue';
import { Button } from '@/components/ui/button'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'
import { Label } from '@/components/ui/label'
import { useRouter } from "vue-router";

const asset = ref('');
const assets = ref([]);
const getAssets = () => {
  fetch('http://api-asset.zapzyntax.online/Assets/GetAssets', {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    assets.value = data;
  });
}

const generateQr = async () => {
  if (asset.value === '') {
    return;
  }
  const response = await fetch(`https://api.qrserver.com/v1/create-qr-code/?size=500x500&data=${asset.value}`)
  const blob = await response.blob();
  const url = URL.createObjectURL(blob);
  window.open(url, '_blank');
}


onMounted(() => {
  getAssets();
});
</script>

<template>
  <section class="p-4">
    <h1 class="text-2xl font-bold mb-4">QR Code Generator</h1>
    <Card class="my-10">
      <CardHeader>
        <CardTitle>Select Asset</CardTitle>
      </CardHeader>
      <CardContent>
        <div class="grid gap-4">
          <div class="grid gap-2">
            <Label for="asset">Asset</Label>
            <Select v-model="asset">
              <SelectTrigger>
                <SelectValue placeholder="Choose Asset" />
              </SelectTrigger>
              <SelectContent>
                <SelectItem v-for="asset in assets" :key="asset.id" :value="asset.id">
                  {{ asset.assetName }}
                </SelectItem>
              </SelectContent>
            </Select>
          </div>
          <div class="flex gap-2">
            <Button @click="generateQr">Generate</Button>
          </div>
        </div>
      </CardContent>
    </Card>
  </section>
</template>

<style scoped>

</style>