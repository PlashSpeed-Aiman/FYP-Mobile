<script setup>
import { onMounted, ref } from 'vue';
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'
import { useRouter } from "vue-router";

onMounted(() => {
  getAsset();
  getOwners();
  getSuppliers();
  getLocations();
  getCategories();
});

const asset = ref({});
const router = useRouter();

const owners = ref([]);
const suppliers = ref([]);
const locations = ref([]);
const categories = ref([]);
const getAsset = () => {
  fetch('http://api-asset.zapzyntax.online/Assets/GetAsset/' + router.currentRoute.value.params.id, {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    asset.value = data;
  });
}

function getOwners() {
  fetch('http://api-asset.zapzyntax.online/Owner/GetOwners', {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    return owners.value = data;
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

const editAsset = () => {
  fetch('http://api-asset.zapzyntax.online/Assets/UpdateAsset/', {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(asset.value)
  }).then(response => {
    if (response.ok) {
      alert('Asset updated successfully');
      router.push({ name: 'Assets' });
    } else {
      alert('Error updating asset');
    }
  });
}
</script>

<template>
  <section class="p-4">
    <h1 class="text-2xl font-bold mb-4">Edit Asset</h1>
    <div class="grid gap-4" v-if="asset">
      <div class="grid gap-2">
        <Label for="asset-name">Asset Name</Label>
        <Input id="asset-name" v-model="asset.assetName" />
      </div>
      <div class="grid gap-2">
        <Label for="sku">SKU</Label>
        <Input id="sku" v-model="asset.sku" />
      </div>
      <div class="grid gap-2">
        <Label for="owner">Owner</Label>
        <Select v-model="asset.ownerId">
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
        <Input id="acquisition-date" v-model="asset.purchaseDate" type="date" />
      </div>
      <div class="grid gap-2">
        <Label for="serial-number">Serial Number</Label>
        <Input id="serial-number" v-model="asset.serialNo" />
      </div>
      <div class="grid gap-2">
        <Label for="location">Physical Location</Label>
        <Select v-model="asset.locationId">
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
        <Select v-model="asset.categoryId">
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
        <Select v-model="asset.supplierId">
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
        <Input id="price" v-model="asset.price" type="number" />
      </div>
      <div class="flex gap-2">
        <Button variant="outline" @click="router.back()">Cancel</Button>
        <Button @click="editAsset">Save</Button>
      </div>
    </div>
  </section>
</template>