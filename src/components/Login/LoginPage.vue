<script setup>
import { ref } from 'vue';
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { useRouter } from "vue-router";
import { useLoginService } from "./LoginService";
const isLoading = ref(false);
const router = useRouter()
const username = ref('');
const password = ref('');

const loginService = useLoginService();

async function Login() {
  console.log(username.value)
  console.log('Login');
  isLoading.value = true; // Show loading animation

  /*
    let result = await loginService.login(username.value, password.value);
  */
  localStorage.setItem('authenticated', "true");

  /*  if(result.length > 0){*/
  setTimeout(() => {
    isLoading.value = false; // Hide loading animation after some time (simulating async action)
    router.push('/');
  }, 1000); // Simulating a delay, replace with your actual login logic
  /*  }*/


}
</script>

<template>
  <div class="flex flex-col justify-center items-center h-screen">
    <section class="flex flex-col border px-5 py-5 rounded-md bg-zinc-100">
      <h1 class="text-2xl font-bold mx-auto mb-4">Login</h1>
      <div class="grid gap-4">
        <div class="grid gap-2">
          <Label for="username">Username</Label>
          <Input id="username" v-model="username" placeholder="Your username" />
        </div>
        <div class="grid gap-2">
          <Label for="password">Password</Label>
          <Input id="password" v-model="password" type="password" placeholder="Your password" />
        </div>
      </div>
      <Button @click="Login" class="mt-4 w-full bg-lime-400">
        Sign In
        <span v-if="isLoading" class="ml-2 loading-animation"></span>
      </Button>
      <Button variant="link" class="mt-2 text-lime-500">Forgot Password?</Button>
    </section>
  </div>
</template>

<style scoped>
.loading-animation {
  border: 4px solid rgba(0, 0, 0, 0.1);
  border-left-color: rgb(163 230 53);
  border-radius: 50%;
  width: 20px;
  height: 20px;
  animation: spin 0.5s linear infinite;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

</style>