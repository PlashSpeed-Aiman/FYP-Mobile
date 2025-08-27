<script setup>
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { ref } from "vue";
import { useRouter } from "vue-router";

const router = useRouter();
const sku = ref('');
const reportDate = ref('');
const reportDescription = ref('');
const reportBy = ref('');

function createReport() {
  fetch('http://api-asset.zapzyntax.online/Report/CreateReport', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      sku: sku.value,
      reportDate: reportDate.value,
      reportDescription: reportDescription.value,
      reportBy: reportBy.value
    })
  }).then(response => {
    return response.json();
  }).then(data => {
    alert('Report Created');
    console.log(data);
    router.push({ name: 'Reports' });
  });
}

</script>

<template>
  <section class="p-4">
    <h1 class="text-2xl font-bold mb-4">Create Report</h1>
    <div class="grid gap-4">
      <div class="grid gap-2">
        <Label for="sku">SKU</Label>
        <Input id="sku" v-model="sku" placeholder="#SKU12345" />
      </div>
      <div class="grid gap-2">
        <Label for="date">Date</Label>
        <Input id="date" v-model="reportDate" type="date" />
      </div>
      <div class="grid gap-2">
        <Label for="remarks">Remark Issues</Label>
        <Input id="remarks" v-model="reportDescription" placeholder="Your asset name" />
      </div>
      <div class="grid gap-2">
        <Label for="remarks-by">Remarks By</Label>
        <Input id="remarks-by" v-model="reportBy" placeholder="Your asset name" />
      </div>
      <div class="flex gap-2">
        <Button variant="outline" @click="router.back()">Cancel</Button>
        <Button @click="createReport">Submit</Button>
      </div>
    </div>
  </section>
</template>

<style scoped>

</style>