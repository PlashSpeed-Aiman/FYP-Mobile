<template>
  <section class="p-4">
    <div class="flex justify-between items-center mb-4">
      <h1 class="text-2xl font-bold">Category Asset View</h1>
      <Button @click="router.push({ name:'createCategory'})" class="bg-green-600">
        <img :src="PlusIcon" alt="plus icon" class="w-6 h-6" />
      </Button>
    </div>
    <Card class="mt-8">
      <Table>
        <TableHeader>
          <TableRow>
            <TableHead>CATEGORY NAME</TableHead>
          </TableRow>
        </TableHeader>
        <TableBody>
          <TableRow v-for="category in categories" :key="category.id" @click="router.push({ name:'category' ,params:{id:category.id}})">
            <TableCell>{{ category.name }}</TableCell>
          </TableRow>
        </TableBody>
      </Table>
    </Card>
  </section>
</template>

<script setup>
import {onMounted, ref} from 'vue';
import { Button } from '@/components/ui/button'
import { Card } from '@/components/ui/card'
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from '@/components/ui/table'
import PlusIcon from '../../assets/plus-large-svgrepo-com.svg'
import {useRouter} from "vue-router";

const categories = ref([]);
const router = useRouter();
function getCategories(){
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

onMounted(() => {
  getCategories();
});

</script>