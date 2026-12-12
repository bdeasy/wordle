<script lang="ts">
	import { mode } from "../../../stores";
	import { modeData, Stats } from "../../../utils";

	import Stat from "./Stat.svelte";
	export let data: Stats;

	let stats: [string, string | number][];
	$: {
		stats = [
			["Name", "Selene Eleanor Deasy"],
            ["Date of Birth", "Dec 12, 2026"],
			["Time of Birth", "1200"],
			["Weight", "8lbs 11oz"],
			["Length", "21in"]
		];
	}
</script>

<h3>Baby Stats</h3>
{#each stats as stat}
    <div>
		<Stat name={stat[0]} stat={stat[1]} /><br />
    </div
{/each}

<style>
	div {
		display: flex;
		justify-content: center;
		gap: 8px;
	}
</style>
