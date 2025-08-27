<script setup>
import { onMounted, ref } from 'vue';
import { Button } from '@/components/ui/button'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { AlertDialog, AlertDialogAction, AlertDialogCancel, AlertDialogContent, AlertDialogDescription, AlertDialogFooter, AlertDialogHeader, AlertDialogTitle, AlertDialogTrigger } from '@/components/ui/alert-dialog'
import { useRouter } from "vue-router";
const owner = ref({});
const router = useRouter();
function getOwners() {
  fetch('http://api-asset.zapzyntax.online/Owner/GetOwner/' + router.currentRoute.value.params.id, {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    owner.value = data;
  });
}
const deleteOwner = () => {
  fetch('http://api-asset.zapzyntax.online/Owner/DeleteOwner/' + router.currentRoute.value.params.id, {
    method: 'DELETE',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    router.push({ name: 'Owners' });
  });
}
const editOwner = () => {
  fetch('http://api-asset.zapzyntax.online/Owner/UpdateOwner/', {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(owner.value)
  }).then(response => {
    if (response.ok) {
      alert('Owner updated successfully');
      owner.value = response.json();
    } else {
      alert('Error updating owner');
    }
  });
}


onMounted(() => {
  getOwners();
});

</script>
<template>
  <section class="p-4">
    <h1 class="text-2xl font-bold mb-4">Owner Asset View</h1>
    <Card class="my-10">
      <CardHeader>
        <CardTitle>Owner Details</CardTitle>
      </CardHeader>
      <CardContent>
        <div class="grid gap-4">
          <div class="grid gap-2">
            <Label for="owner-name">Owner Name</Label>
            <Input id="owner-name" v-model="owner.name" />
          </div>
          <div class="grid gap-2">
            <Label for="tel-no">Telephone Number</Label>
            <Input id="tel-no" v-model="owner.telNo" />
          </div>
          <div class="flex gap-2">
            <Button @click="editOwner">Apply</Button>
            <AlertDialog>
              <AlertDialogTrigger as-child>
                <Button variant="destructive">Delete</Button>
              </AlertDialogTrigger>
              <AlertDialogContent>
                <AlertDialogHeader>
                  <AlertDialogTitle>Deleting Owner</AlertDialogTitle>
                  <AlertDialogDescription>
                    Are you sure you want to delete this owner? This action cannot be undone.
                  </AlertDialogDescription>
                </AlertDialogHeader>
                <AlertDialogFooter>
                  <AlertDialogCancel>Cancel</AlertDialogCancel>
                  <AlertDialogAction @click="deleteOwner">Delete</AlertDialogAction>
                </AlertDialogFooter>
              </AlertDialogContent>
            </AlertDialog>
          </div>
        </div>
      </CardContent>
    </Card>
  </section>
</template>


<style scoped>

</style>