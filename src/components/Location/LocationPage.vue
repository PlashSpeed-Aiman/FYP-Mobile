<template>
  <section class="p-4">
    <div class="flex justify-between items-center mb-4">
      <h1 class="text-2xl font-bold">Location Asset View</h1>
      <Button @click="router.push({ name: 'createLocation' })" class="bg-green-600">
        <img :src="PlusIcon" alt="plus icon" class="w-6 h-6" />
      </Button>
    </div>
    <Card class="mt-8">
      <Table>
        <TableHeader>
          <TableRow>
            <TableHead>LOCATION NAME</TableHead>
          </TableRow>
        </TableHeader>
        <TableBody>
          <TableRow v-for="location in locations" :key="location.id" @click="router.push({ name:'location' ,params:{id:location.id}})">
            <TableCell>{{ location.locationName }}</TableCell>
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
import {useRouter} from "vue-router";
import PlusIcon from '../../assets/plus-large-svgrepo-com.svg'


const locations = ref([]);
const router = useRouter();
function getLocations(){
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

onMounted(() => {
  getLocations();
});

</script>