<script lang="ts">
	import { COLS, ROWS } from "../../utils";

	import { Tile } from "../board";
	export let visible: boolean;
</script>

<h3>how to play</h3>
<div>Guess <strong>Baby Deasy's</strong> name in {ROWS} tries.</div>
<div>Each guess must be a valid {COLS}-letter girl's name. Hit the enter button to submit.</div>
<div>
	After each guess, the color of the tiles will change to show how close your guess was to the
	actual name.
</div>
<div class:complete={visible} class="examples">
	<div><strong>Examples</strong></div>
	<div class="row">
		<Tile value="a" state="🟩" />
		<Tile value="m" state="🔳" />
		<Tile value="a" state="🟩" />
		<Tile value="n" state="🔳" />
		<Tile value="d" state="🔳" />
        <Tile value="a" state="🟩" />
	</div>
	<div>The letter <strong>A</strong> is in the name and in the correct spots.</div>
	<div class="row">
		<Tile value="a" state="🟩" />
		<Tile value="s" state="🔳" />
		<Tile value="h" state="🟨" />
		<Tile value="l" state="🔳" />
		<Tile value="e" state="🔳" />
		<Tile value="y" state="🔳" />
	</div>
	<div>The letter <strong>H</strong> is in the name but in the wrong spot.</div>
	<div class="row">
		<Tile value="a" state="🟩" />
		<Tile value="g" state="🟩" />
		<Tile value="a" state="🟩" />
		<Tile value="t" state="🟩" />
		<Tile value="h" state="🟩" />
		<Tile value="a" state="🟩" />
	</div>
	<div>The name <strong>AGATHA</strong> is correct.</div>
</div>

<style lang="scss">
	div {
		margin: 14px 0;
	}
	.examples {
		border-top: 1px solid var(--border-primary);
		border-bottom: 1px solid var(--border-primary);
		:global(.row > *) {
			height: 100%;
			aspect-ratio: 1;
		}
		&:not(.complete) :global(.row .back) {
			transition-delay: 0.3s;
		}
	}
	.row {
		height: 40px;
		display: flex;
		gap: 4px;
	}
</style>
