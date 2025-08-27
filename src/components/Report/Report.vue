<script setup>
import { onMounted, ref } from 'vue';
import { Button } from '@/components/ui/button'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { useRouter } from "vue-router";

const report = ref({});
const router = useRouter();
function getReports() {
  fetch('http://api-asset.zapzyntax.online/Report/GetReport/' + router.currentRoute.value.params.id, {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    report.value = data;
  });
}

onMounted(() => {
  getReports();
});

const editReport = () => {
  // edit logic
}

</script>

<template>
  <section class="p-4">
    <h1 class="text-2xl font-bold mb-4">Report Asset View</h1>
    <Card class="my-10">
      <CardHeader>
        <CardTitle>Report Name: {{ report?.name ?? 'Not Available' }}</CardTitle>
      </CardHeader>
      <CardContent>
        <div class="grid gap-4">
          <div class="grid gap-2">
            <Label for="report-name">Report Name</Label>
            <Input id="report-name" v-model="report.name" placeholder="Edit here" />
          </div>
          <div class="flex gap-2">
            <Button @click="editReport">Apply</Button>
          </div>
        </div>
      </CardContent>
    </Card>
  </section>
</template>

<style scoped>

</style>