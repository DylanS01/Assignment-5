<script setup>
import dayjs from 'dayjs';
defineProps({
	animal: Object,
});

// The card does not have access to the data of the animals, app.vue has it and
// app.vue should be the centralized place for making changes. not in the animal card.
const emit = defineEmits(["toggle"]);

// TODO 3: Declare the toggle event with defineEmits().
</script>

<template>
	<article class="animal-card"></article>
	<h3>{{ animal.name }}</h3>
	<p>{{ animal.species }}, {{ animal.age }} years old</p>
	<p>{{ animal.adopted ? "Adopted" : "Available" }}</p>
	<p>{{ "date of intake: " + (dayjs(animal.intakeDate).format("MMM D, YYYY")) }}</p>
	<p>{{ "days since intake: " + (dayjs().diff(animal.intakeDate, "day")) }}</p>
	<button type="button" @click="emit('toggle')">{{ animal.adopted ? "Return" : "Adopt" }}</button>
</template>