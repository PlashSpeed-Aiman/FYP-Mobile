<script setup>
import {onMounted, ref} from 'vue';
import { Button } from '@/components/ui/button'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import {useRouter} from "vue-router";

const location = ref({});
const router = useRouter();
function getLocations(){
  fetch('http://api-asset.zapzyntax.online/Location/GetLocation/' + router.currentRoute.value.params.id ,{
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    location.value = data;
  });
}

const editLocation = async () =>{
  let res = await fetch('http://api-asset.zapzyntax.online/Location/UpdateLocation/' , {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(location.value)
  })
  if(res.status === 200 || res.status === 204){
    alert('Location Updated Successfully');
    location.value =  await res.json();
  }
  else{
    alert('Location Update Failed' + res.stat);
  }
}

onMounted(() => {
  getLocations();
});

</script>

<template>
  <section class="p-4">
    <h1 class="text-2xl font-bold mb-4">Location Asset View</h1>
    <Card class="my-10">
      <CardHeader>
        <CardTitle>Location Name: {{ location?.locationName ?? 'Not Available' }}</CardTitle>
      </CardHeader>
      <CardContent>
        <div class="grid gap-4">
          <div class="grid gap-2">
            <Label for="location-name">Location Name</Label>
            <Input id="location-name" v-model="location.locationName" placeholder="Edit here" />
          </div>
          <div class="flex gap-2">
            <Button @click="editLocation">Apply</Button>
          </div>
        </div>
      </CardContent>
    </Card>
  </section>
</template>


<style scoped>

</style>