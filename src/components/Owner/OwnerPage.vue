<template>
  <section class="p-4">
    <div class="flex justify-between items-center mb-4">
      <h1 class="text-2xl font-bold">Owner Asset View</h1>
      <Button @click="router.push({name:'CreateOwner'})" class="bg-green-600">
        <img :src="PlusIcon" alt="plus icon" class="w-6 h-6" />
      </Button>
    </div>
    <Card class="mt-8">
      <Table>
        <TableHeader>
          <TableRow>
            <TableHead>OWNER ASSET</TableHead>
            <TableHead class="text-right">TEL. NUMBER</TableHead>
          </TableRow>
        </TableHeader>
        <TableBody>
          <TableRow v-for="owner in owners" :key="owner.id" @click="router.push({ name:'Owner' ,params:{id:owner.id}})">
            <TableCell>{{ owner.name }}</TableCell>
            <TableCell class="text-right">{{ owner.telNo }}</TableCell>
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

const owners = ref([]);
const router = useRouter();
function getOwners(){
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

onMounted(() => {
  getOwners();
});

</script>