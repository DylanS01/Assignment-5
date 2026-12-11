<script setup>
/*
 * Animal Adoption Board
 *
 * EXTRA CREDIT: If you recorded the video walkthrough (see README.md), paste
 * its link here. A video that is not linked here will not be graded.
 *
 *   Video link:
 */

import { ref, computed } from "vue";
import AnimalCard from "./components/AnimalCard.vue";
import AnimalControls from "./components/AnimalControls.vue";

// ------------------------------------
// App Data
// ------------------------------------
const animals = ref([]);
const loading = ref(false);
const error = ref("");

// TODO 1: Create the app's data with ref(): the animals array, loading,
// and error.

// initially copied from my assignment 4 and modified
async function loadAnimals() {
	loading.value = true;
	error.value = "";
	try {
		// await works in an async function to await a response and keep other code on the site functioning simultaneously
		const response = await fetch("animals.json");
		if (!(await response).ok) { // if response ok is false, we'll throw the error and status code
			throw new Error("Failed: " + result.status + ". try refreshing the page");
		};
		const returnedAnimals = await response.json();
		if (returnedAnimals.length === 0) { // if nothing gets returned from the fetch
			console.error("Error: No animals found");
		} else {
			// nothing yet
		};
		animals.value = returnedAnimals;
	} catch (err) { // anything else that could go wrong, log the error message
		console.error("Something went wrong: " + err.message);
		error.value = "Sorry, the animals couldn't be loaded. Try refreshing the page."
	};
	loading.value = false;
};

loadAnimals();
// ------------------------------------
// Load the Animals
// ------------------------------------

// TODO 1: Write loadAnimals() and call it.

// ------------------------------------
// Adopt or Return an Animal
// ------------------------------------

// TODO 3: Write toggleAdoption(animal).

function toggleAdoption(animal) {
	animal.adopted = !animal.adopted;
};

// ------------------------------------
// Filter, Sort, and Count
// ------------------------------------

// TODO 4: Create activeFilter and activeSort, the visibleAnimals and
// availableCount computed properties, and setFilter() and setSort().

function setFilter(filter) {
	activeFilter.value = filter;
};

function setSort(sort) {
	activeSort.value = sort;
};

const activeFilter = ref("all");
const activeSort = ref("default");

// Nothing needs to be called after a user adopts an animal because everything is done through emits.
// Emits and ref variables are live and we don't have to refresh anything.
// Visible animals shows the animals based on the filtering and sort automatically
const visibleAnimals = computed(() => {
	let visible = animals.value.slice();
	if (activeFilter.value === "available") {
		visible = visible.filter((a) => !a.adopted);
	} else if (activeFilter.value === "adopted") {
		visible = visible.filter((a) => a.adopted);
	}
	if (activeSort.value === "name") {
		visible.sort((a, b) => a.name.localeCompare(b.name));
	} else if (activeSort.value === "age") {
		visible.sort((a, b) => a.age - b.age);
	}
	return visible;
});

const availableCount = computed(() => {
	const available = animals.value.filter((a) => !a.adopted);
	return available.length;
});

</script>

<template>
	<header>
		<h1>Animal Adoption Board</h1>
		<p>Meet the animals currently staying at our shelter.</p>
	</header>

	<main>
		<section aria-labelledby="animals-heading">
			<h2 id="animals-heading">Animals</h2>

			<!-- TODO 4: The available count goes here. -->
			<p v-if="!loading && !error" id="animal-count">
				{{ availableCount }} of {{ animals.length }} animals are available for adoption.
			</p>

			<!-- TODO 4: The AnimalControls component goes here. -->

			<AnimalControls :active-filter="activeFilter" @filter="setFilter" @sort="setSort" />

			<div id="animal-list" aria-live="polite">
				<p v-if="loading">Loading Animals...</p>
				<p v-else-if="error" class="error-message">{{ error }}</p>
				<p v-else-if="animals.length === 0">There are no animals to show.</p>
				<div v-else>
					<AnimalCard v-for="animal in visibleAnimals" :key="animal.id" :animal="animal"
						@toggle="toggleAdoption(animal)" />
						<!-- the toggle event receives an emission and activates our function in this script-->
				</div>
			</div>
		</section>
	</main>
</template>
