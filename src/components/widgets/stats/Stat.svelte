<script lang="ts">
	export let stat: number | string;
	export let name: string;
</script>

<!-- <section> -->
	<div class="name">{name}</div>
    <div class="stat">{stat}</div>
<!-- </section> -->

<style>
	section {
		display: flex;
		flex-direction: column;
		align-items: center;
	}
	.stat {
		font-size: var(--fs-large);
	}
	.name {
		text-align: center;
	}
</style>
