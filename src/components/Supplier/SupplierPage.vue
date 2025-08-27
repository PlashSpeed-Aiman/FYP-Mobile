<template>
  <section class="p-4">
    <div class="flex justify-between items-center mb-4">
      <h1 class="text-2xl font-bold">Supplier Asset View</h1>
      <Button @click="router.push({ name: 'CreateSupplier' })" class="bg-green-600">
        <img :src="PlusIcon" alt="plus icon" class="w-6 h-6" />
      </Button>
    </div>
    <Card class="mt-8">
      <Table>
        <TableHeader>
          <TableRow>
            <TableHead>ASSET SUPPLIER</TableHead>
            <TableHead class="text-right">TEL. NUMBER</TableHead>
          </TableRow>
        </TableHeader>
        <TableBody>
          <TableRow v-for="supplier in suppliers" :key="supplier.id" @click="router.push({ name:'Supplier' ,params:{id:supplier.id}})">
            <TableCell>{{ supplier.name }}</TableCell>
            <TableCell class="text-right">{{ supplier.telNo }}</TableCell>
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

const suppliers = ref([]);
const router = useRouter();
function GetSuppliers(){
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

onMounted(() => {
  GetSuppliers();
});

</script>