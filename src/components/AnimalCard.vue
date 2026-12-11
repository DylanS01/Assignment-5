<script setup>
defineProps({
	animal: Object,
});

// TODO 3: Declare the toggle event with defineEmits().
</script>

<template>
	<article class="animal-card"></article>
	<h3>{{ animalData.name }}</h3>
	<p>{{ animalData.species }}, {{ animalData.age }} years old</p>
	<p>{{ animalData.adopted ? "Adopted" : "Available" }}</p>
	<button type="button">Adopt</button>
</template>
