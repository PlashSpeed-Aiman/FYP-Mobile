<template>
  <section class="p-4">
    <h1 class="text-2xl font-bold mb-4">Supplier</h1>
    <div class="grid gap-4">
      <div class="grid gap-2">
        <Label for="name">Name</Label>
        <Input id="name" v-model="name" placeholder="Company name of the asset" />
      </div>
      <div class="grid gap-2">
        <Label for="telephone">Telephone Number</Label>
        <Input id="telephone" v-model="telephoneNumber" type="tel" placeholder="Telephone number of the supplier" />
      </div>
      <div class="flex gap-2">
        <Button variant="outline" @click="router.back()">Cancel</Button>
        <Button @click="createSupplier">Apply</Button>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { useRouter } from "vue-router";
const isLoading = ref(false);
const router = useRouter()
const name = ref('');
const telephoneNumber = ref('');
function createSupplier() {
  fetch('http://api-asset.zapzyntax.online/Supplier/CreateSupplier', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      name: name.value,
      telNo: telephoneNumber.value
    })
  }).then(response => {
    if (response.ok) {
      alert('Supplier created successfully');
      router.push({ name: 'Suppliers' })
    } else {
      alert('Error creating supplier');
    }
    console.log(response);
  }).catch(error => {
    console.log(error);
  });
}
</script>