<script setup>

import { ref, onMounted, computed } from 'vue'

const paises = ref([])
const cargando = ref(true)
const error = ref(null)

const busqueda = ref("")
const region = ref("")

const paisSeleccionado = ref(null)

const obtenerPaises = async () => {

  try {

    const res = await fetch(
      "https://restcountries.com/v3.1/all?fields=name,flags,capital,region,subregion,population,languages,currencies"
    )

    const data = await res.json()

    paises.value = data.sort((a,b)=>a.name.common.localeCompare(b.name.common))

  } catch {

    error.value = "No fue posible obtener los datos de la API"

  } finally {

    cargando.value = false

  }

}

onMounted(()=>{
  obtenerPaises()
})

const paisesFiltrados = computed(()=>{

  return paises.value.filter(pais => {

    const nombre = pais.name.common.toLowerCase()

    const coincideNombre = nombre.includes(busqueda.value.toLowerCase())

    const coincideRegion = region.value === "" || pais.region === region.value

    return coincideNombre && coincideRegion

  })

})

</script>

<template>

<div class="container">

<h1>🌎 Explorador Mundial de Países</h1>

<p class="subtitle">
Descubre información de todos los países del mundo
</p>


<div class="filtros">

<input
v-model="busqueda"
placeholder="🔍 Buscar país..."
class="buscador"
/>

<select v-model="region" class="region">

<option value="">🌍 Todas las regiones</option>
<option>Africa</option>
<option>Americas</option>
<option>Asia</option>
<option>Europe</option>
<option>Oceania</option>

</select>

</div>


<p v-if="cargando" class="loading">
⏳ Cargando países...
</p>

<p v-if="error" class="error">
{{ error }}
</p>


<div v-if="!cargando" class="grid">

<div
v-for="pais in paisesFiltrados"
:key="pais.name.common"
class="card"
@click="paisSeleccionado = pais"
>

<img
:src="pais.flags.png"
:alt="pais.name.common"
/>

<h2>{{ pais.name.common }}</h2>

<p>
🏙️ {{ pais.capital ? pais.capital[0] : "Sin capital" }}
</p>

<p>
🌍 {{ pais.region }}
</p>

<div class="population">

<div
class="bar"
:style="{ width: Math.min(pais.population / 14000000,100) + '%' }"
></div>

</div>

<p class="popText">
👥 {{ pais.population.toLocaleString() }}
</p>

</div>

</div>


<p v-if="paisesFiltrados.length === 0 && !cargando" class="noresult">
⚠️ No se encontraron países
</p>



<!-- MODAL -->

<div v-if="paisSeleccionado" class="modal">

<div class="modal-content">

<button class="close" @click="paisSeleccionado=null">
✖
</button>

<img
:src="paisSeleccionado.flags.png"
class="flag"
/>

<h2>{{ paisSeleccionado.name.common }}</h2>

<p>
🏙️ <b>Capital:</b>
{{ paisSeleccionado.capital ? paisSeleccionado.capital[0] : "No disponible" }}
</p>

<p>
🌍 <b>Región:</b>
{{ paisSeleccionado.region }}
</p>

<p>
📍 <b>Subregión:</b>
{{ paisSeleccionado.subregion }}
</p>

<p>
👥 <b>Población:</b>
{{ paisSeleccionado.population.toLocaleString() }}
</p>

<p v-if="paisSeleccionado.languages">
🗣️ <b>Idiomas:</b>
{{ Object.values(paisSeleccionado.languages).join(", ") }}
</p>

<p v-if="paisSeleccionado.currencies">
💰 <b>Moneda:</b>
{{ Object.values(paisSeleccionado.currencies)[0].name }}
</p>

</div>

</div>

</div>

</template>


<style>

body{
margin:0;
font-family:Segoe UI;
background:linear-gradient(135deg,#0f172a,#1e293b);
color:white;
}

.container{
max-width:1300px;
margin:auto;
padding:40px;
text-align:center;
}

h1{
font-size:42px;
margin-bottom:10px;
}

.subtitle{
opacity:0.8;
margin-bottom:35px;
}

.filtros{
display:flex;
justify-content:center;
gap:15px;
flex-wrap:wrap;
margin-bottom:30px;
}

.buscador,.region{
padding:12px;
border-radius:10px;
border:none;
font-size:15px;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fill,minmax(240px,1fr));
gap:25px;
}

.card{

background:white;
color:#111;
padding:18px;
border-radius:16px;
cursor:pointer;
transition:0.3s;
box-shadow:0 10px 25px rgba(0,0,0,0.3);

}

.card:hover{

transform:translateY(-8px) scale(1.04);

}

.card img{
width:100%;
height:140px;
object-fit:cover;
border-radius:10px;
margin-bottom:10px;
}

.population{
height:8px;
background:#ddd;
border-radius:10px;
margin:10px 0;
}

.bar{
height:100%;
background:linear-gradient(90deg,#06b6d4,#3b82f6);
border-radius:10px;
}

.popText{
font-size:14px;
opacity:0.7;
}

.loading{
font-size:20px;
}

.error{
color:#ff6b6b;
}

.noresult{
margin-top:40px;
font-size:18px;
}


/* MODAL */

.modal{
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:rgba(0,0,0,0.7);
display:flex;
justify-content:center;
align-items:center;
}

.modal-content{
background:white;
color:black;
padding:30px;
border-radius:16px;
width:350px;
text-align:center;
position:relative;
animation:fade 0.3s;
}

.flag{
width:100%;
border-radius:10px;
margin-bottom:15px;
}

.close{
position:absolute;
top:10px;
right:10px;
border:none;
background:none;
font-size:18px;
cursor:pointer;
}

@keyframes fade{
from{
opacity:0;
transform:scale(0.9);
}
to{
opacity:1;
transform:scale(1);
}
}

</style>