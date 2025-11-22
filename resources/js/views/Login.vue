<template>
    <div class="bg-gray-100 flex justify-center items-center min-h-screen">
        <div class="bg-white p-8 rounded-xl shadow-md w-full max-w-md">
            <h2 class="text-2xl font-bold text-center mb-6">Login</h2>

            <div class="mb-4">
                <label class="block text-sm font-medium mb-1">Email</label>
                <input
                    type="email"
                    name="email"
                    v-model="email"
                    class="w-full border rounded-lg px-3 py-2 focus:ring focus:ring-blue-300"
                    placeholder="Email kamu"
                />
            </div>

            <div class="mb-4">
                <label class="block text-sm font-medium mb-1">Password</label>
                <input
                    type="password"
                    name="password"
                    v-model="password"
                    class="w-full border rounded-lg px-3 py-2 focus:ring focus:ring-blue-300"
                    placeholder="Password"
                />
            </div>

            <button
                @click="handleLogin"
                class="w-full bg-green-600 text-white py-2 rounded-lg hover:bg-green-700 transition"
            >
                Login
            </button>

            <p class="text-center text-sm mt-4">
                Belum punya akun?
                <router-link to="/register" class="text-blue-600"
                    >Register</router-link
                >
            </p>
        </div>
    </div>
</template>

<script setup>
import { ref } from "vue";
import api from "../axios.js";

const email = ref("");
const password = ref("");
const error = ref("");

const handleLogin = async () => {
    error.value = "";

    try {
        const res = await api.post("/api/login", {
            email: email.value,
            password: password.value,
        });

        localStorage.setItem("token", res.data.token);
        alert("login berhasil");
    } catch (error) {
        console.log("gagal login", error);
    }
};
</script>
