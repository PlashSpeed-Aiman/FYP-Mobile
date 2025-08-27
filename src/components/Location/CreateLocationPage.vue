<template>
  <section class="p-4">
    <h1 class="text-2xl font-bold mb-4">Location</h1>
    <div class="grid gap-4">
      <div class="grid gap-2">
        <Label for="location-name">Name</Label>
        <Input id="location-name" v-model="locationName" placeholder="Location of asset" />
      </div>
      <div class="flex gap-2">
        <Button variant="outline" @click="router.back()">Cancel</Button>
        <Button @click="createLocation">Apply</Button>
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
const locationName = ref('');
function createLocation() {
  fetch('http://api-asset.zapzyntax.online/Location/CreateLocation', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      locationName: locationName.value
    })
  }).then(response => {
    if (response.ok) {
      alert('Location created successfully');
      router.push({ name: 'locations' });
    } else {
      alert('Error creating location');
    }
    console.log(response);
  });
}
</script>
  