<script setup>
import {onMounted, ref} from 'vue';
import { Button } from '@/components/ui/button'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { Input } from '@/components/ui/input'
import { AlertDialog, AlertDialogAction, AlertDialogCancel, AlertDialogContent, AlertDialogDescription, AlertDialogFooter, AlertDialogHeader, AlertDialogTitle, AlertDialogTrigger } from '@/components/ui/alert-dialog'
import {useRouter} from "vue-router";

const dialogOpened = ref(false);
const category = ref({});
const router = useRouter();
function getCategories(){
  fetch('http://api-asset.zapzyntax.online/Category/GetCategory/'+ router.currentRoute.value.params.id , {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    return response.json();
  }).then(data => {
    category.value = data;
  });
}

const deleteCategory = () => {
  fetch('http://api-asset.zapzyntax.online/Category/DeleteCategory/' + router.currentRoute.value.params.id, {
    method: 'DELETE',
    headers: {
      'Content-Type': 'application/json'
    }
  }).then(response => {
    router.push({name: 'Categories'});
  })
}


const editCategory = async () =>{
  let res = await fetch('http://api-asset.zapzyntax.online/Category/UpdateCategory/' , {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(category.value)
  })
  if(res.status === 200 || res.status === 204){
    alert('Category Updated Successfully');
    category.value =  await res.json();
  }
  else{
    alert('Category Update Failed' + res.stat);
  }


}

onMounted(() => {
  getCategories();
});

</script>

<template>
  <section class="p-4">
    <h1 class="text-2xl font-bold mb-4">Category Asset View</h1>
    <Card class="my-10">
      <CardHeader>
        <CardTitle>Category Name: {{ category?.name ?? 'Not Available' }}</CardTitle>
      </CardHeader>
      <CardContent>
        <div class="grid gap-4">
          <div class="grid gap-2">
            <Input v-model="category.name" placeholder="Edit here" />
          </div>
          <div class="flex gap-2">
            <Button @click="editCategory">Apply</Button>
            <AlertDialog>
              <AlertDialogTrigger as-child>
                <Button variant="destructive">Delete</Button>
              </AlertDialogTrigger>
              <AlertDialogContent>
                <AlertDialogHeader>
                  <AlertDialogTitle>Deleting Category</AlertDialogTitle>
                  <AlertDialogDescription>
                    Are you sure you want to delete this category? This action cannot be undone.
                  </AlertDialogDescription>
                </AlertDialogHeader>
                <AlertDialogFooter>
                  <AlertDialogCancel>Cancel</AlertDialogCancel>
                  <AlertDialogAction @click="deleteCategory">Delete</AlertDialogAction>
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