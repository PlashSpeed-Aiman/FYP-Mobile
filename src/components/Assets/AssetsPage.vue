<script setup>
import {onMounted, ref} from 'vue';
import { Button } from '@/components/ui/button'
import { Card, CardContent, CardDescription, CardFooter, CardHeader, CardTitle } from '@/components/ui/card'
import { Input } from '@/components/ui/input'
import {useRouter} from "vue-router";

const assets = ref([]);
const router = useRouter();
async function getAssets(){
  let res = await fetch('http://api-asset.zapzyntax.online/Assets/GetAssets', {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  })
  if(res.ok){
    assets.value = await res.json();
  }
}

async function deleteAsset(asset){
  let res = await fetch('http://api-asset.zapzyntax.online/Assets/DeleteAsset/' + asset.id, {
    method: 'DELETE',
    headers: {
      'Content-Type': 'application/json'
    }
  })

if(res.ok){
    alert('Asset Deleted')
    assets.value = assets.value.filter(a => a.id !== asset.id);
    await getAssets();
  }

}

onMounted(() => {
  getAssets();
});

</script>

<template>
  <section class="px-2">
    <h1 class="mx-2 text-2xl font-bold">Assets</h1>
    <div>
      <div class="bg-lime-400 border px-3 py-2 mx-5 my-3 rounded-md flex justify-center">
        <div>
          <h1 class="text-2xl font-bold text-center" >{{ assets.length }}</h1>
          <span>Total Assets</span>
        </div>
      </div>
      <div class="px-5">
        <Input placeholder="Search" class="my-2"></Input>
        <Button @click="()=>router.push({name:'CreateAsset'})" variant="outline" class="w-full">Create Asset</Button>
      </div>

      <section v-for="asset in assets" :key="asset.id" class="p-4">
        <Card>
          <CardHeader>
            <CardTitle>{{ asset.assetName }}</CardTitle>
          </CardHeader>
          <CardContent>
            <p class="font-bold">
              SKU:
              <span class="font-normal">{{ asset.sku }}</span>
            </p>
            <div class="flex gap-2 items-center w-full">
              <p class="font-bold">
                Physical Location ID:
                <span class="font-normal"> {{ asset.locationId }}</span>
              </p>
            </div>
          </CardContent>
          <CardFooter class="flex justify-between">
            <Button variant="outline" @click="router.push({name:'Asset',params:{id:asset.id}})">View</Button>
            <Button variant="destructive" @click="deleteAsset(asset)">Delete</Button>
          </CardFooter>
        </Card>
      </section>
    </div>
  </section>
</template>

<style scoped>

</style>