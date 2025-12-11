<template>
  <h3>Hola {{ name.toUpperCase() }}</h3>
  <h2 :style="color">Soy claridad</h2>
  <h2>{{ arrcolores }}</h2>
  <h2 :style="`color: ${arrcolores[2]}`">Hello</h2>
  <h2 v-if="estado">Activo</h2>
  <h2 v-if="!estado">Inactivo</h2>
  <li
  v-for="(arreglo,indexx) in arrcolores"
  :key="indexx"
  >
  {{indexx}}-{{ arreglo }}
  </li>
  <li
  v-for="fruta in arrayFrutas"
  :key="fruta.name"
  >
  {{ fruta.name }} - {{ fruta.price }}-{{ fruta.description }}
  </li> mayores a 0
  <template
    v-for="fruta in arrayFrutas"
    :key="fruta.name"
  > 
    <li v-if="fruta.stock >0">{{ fruta.description }}</li>
  
  </template>

    <br>----------------------------------------
 
  <div>
    <h1>Lista de usuarios:</h1>
    <ul>
      <template
        v-for="user in users"
        :key="user.id"
      >
        <li>
          <h3>{{ user.name }}</h3>
          <ul>
            <template
              v-for="(post) in user.posts"
              :key="post.id"
            >
              <li>{{ post.title }}</li>
            </template>
          </ul>
        </li>
      </template>
    </ul>
</div>
 

</template>

<script setup>



 const name="Jean";
 const color="color:green";
 const arrcolores=["blanco","Negro","green"];
 const estado=false;
 const arrayFrutas = [
  {
    name: "Manzana",
    price: "$1.00",
    description: "Una manzana",
    stock: 0,
  },
  {
    name: "Pera",
    price: "$2.00",
    description: "Una pera",
    stock: 10,
  },
  {
    name: "Naranja",
    price: "$3.00",
    description: "Una naranja",
    stock: 20,
  },
]

const users = [
  {
    id: 1,
    name: 'Juan',
    posts: [
      { id: 1, title: 'Mi primer post' },
      { id: 2, title: 'Mi segundo post' },
    ]
  },
  {
    id: 2,
    name: 'Maria',
    posts: [
      { id: 3, title: 'Mi tercer post' },
      { id: 4, title: 'Mi cuarto post' },
    ]
  },
]

</script>
