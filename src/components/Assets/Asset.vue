
<template>
  <section class="p-4">
    <h1 class="text-2xl font-bold mb-4">Asset Information</h1>
    <Card>
      <CardHeader>
        <Button @click="()=>router.push({name:'EditAsset', params:{id:asset.id}})" variant="outline">Edit</Button>
      </CardHeader>
      <CardContent>
        <div class="grid grid-cols-2 gap-4">
          <div>
            <p class="font-bold">Asset Name</p>
            <p>{{ asset?.assetName ?? 'Not Available' }}</p>
          </div>
          <div>
            <p class="font-bold">SKU:</p>
            <p>{{  asset?.sku ?? 'Not Available' }}</p>
          </div>
          <div>
            <p class="font-bold">Owner:</p>
            <p>{{ owner.name ?? "Not Available" }}</p>
          </div>
          <div>
            <p class="font-bold">Acquisition Date:</p>
            <p>{{ asset?.purchaseDate ?? 'Not Available'}}</p>
          </div>
          <div>
            <p class="font-bold">Serial Number:</p>
            <p>{{ asset?.serialNo ?? 'Not Available'}}</p>
          </div>
          <div>
            <p class="font-bold">Physical Location:</p>
            <p>{{ location?.locationName ?? 'Not Available' }}</p>
          </div>
          <div>
            <p class="font-bold">Asset Type:</p>
            <p>{{ category?.name ?? 'Not Available' }}</p>
          </div>
          <div>
            <p class="font-bold">Supply by:</p>
            <p>{{ supplier?.name ?? 'Not Available' }}</p>
          </div>
          <div>
            <p class="font-bold">Price:</p>
            <p>{{ asset?.price ?? 'Not Available' }}</p>
          </div>
        </div>
      </CardContent>
    </Card>
  </section>
</template>

<script setup>
import {onMounted, ref} from 'vue';
import { Button } from '@/components/ui/button'
import { Card, CardContent, CardHeader } from '@/components/ui/card'
import {useRouter} from "vue-router";
const owner = ref([]);
const supplier = ref([]);
const location = ref([]);
const category = ref([]);
const asset = ref();
const router = useRouter();
function getOwners(ownerId){
  fetch('http://api-asset.zapzyntax.online/Owner/GetOwner/' + ownerId
      , {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    owner.value = data;
  });
}

function getSuppliers(supplierId){
  fetch('http://api-asset.zapzyntax.online/Supplier/GetSupplier/'+supplierId, {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    supplier.value = data;
  });
}

function getLocations(locationId){
  fetch('http://api-asset.zapzyntax.online/Location/GetLocation/'+locationId , {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    location.value = data;
  });
}

function getCategory(categoryId){
  fetch('http://api-asset.zapzyntax.online/Category/GetCategory/'+categoryId, {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    category.value = data;
  });
}

async function getAsset(){
  let res = await fetch('http://api-asset.zapzyntax.online/Assets/GetAsset/'+router.currentRoute.value.params.id, {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  })
  if(res.status === 200){
    let data = await res.json();
    asset.value = data;
    getOwners(asset.value.ownerId);
    getSuppliers(asset.value.supplierId);
    getLocations(asset.value.locationId);
    getCategory(asset.value.categoryId);
  }
  else{

    console.log('Error');
    await router.push({name:'Assets'});
  }

}

onMounted(() => {
  getAsset();

});

</script>