<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const dolar = ref([])
const tipodolar = ref("")
const opcion = ref("")
const monto_dolares = ref("")
const monto_pesos = ref("")
const compradolares = ref("")
const ventadolares = ref("")
const DolarSeleccionado = ref("")

async function mostrardolares() {
  try {
    const respuesta = await axios.get("https://dolarapi.com/v1/dolares")
    dolar.value = respuesta.data
  } catch (error) {
    console.log("error en la api", error)
  }
}

onMounted(() => {
  mostrardolares()
})

function Calcular() {
  DolarSeleccionado.value = dolar.value.find(d =>
    d.nombre.toLowerCase().includes(tipodolar.value.toLowerCase())
  )

  if (DolarSeleccionado.value) {
    const compra = DolarSeleccionado.value.compra
    const venta = DolarSeleccionado.value.venta

    if (opcion.value === 'Compra') {
      compradolares.value = (monto_pesos.value / venta).toFixed(2)
    } else if (opcion.value === 'Venta') {
      ventadolares.value = (monto_dolares.value * compra).toFixed(2)
    }
  }
}
</script>

<template>
  <h1>Dólar API</h1>
  <div class="caja1">
    <div class="caja" v-for="i in dolar" :key="i.nombre">
      <h2>{{ i.nombre }}</h2>
      <p>Compra: {{ i.compra }}</p>
      <p>Venta: {{ i.venta }}</p>
    </div>
  </div>

  <h1>Convertidor</h1>
  <form>
    <label>Elige el tipo de dólar:</label>
    <select v-model="tipodolar">
      <option value="Oficial">Dólar oficial</option>
      <option value="blue">Dólar blue</option>
      <option value="Mayorista">Dólar mayorista</option>
      <option value="tarjeta">Dólar tarjeta</option>
      <option value="bolsa">Dólar bolsa</option>
      <option value="cripto">Dólar cripto</option>
      <option value="ccl">Dólar CCL</option>
    </select><br>

    <label>Elige COMPRA/VENTA:</label>
    <select v-model="opcion">
      <option value="">Desea comprar o vender</option>
      <option value="Compra">Comprar</option>
      <option value="Venta">Vender</option>
    </select><br>

    <label>Monto en pesos:</label>
    <input type="text" v-model="monto_pesos"><br>

    <label>Monto en dólares:</label>
    <input type="text" v-model="monto_dolares"><br>

    <input type="button" value="Calcular" @click="Calcular">

    <p v-if="opcion === 'Compra'">Usted puede comprar USD {{ compradolares }}</p>
    <p v-if="opcion === 'Venta'">Si vende dólares recibirá ${{ ventadolares }}</p>
  </form>
</template>

<style>
/* Estilos generales */
body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #151569;
  margin: 0;
  padding: 0;
  color: #070707;
}

h1 {
  text-align: center;
  margin-top: 20px;
  color: #ebeef1;
}

/* Contenedor de los tipos de dólar */
.caja1 {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  margin: 20px auto;
  max-width: 1000px;
}

/* Tarjetas individuales de dólar */
.caja {
  background-color: #4e4e58;
  border: 1px solid #ece3e3;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(199, 18, 18, 0.05);
  padding: 15px 20px;
  margin: 10px;
  width: 200px;
  text-align: center;
  transition: transform 0.2s ease-in-out;
}

.caja:hover {
  transform: scale(1.05);
}

.caja h2 {
  font-size: 1.2rem;
  color: #f1ede9;
  margin-bottom: 10px;
}

.caja p {
  margin: 5px 0;
}

/* Formulario */
form {
  background-color: #3c5775;
  max-width: 600px;
  margin: 30px auto;
  padding: 25px 30px;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(247, 240, 240, 0.1);
}

form label {
  display: block;
  margin-top: 15px;
  font-weight: 600;
}

form select,
form input[type="text"] {
  width: 100%;
  padding: 10px;
  margin-top: 5px;
  border-radius: 6px;
  border: 1px solid #0a0a0a;
  box-sizing: border-box;
}

form input[type="button"] {
  margin-top: 20px;
  background-color: #054980;
  color: white;
  border: none;
  padding: 12px 20px;
  border-radius: 6px;
  cursor: pointer;
  width: 100%;
  font-size: 16px;
  transition: background-color 0.2s;
}

form input[type="button"]:hover {
  background-color: #dde5eb;
}

/* Resultados */
form p {
  margin-top: 20px;
  font-size: 1.1rem;
  font-weight: bold;
  color: #27ae60;
  text-align: center;
}


</style>