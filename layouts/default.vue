<template>
    <Header/>
    <main>
        <slot/>
    </main>
    <Footer/>
</template>

<script>
    if (process.client) { // Ensure it runs only on the client-side
        require('node_modules/bootstrap/dist/js/bootstrap.bundle.min.js')
    }
</script>