<template>
    <div class="min-h-screen bg-gray-100 flex flex-col">
        <!-- NAVBAR -->
        <nav
            class="bg-white shadow-md px-6 py-4 flex justify-between items-center"
        >
            <h1 class="text-2xl font-bold text-blue-600">MyApp</h1>

            <div class="space-x-6">
                <RouterLink
                    to="/"
                    class="text-gray-600 hover:text-blue-600 transition font-medium"
                >
                    Login
                </RouterLink>

                <RouterLink
                    to="/register"
                    class="text-gray-600 hover:text-blue-600 transition font-medium"
                >
                    Register
                </RouterLink>
            </div>
        </nav>

        <!-- MAIN CONTENT -->
        <main class="items-center justify-center p-6">
            <RouterView />
        </main>
    </div>
</template>
