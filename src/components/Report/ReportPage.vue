<template>
  <section class="p-4">
    <div class="flex justify-between items-center mb-4">
      <h1 class="text-2xl font-bold">Report Asset View</h1>
      <Button @click="router.push({name: 'CreateReport'})" class="bg-green-600">
        <img :src="PlusIcon" alt="plus icon" class="w-6 h-6" />
      </Button>
    </div>
    <Card class="mt-8">
      <Table>
        <TableHeader>
          <TableRow>
            <TableHead>ID</TableHead>
            <TableHead>SKU</TableHead>
            <TableHead class="text-right">DATE</TableHead>
            <TableHead class="text-right">ISSUES</TableHead>
            <TableHead class="text-right">REMARKS BY</TableHead>
          </TableRow>
        </TableHeader>
        <TableBody>
          <TableRow v-for="report in reports" :key="report.id">
            <TableCell>{{ report.id }}</TableCell>
            <TableCell>{{ report.sku }}</TableCell>
            <TableCell class="text-right">{{ report.reportDate }}</TableCell>
            <TableCell class="text-right">{{ report.reportDescription }}</TableCell>
            <TableCell class="text-right">{{ report.reportBy }}</TableCell>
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

const reports = ref([]);
const router = useRouter();
function getReports(){
  fetch('http://api-asset.zapzyntax.online/Report/GetReports', {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    reports.value = data;
  });
}

onMounted(() => {
  getReports();
});

</script>