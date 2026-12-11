<script setup>
import dayjs from 'dayjs';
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
	<p>{{ "date of intake: " + (dayjs(animal.intakeDate).format("MMM D, YYYY")) }}</p>
	<p>{{ "days since intake: " + (dayjs().diff(animal.intakeDate, "day")) }}</p>
	<button type="button">{{ animal.adopted ? "Return" : "Adopt" }}</button>
</template>
