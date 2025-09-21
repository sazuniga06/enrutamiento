<template>
<div>
    <h1>Contacto</h1>
        <section class="form-container">
        <form class ="formulario">
            <div>
            <label for="nombre">Nombre:</label>
            <input type="text" id="nombre" name="nombre" required />
            </div>
            <div>
            <label for="apellido">Apellido:</label>
            <input type="text" id="apellido" name="apellido" required />
            </div>
            <div>
            <label for="dni">DNI:</label>
            <input type="number" id="dni" name="dni" required />
            </div>
            <div>
            <label for="email">Email:</label>
            <input type="email" id="email" name="email" required />
            </div>
            <div>
            <label for="telefono">Teléfono:</label>
            <input type="tel" id="telefono" name="telefono"  required />
            </div>

            <button type="submit">Enviar</button>
        </form>
    </section>
</div>

</template>

<script lang="ts" setup>

</script>

<style scoped lang="scss">
.form-container {
    justify-content: left;
    align-items: left;
    float: left ;
    height: 100vh;
    margin-left: 40px;
}
.formulario {
    display: flex;
    flex-direction: column;
    max-width: 400px;
    margin: auto;
    padding: 20px;
    border: 1px solid #ccc;
    border-radius: 5px;
    background-color: #f9f9f9;
}
.formulario label {
    display: block;
    margin-bottom: 5px;
    font-weight: bold;
    text-align: left;
}
.formulario div {
    margin-bottom: 15px;
}
.formulario input {
    width: 100%;
    padding: 8px;
    box-sizing: border-box;
    border: 1px solid #ccc;
    border-radius: 4px;
}
.formulario button {
    padding: 10px;
    background-color: #28a745;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
}
.formulario button:hover {
    background-color: #218838;
}
h1 {
    text-align: left;
    margin-left: 40px;
}

</style>