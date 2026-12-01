<template>
  <div>
    <p>{{ users[0].id }}, {{ users[0].name }}</p>
    <ul>
      <li v-for="user in users" :key="user.id">
        {{ user.id }}, {{ user.name }}
      </li>
    </ul>

    <p>{{ dummyUsers[0].id }}, {{ dummyUsers[0].name }}</p>
  </div>
</template>
<script setup>
const { data: users } = await useFetch(
  'https://jsonplaceholder.typicode.com/users',
);
const { data: dummyUsers, error } = await useFetch(
  'https://jsonplaceholder.typicode.com/userssssss',
);
// console.log(error.value);
if (error.value) {
  throw createError({
    statusCode: 404,
    statusMessage: 'Page not found!!!',
  });
}
</script>
