<script lang="ts">
	let {
		controls
	}: {
		controls: {
			[index: string]: {
				get: () => number;
				set: (arg0: number) => void;
				min?: number;
				max?: number;
				step?: number;
				label?: string;
			};
		};
	} = $props();
</script>

<aside class="microbe">
	{#each Object.entries(controls) as [name, ctrl]}
		<div class="debug-row">
			<div class="label">
				<span>{name}: <strong>{ctrl.get()}</strong></span>
			</div>
			<div class="input">
				<input
					type="range"
					min={ctrl.min ?? 0}
					max={ctrl.max ?? 100}
					step={ctrl.step ?? 1}
					bind:value={ctrl.get, ctrl.set}
				/>
			</div>
		</div>
	{/each}
</aside>

<style>
	.microbe {
		--microbe-border: #ccc;
		border: 1px solid var(--microbe-border);
	}
	aside {
		width: 300px;
		position: fixed;
		bottom: 0;
		left: 0;
	}
	.debug-row {
		width: 100%;
		display: block;
		border-bottom: 1px solid var(--microbe-border);
		display: flex;
	}
	.debug-row input {
		width: 100%;
		display: block;
		margin: 0;
	}
	.debug-row .label {
		width: 100%;
	}
	.debug-row .input {
		flex-shrink: 0;
		width: 100px;
		border-left: 1px solid var(--microbe-border);
		padding: 6px;
	}
	.debug-row input[type='range'] {
		-webkit-appearance: none; /* Hides the slider so that custom slider can be made */
		width: 100%; /* Specific width is required for Firefox. */
		background: transparent; /* Otherwise white in Chrome */
	}

	.debug-row input[type='range']::-webkit-slider-thumb {
		-webkit-appearance: none;
		border: 1px solid var(--microbe-border);
		height: 20px;
		width: 20px;
		border-radius: 30px;
		background: #ffffff;
		cursor: pointer;
		margin-top: 0px;
	}
	.debug-row input[type='range']::-moz-range-thumb {
		-webkit-appearance: none;
		border: 1px solid var(--microbe-border);
		height: 20px;
		width: 20px;
		border-radius: 30px;
		background: #ffffff;
		cursor: pointer;
		margin-top: 0px;
	}
	.debug-row input[type='range']::-ms-thumb {
		-webkit-appearance: none;
		border: 1px solid var(--microbe-border);
		height: 20px;
		width: 20px;
		border-radius: 30px;
		background: #ffffff;
		cursor: pointer;
		margin-top: 0px;
	}

	.debug-row input[type='range']:focus {
		outline: none; /* Removes the blue border. You should probably do some kind of focus styling for accessibility reasons though. */
	}

	.debug-row input[type='range']::-ms-track {
		width: 100%;
		cursor: pointer;

		/* Hides the slider so custom styles can be added */
		background: transparent;
		border-color: transparent;
		color: transparent;
	}
</style>
