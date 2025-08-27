<script setup>
import { onMounted, ref } from 'vue';
import { Button } from '@/components/ui/button'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { AlertDialog, AlertDialogAction, AlertDialogCancel, AlertDialogContent, AlertDialogDescription, AlertDialogFooter, AlertDialogHeader, AlertDialogTitle, AlertDialogTrigger } from '@/components/ui/alert-dialog'
import { useRouter } from "vue-router";

const supplier = ref({});
const router = useRouter();
function GetSuppliers() {
  fetch('http://api-asset.zapzyntax.online/Supplier/GetSupplier/' + router.currentRoute.value.params.id, {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    supplier.value = data;
  });
}

const editSupplier = () => {
  fetch('http://api-asset.zapzyntax.online/Supplier/UpdateSupplier/', {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(supplier.value)
  }).then(response => {
    if (response.ok) {
      alert('Supplier updated successfully');
      supplier.value = response.json();
    } else {
      alert('Error updating supplier');
    }
  });
}

const deleteSupplier = () => {
  fetch('http://api-asset.zapzyntax.online/Supplier/DeleteSupplier/' + router.currentRoute.value.params.id, {
    method: 'DELETE',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    router.push({ name: 'Suppliers' });
  });
}

onMounted(() => {
  GetSuppliers();
});

</script>

<template>
  <section class="p-4">
    <h1 class="text-2xl font-bold mb-4">Supplier Asset View</h1>
    <Card class="my-10">
      <CardHeader>
        <CardTitle>Supplier Details</CardTitle>
      </CardHeader>
      <CardContent>
        <div class="grid gap-4">
          <div class="grid gap-2">
            <Label for="supplier-name">Supplier Name</Label>
            <Input id="supplier-name" v-model="supplier.name" />
          </div>
          <div class="grid gap-2">
            <Label for="tel-no">Telephone Number</Label>
            <Input id="tel-no" v-model="supplier.telNo" />
          </div>
          <div class="flex gap-2">
            <Button @click="editSupplier">Apply</Button>
            <AlertDialog>
              <AlertDialogTrigger as-child>
                <Button variant="destructive">Delete</Button>
              </AlertDialogTrigger>
              <AlertDialogContent>
                <AlertDialogHeader>
                  <AlertDialogTitle>Deleting Supplier</AlertDialogTitle>
                  <AlertDialogDescription>
                    Are you sure you want to delete this supplier? This action cannot be undone.
                  </AlertDialogDescription>
                </AlertDialogHeader>
                <AlertDialogFooter>
                  <AlertDialogCancel>Cancel</AlertDialogCancel>
                  <AlertDialogAction @click="deleteSupplier">Delete</AlertDialogAction>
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
