<template>
  <section class="p-4">
    <h1 class="text-2xl font-bold mb-4">Create Asset</h1>
    <div class="grid gap-4">
      <div class="grid gap-2">
        <Label for="asset-name">Asset Name</Label>
        <Input id="asset-name" v-model="name" placeholder="Your asset name" />
      </div>
      <div class="grid gap-2">
        <Label for="sku">SKU</Label>
        <Input id="sku" v-model="sku" placeholder="SKU" />
      </div>
      <div class="grid gap-2">
        <Label for="owner">Owner</Label>
        <Select v-model="owner">
          <SelectTrigger>
            <SelectValue placeholder="Select an owner" />
          </SelectTrigger>
          <SelectContent>
            <SelectItem v-for="owner in owners" :key="owner.id" :value="owner.id">
              {{ owner.name }}
            </SelectItem>
          </SelectContent>
        </Select>
      </div>
      <div class="grid gap-2">
        <Label for="acquisition-date">Acquisition Date</Label>
        <Input id="acquisition-date" v-model="acquisitionDate" type="date" />
      </div>
      <div class="grid gap-2">
        <Label for="serial-number">Serial Number</Label>
        <Input id="serial-number" v-model="serialNumber" placeholder="Serial Number of Asset" />
      </div>
      <div class="grid gap-2">
        <Label for="location">Physical Location</Label>
        <Select v-model="location">
          <SelectTrigger>
            <SelectValue placeholder="Select a location" />
          </SelectTrigger>
          <SelectContent>
            <SelectItem v-for="location in locations" :key="location.id" :value="location.id">
              {{ location.locationName }}
            </SelectItem>
          </SelectContent>
        </Select>
      </div>
      <div class="grid gap-2">
        <Label for="category">Asset Type</Label>
        <Select v-model="category">
          <SelectTrigger>
            <SelectValue placeholder="Select a category" />
          </SelectTrigger>
          <SelectContent>
            <SelectItem v-for="category in categories" :key="category.id" :value="category.id">
              {{ category.name }}
            </SelectItem>
          </SelectContent>
        </Select>
      </div>
      <div class="grid gap-2">
        <Label for="supplier">Supplier</Label>
        <Select v-model="supplier">
          <SelectTrigger>
            <SelectValue placeholder="Select a supplier" />
          </SelectTrigger>
          <SelectContent>
            <SelectItem v-for="supplier in suppliers" :key="supplier.id" :value="supplier.id">
              {{ supplier.name }}
            </SelectItem>
          </SelectContent>
        </Select>
      </div>
      <div class="grid gap-2">
        <Label for="price">Price</Label>
        <Input id="price" v-model="price" type="number" placeholder="Price" />
      </div>
      <div class="flex gap-2">
        <Button variant="outline" @click="router.back()">Cancel</Button>
        <Button @click="createAsset">Apply</Button>
      </div>
    </div>
  </section>
</template>

<script setup>
import { onMounted, ref } from 'vue';
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'
import { useRouter } from "vue-router";

const isLoading = ref(false);
const owners = ref([]);
const suppliers = ref([]);
const locations = ref([]);
const categories = ref([]);
const sku = ref('');
const name = ref('');
const owner = ref('');
const acquisitionDate = ref(new Date().toISOString().split('T')[0]);
const serialNumber = ref('');
const location = ref('');
const router = useRouter()
const category = ref('');
const supplier = ref('');
const price = ref(0);


function getOwners() {
  fetch('http://api-asset.zapzyntax.online/Owner/GetOwners', {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    owners.value = data;
  });
}

function getSuppliers() {
  fetch('http://api-asset.zapzyntax.online/Supplier/GetSuppliers', {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    suppliers.value = data;
  });
}

function getLocations() {
  fetch('http://api-asset.zapzyntax.online/Location/GetLocations', {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    locations.value = data;
  });
}

function getCategories() {
  fetch('http://api-asset.zapzyntax.online/Category/GetCategories', {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    categories.value = data;
  });
}

function createAsset() {
  fetch('http://api-asset.zapzyntax.online/Assets/CreateAsset', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      assetName: name.value,
      sku: sku.value,
      ownerId: owner.value,
      purchaseDate: acquisitionDate.value,
      serialNo: serialNumber.value,
      locationId: location.value,
      categoryId: category.value,
      supplierId: supplier.value,
      price: price.value
    })
  }).then(response => {
    if (response.ok) {
      alert('Asset created successfully');
      router.push({ name: 'Assets' });
    } else {
      alert('Error creating asset');
    }
    console.log(response);

  });
}


onMounted(() => {
  getOwners();
  getSuppliers();
  getLocations();
  getCategories();
});
</script>
  