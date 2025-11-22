<template>
    <div class="bg-gray-100 flex justify-center items-center min-h-screen">
        <div class="bg-white p-8 rounded-xl shadow-md w-full max-w-md">
            <h2 class="text-2xl font-bold text-center mb-6">Create Account</h2>
            <div class="mb-4">
                <label class="block text-sm font-medium mb-1">Nama</label>
                <input
                    v-model="name"
                    type="text"
                    class="w-full border rounded-lg px-3 py-2 focus:ring focus:ring-blue-300"
                    placeholder="Masukkan nama"
                />
            </div>

            <div class="mb-4">
                <label class="block text-sm font-medium mb-1">Email</label>
                <input
                    v-model="email"
                    type="email"
                    class="w-full border rounded-lg px-3 py-2 focus:ring focus:ring-blue-300"
                    placeholder="Email kamu"
                />
            </div>

            <div class="mb-4">
                <label class="block text-sm font-medium mb-1">Password</label>
                <input
                    v-model="password"
                    type="password"
                    class="w-full border rounded-lg px-3 py-2 focus:ring focus:ring-blue-300"
                    placeholder="Password"
                />
            </div>

            <button
                @click="handleRegister"
                class="w-full bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700 transition"
            >
                Register
            </button>

            <p class="text-center text-sm mt-4">
                Sudah punya akun?
                <router-link to="/" class="text-blue-600">Login</router-link>
            </p>
        </div>
    </div>
</template>

<script setup>
import { ref } from "vue";
import api from "../axios";

const name = ref("");
const email = ref("");
const password = ref("");

const handleRegister = async () => {
    try {
        api.post("/api/register", {
            name: name.value,
            email: email.value,
            password: password.value,
        });
        console.log("berhasil");
    } catch (error) {
        console.log("gagal");
    }
};
</script>
