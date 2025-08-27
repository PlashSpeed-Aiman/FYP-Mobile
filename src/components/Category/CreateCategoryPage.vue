<template>
  <section class="p-4">
    <h1 class="text-2xl font-bold mb-4">Category</h1>
    <div class="grid gap-4">
      <div class="grid gap-2">
        <Label for="category-name">Category</Label>
        <Input id="category-name" v-model="categoryName" placeholder="Category of asset" />
      </div>
      <div class="flex gap-2">
        <Button variant="outline" @click="router.back()">Cancel</Button>
        <Button @click="createCategory">Apply</Button>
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
const categoryName = ref('');
function createCategory() {
  fetch('http://api-asset.zapzyntax.online/Category/CreateCategory', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      name: categoryName.value
    })
  }).then(response => {
    if (response.ok) {
      alert('Category created successfully');
      router.push({ name: 'categories' });
    } else {
      alert('Error creating category');
    }
    console.log(response);
  }).catch(error => {
    console.log(error);
  });
}
</script>